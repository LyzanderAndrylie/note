# Grafana Loki: Log Aggregation Architecture & Engineering Guide

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Dec 6, 2026                |
| Last Updated  | Dec 6, 2026                |

## References

- [Grafana Loki Documentation](https://grafana.com/docs/loki/latest/): Official architecture, components, storage schema, configuration, and operations reference
- [Loki Architecture & Deployment Modes](https://grafana.com/docs/loki/latest/get-started/deployment-modes/): Monolithic, Simple Scalable (`read`/`write`/`backend`), and Microservices topologies
- [Single Store TSDB (v13 Schema)](https://grafana.com/docs/loki/latest/operations/storage/tsdb/): TSDB index layout, v13 schema requirements, compaction, and object-storage retention
- [Structured Metadata](https://grafana.com/docs/loki/latest/get-started/labels/structured-metadata/): High-cardinality per-line key-value pairs stored alongside chunks without stream explosion
- [Bloom Filters (Experimental)](https://grafana.com/docs/loki/latest/operations/bloom-filters/): Query acceleration over structured metadata via Bloom Planner, Builder, and Gateway
- [Grafana Alloy Documentation](https://grafana.com/docs/alloy/latest/): Unified OpenTelemetry-compatible telemetry collector replacing EOL Promtail
- [logql.md](./logql.md): Companion reference for LogQL log pipelines, parsers, metric queries, and tuning
- [observability.md](./observability.md): End-to-end observability across Prometheus metrics, Tempo traces, and Loki logs
- [kafka.md](./kafka.md): Commit-log architecture and WAL durability trade-offs in distributed streaming systems
- [backpressure.md](./backpressure.md): Ingestion rate limiting, buffering, and backpressure control in telemetry pipelines

## Description

**Grafana Loki** is a horizontally scalable, multi-tenant **log aggregation system** inspired by Prometheus that indexes only low-cardinality **stream labels** instead of full-text log bodies. By storing compressed log chunks and compact TSDB indexes in cheap object storage (S3, GCS, Azure Blob) and applying **schema-on-read** parsing via LogQL, Loki achieves an order-of-magnitude lower memory and storage footprint than inverted-index engines like Elasticsearch or OpenSearch.

## Concepts

### 1. Data Model: Log Streams, Labels, Structured Metadata & Cardinality

Loki partitions logs into **streams** identified by low-cardinality label sets, keeps high-cardinality attributes out of the index via **Structured Metadata**, and stores raw log payloads as compressed chunks.

- **Log Stream Anatomy**:
  - A **stream** is a unique combination of static key-value **labels** (e.g., `{cluster="prod", namespace="checkout", service_name="order-api"}`) paired with a chronologically ordered sequence of `(nanosecond_timestamp, log_line, structured_metadata)` entries.
  - Only the stream label set is indexed in the TSDB index; the log line body is never tokenized or full-text indexed at write time.
- **Three Tiers of Log Attributes**:
  - **Stream Labels (Indexed)**: Strictly low-cardinality metadata identifying _where_ a log came from (`cluster`, `namespace`, `service_name`, `env`). Every unique label combination creates a separate stream, separate in-memory chunk buffer, and separate index series.
  - **Structured Metadata (Loki 3.0+, Unindexed Key-Values)**: High-cardinality per-line fields (`trace_id`, `span_id`, `request_id`, `user_id`, `pod_ip`, `level`) attached directly to each log entry inside the compressed chunk without creating new streams. Requires **TSDB storage with schema `v13`** and is queryable natively in LogQL without invoking JSON/logfmt parsers.
  - **Raw Log Payload (Unindexed Body)**: The original JSON, logfmt, or plaintext string parsed dynamically at query time (`| json`, `| logfmt`, `| pattern`, `| regexp`).

| Storage Tier            | Indexed in TSDB?                 | Cardinality Tolerance                           | Query Mechanism                             | Typical Fields                                            |
| :---------------------- | :------------------------------- | :---------------------------------------------- | :------------------------------------------ | :-------------------------------------------------------- |
| **Stream Labels**       | Yes (defines stream)             | Strictly low (tens to low thousands of streams) | Stream selector `{service_name="api"}`      | `cluster`, `env`, `namespace`, `service_name`             |
| **Structured Metadata** | No (optional Bloom acceleration) | High (unique per request/user)                  | Native label filter `\| trace_id="4bf9..."` | `trace_id`, `span_id`, `user_id`, `pod`, `detected_level` |
| **Raw Log Body**        | No (compressed byte stream)      | Unbounded                                       | Line filter (`\|=`) + parser (`\| json`)    | Message text, stack traces, nested request payloads       |

- **Why Cardinality Explosion Hurts Loki**:
  - Adding an unbounded field like `user_id` or `trace_id` as a **stream label** spawns millions of tiny streams.
  - Tiny streams flush tiny, poorly compressed chunks (kilobytes instead of ~1.5 MB), multiplying object-storage `PUT`/`GET` API costs, inflating TSDB index size, and OOM-killing ingesters.
- **Loki vs. Elasticsearch / OpenSearch**:

| Aspect                          | Grafana Loki                                                           | Elasticsearch / OpenSearch                                 |
| :------------------------------ | :--------------------------------------------------------------------- | :--------------------------------------------------------- |
| **Indexing Model**              | Stream labels only (schema-on-read)                                    | Full-text inverted index on every field (schema-on-write)  |
| **Storage Backend**             | Stateless object storage (S3 / GCS / Azure Blob)                       | Stateful local SSDs with replicated Lucene shards          |
| **Memory & Cost Footprint**     | Small RAM footprint; 5x–10x compressed chunks in object storage        | High JVM heap + index often exceeds raw log size           |
| **Ingestion Throughput**        | Very high; append-only chunk compression                               | Moderate; tokenization, schema mapping, and segment merges |
| **Needle-in-a-Haystack Search** | Parallel brute-force grep across chunks (accelerated by Bloom filters) | Sub-second posting-list lookup on indexed terms            |

> [!WARNING]
> **Keep Dynamic Values Out of Stream Labels**: Even `pod` or `ip` labels can cause excessive stream churn in high-churn Kubernetes jobs. Prefer `service_name` / `namespace` as stream labels and place `pod`, `trace_id`, and `user_id` in **Structured Metadata** (Loki 3.0+).

---

### 2. Component Architecture & Deployment Modes

All Loki components are compiled into a **single Go binary** and activated via the `-target` flag, letting clusters evolve from a single process to full microservices without rewriting configuration.

- **Core Components**:
  - **Distributor**: Stateless write entry point; validates incoming streams, enforces tenant rate/size limits, splits batches by stream hash, and replicates writes to `replication_factor` ingesters via consistent hashing.
  - **Ingester**: Stateful write buffer; appends incoming entries to a local **Write-Ahead Log (WAL)**, builds compressed in-memory chunks per active stream, serves queries for recent unflushed logs, and flushes closed chunks + TSDB index files to object storage.
  - **Query Frontend**: Stateless read entry point; splits large time-range queries into parallelizable sub-intervals (e.g., 1h chunks) and shard slices, enforces retry/fairness logic, and caches query results.
  - **Query Scheduler**: Optional stateless queue decoupling Query Frontends from Queriers so large clusters avoid full-mesh connections and enforce fair multi-tenant scheduling.
  - **Querier**: Stateless query worker; pulls subqueries from the Query Frontend/Scheduler, fetches recent logs from Ingesters and historical chunks from Object Storage (via Index Gateway), executes LogQL pipelines, and deduplicates replicated entries.
  - **Index Gateway**: Stateful index server; downloads and caches compacted TSDB index files from object storage on local disk so Queriers and Rulers do not download index files individually.
  - **Compactor**: Periodically merges per-ingester TSDB index files into one compacted index per tenant per day, enforces **index-aware log retention**, and processes **GDPR log deletion** requests. (Horizontally scalable starting in Loki 3.6+.)
  - **Ruler**: Evaluates LogQL alerting and recording rules on a fixed interval—firing alerts to Alertmanager and remote-writing derived Prometheus metrics to Prometheus or Mimir.
  - **Pattern Ingester**: Optional component mining live log patterns over recent windows (e.g., 3h) to power Grafana Logs Drilldown pattern views.
  - **Bloom Planner, Bloom Builder & Bloom Gateway (Experimental, Loki 3.x)**: Asynchronous pipeline building Bloom filter blocks over **Structured Metadata** and pruning non-matching chunks during Index Gateway lookups.

| Deployment Mode                 | `-target` Flag(s)                                                                                                | Recommended Scale                            | Operational Profile                                                                                               |
| :------------------------------ | :--------------------------------------------------------------------------------------------------------------- | :------------------------------------------- | :---------------------------------------------------------------------------------------------------------------- |
| **Monolithic (Single Binary)**  | `-target=all`                                                                                                    | Up to ~20–100 GB/day; local dev & small prod | Zero routing complexity; can run multiple replicas with Memberlist ring + shared object storage                   |
| **Simple Scalable (SSD)**       | `write`, `read`, `backend`                                                                                       | ~100 GB/day to several TB/day                | Decouples stateless `read` scaling from stateful `write` & `backend` StatefulSets; requires reverse proxy (Nginx) |
| **Microservices (Distributed)** | `distributor`, `ingester`, `querier`, `query-frontend`, `query-scheduler`, `index-gateway`, `compactor`, `ruler` | Multi-TB/day to PB/day                       | Independent per-component autoscaling, failure isolation, and zone-aware ingester rings                           |

- **Simple Scalable Target Grouping**:
  - `-target=write` (StatefulSet): Distributor + Ingester.
  - `-target=read` (Deployment / StatefulSet): Query Frontend + Querier.
  - `-target=backend` (StatefulSet): Compactor + Index Gateway + Query Scheduler + Ruler (+ experimental Bloom components).

#### Interaction

```mermaid
flowchart LR
    Agents["Log Agents<br/>(Grafana Alloy / OTel Collector)"] -->|"Push / OTLP"| Proxy["Reverse Proxy / Gateway"]
    Client["Grafana / LogCLI"] -->|"LogQL Read"| Proxy

    subgraph WritePath ["Write Path (-target=write)"]
        Dist["Distributor<br/>(Validate, Rate-Limit, Hash)"]
        Ing["Ingesters<br/>(WAL + In-Memory Chunks)"]
        Dist -->|"Consistent Hash (RF=3)"| Ing
    end

    subgraph ReadPath ["Read Path (-target=read)"]
        QF["Query Frontend<br/>(Split, Shard, Results Cache)"]
        Q["Queriers<br/>(Decompress, Filter, Parse)"]
    end

    subgraph BackendPath ["Backend Path (-target=backend)"]
        QS["Query Scheduler<br/>(Tenant Fair Queues)"]
        IG["Index Gateway<br/>(TSDB Index Lookup)"]
        Comp["Compactor<br/>(Index Merge & Retention)"]
        Ruler["Ruler<br/>(Alerts & Recording Rules)"]
        Bloom["Bloom Gateway<br/>(Optional Chunk Pruning)"]
    end

    Obj[("Object Storage<br/>(S3 / GCS / Azure Blob)<br/>Chunks + TSDB Index")]

    Proxy -->|"/loki/api/v1/push<br/>/otlp/v1/logs"| Dist
    Proxy -->|"/loki/api/v1/query*"| QF

    Ing -->|"Flush Chunks & TSDB Index"| Obj
    QF --> QS
    QS -->|"Pull Subqueries"| Q
    Q -->|"Recent Tail Logs"| Ing
    Q -->|"Chunk Refs"| IG
    IG -.->|"Prune Chunks"| Bloom
    IG --> Obj
    Q -->|"Fetch Chunks"| Obj
    Comp -->|"Compact & Delete"| Obj
    Ruler -->|"Evaluate LogQL"| Q
```

---

### 3. Write Path: Ingestion, Hashing, WAL & Chunk Flushing

Loki achieves durable, high-throughput writes by replicating streams across an **Ingester Hash Ring** with a quorum acknowledgment and persisting unflushed memory buffers to a local WAL.

- **Consistent Hashing & Quorum Writes**:
  - Distributors hash `(tenant_id, stream_labels)` onto a **Hash Ring** (coordinated via gossip **Memberlist** by default, or Consul/etcd).
  - With `replication_factor: 3`, the Distributor sends each stream batch to 3 distinct Ingesters (spread across availability zones when **zone awareness** is enabled) and succeeds once a quorum of $\lfloor \text{RF}/2 \rfloor + 1$ (2 of 3) acknowledges.
- **Write-Ahead Log (WAL) & Crash Recovery**:
  - Before acknowledging a push, each Ingester appends entries to its local disk WAL (`wal/checkpoint.*` and segment files) and appends them to the stream's in-memory compressed chunk.
  - On pod restart/crash, the Ingester replays its WAL to recover unflushed chunks without data loss, avoiding the need to flush on every request.
- **Chunk Flushing Lifecycle**:
  - An active chunk stays open in RAM until any trigger fires:
    - `chunk_target_size` (default ~`1.5` MB compressed) is reached.
    - `chunk_idle_period` (default `30m`) passes with no new lines for that stream.
    - `max_chunk_age` (default `2h`) is exceeded since the chunk's oldest entry.
  - Chunks are encoded (default `snappy`; also supports `gzip`, `lz4`, `zstd`) and uploaded immutably to object storage; the corresponding TSDB index references are periodically shipped (default every `15m`).
- **Ingestion Endpoints & Agents**:
  - **Loki Push API**: `POST /loki/api/v1/push` (JSON or Snappy-compressed Protobuf).
  - **Native OTLP Endpoint (Loki 3.0+)**: `POST /otlp/v1/logs` — ingests OpenTelemetry logs natively without a `loki` exporter; maps low-cardinality OTel **Resource Attributes** (`service.name`, `deployment.environment`) to stream labels and per-record attributes (`trace_id`, `span_id`, log attributes) to **Structured Metadata**.
  - **Agent Landscape**:
    - **Grafana Alloy** (recommended): Unified, OpenTelemetry-native agent supporting file tailing, Kubernetes pod discovery, journald, pipeline relabeling, and OTLP/Loki forwarding.
    - **OpenTelemetry Collector**: Ships directly via `otlphttp` exporter to `http://loki:3100/otlp`.
    - **Promtail (EOL)**: Reached **End of Life on March 2, 2026**; existing deployments should migrate to Grafana Alloy (`alloy convert`).

#### Interaction

```mermaid
sequenceDiagram
    autonumber
    participant Alloy as "Grafana Alloy / OTel Collector"
    participant Dist as "Distributor"
    participant Ing1 as "Ingester 1 (AZ-a)"
    participant Ing2 as "Ingester 2 (AZ-b)"
    participant Ing3 as "Ingester 3 (AZ-c)"
    participant Obj as "Object Storage (S3 / GCS)"

    Alloy ->> Dist: POST /otlp/v1/logs (or /loki/api/v1/push)
    Dist ->> Dist: Validate labels, tenant limits & hash stream
    par Replicate to RF=3 Ingesters
        Dist ->> Ing1: Push batch
        Ing1 ->> Ing1: Append WAL + in-memory chunk
        Ing1 -->> Dist: 200 OK
    and
        Dist ->> Ing2: Push batch
        Ing2 ->> Ing2: Append WAL + in-memory chunk
        Ing2 -->> Dist: 200 OK
    and
        Dist ->> Ing3: Push batch
        Ing3 ->> Ing3: Append WAL + in-memory chunk
        Ing3 -->> Dist: 200 OK
    end
    Note over Dist: Quorum reached (2 of 3 OK)
    Dist -->> Alloy: 204 No Content

    Note over Ing1,Obj: Later (chunk_target_size / chunk_idle_period / max_chunk_age)
    Ing1 ->> Obj: PUT compressed chunk + ship TSDB index block
```

```hcl
// config.alloy — Grafana Alloy pipeline shipping Kubernetes pod logs to Loki
discovery.kubernetes "pods" {
  role = "pod"
}

discovery.relabel "pod_logs" {
  targets = discovery.kubernetes.pods.targets

  rule {
    source_labels = ["__meta_kubernetes_namespace"]
    target_label  = "namespace"
  }
  rule {
    source_labels = ["__meta_kubernetes_pod_label_app_kubernetes_io_name"]
    target_label  = "service_name"
  }
}

loki.source.kubernetes "pods" {
  targets    = discovery.relabel.pod_logs.output
  forward_to = [loki.process.parse_metadata.receiver]
}

loki.process "parse_metadata" {
  // Parse JSON body to promote trace_id into Structured Metadata (NOT an indexed label)
  stage.json {
    expressions = {
      level    = "level",
      trace_id = "trace_id",
    }
  }
  stage.structured_metadata {
    values = {
      trace_id = "",
    }
  }
  stage.labels {
    values = {
      level = "",
    }
  }
  forward_to = [loki.write.default.receiver]
}

loki.write "default" {
  endpoint {
    url       = "http://loki-gateway.observability.svc:80/loki/api/v1/push"
    tenant_id = "prod-checkout"
  }
}
```

---

### 4. Read Path: Query Splitting, Caching, Scatter-Gather & Bloom Acceleration

Loki turns unindexed brute-force scanning into sub-second queries by **splitting** queries across time and stream shards, **caching** chunks and results, and **parallelizing** decompression across stateless Queriers.

- **Query Frontend Parallelization**:
  - **Time Splitting** (`split_queries_by_interval`, default `30m`–`1h`): Slices a 24h query into 24–48 independent subqueries so dozens of Queriers process time windows concurrently.
  - **Query Sharding** (`parallelism` / shard factor, e.g., `16`): Further partitions each time slice by consistent stream-hash shards so even a single high-volume stream set scans in parallel.
  - **Step Alignment & Results Cache**: Aligns query start/end timestamps to step boundaries so repeated dashboard refreshes hit the **Results Cache** (Memcached/Redis) and only compute the newest uncached tail interval.
- **Querier Execution & Deduplication**:
  - Each Querier queries **both** live Ingesters (for unflushed tail logs within `query_ingesters_within`, default `3h`) and long-term Object Storage (via the Index Gateway).
  - Because `replication_factor > 1` stores copies on multiple Ingesters, Queriers deduplicate entries sharing the exact same `(nanosecond_timestamp, label_set, log_line)`.
- **Three Caching Layers**:
  - **Results Cache**: Caches final metric/log subquery results at the Query Frontend.
  - **Chunk Cache**: Caches immutable compressed chunks fetched from S3/GCS so follow-up exploratory queries avoid object-store latency and egress fees.
  - **Index Queries Cache**: Caches TSDB index lookups (chunk references per selector/time window).
- **Query Acceleration with Bloom Filters (Experimental, Loki 3.x)**:
  - Targets "needle-in-a-haystack" queries filtering on high-cardinality **Structured Metadata** (e.g., `{cluster="prod"} | trace_id="4bf92f35..."`).
  - **Bloom Planner** schedules work, **Bloom Builder** constructs compact Bloom filter blocks per chunk/stream from structured metadata, and **Bloom Gateway** filters candidate chunk lists for the Index Gateway—skipping 70%–90% of chunks that provably do not contain the target key-value pair before any chunk is downloaded from S3/GCS.

#### Interaction

```mermaid
sequenceDiagram
    autonumber
    actor User as "Grafana / User"
    participant QF as "Query Frontend"
    participant QS as "Query Scheduler"
    participant Q as "Querier Workers (xN)"
    participant IG as "Index Gateway"
    participant BG as "Bloom Gateway (Optional)"
    participant Ing as "Ingesters"
    participant Obj as "Object Storage / Chunk Cache"

    User ->> QF: LogQL Query (24h window)
    QF ->> QF: Check Results Cache, split by interval & shard
    QF ->> QS: Enqueue subqueries (per-tenant FIFO)
    QS ->> Q: Dispatch subqueries in parallel
    par Fetch Recent + Historical
        Q ->> Ing: Query unflushed in-memory streams
        Ing -->> Q: Recent log entries
    and
        Q ->> IG: Resolve chunk refs for stream selector
        IG -.-> BG: Filter candidate chunks via Bloom blocks
        BG -.-> IG: Surviving chunk IDs (70-90% pruned)
        IG -->> Q: Matching chunk references
        Q ->> Obj: Fetch compressed chunks (cache -> S3/GCS)
        Obj -->> Q: Compressed chunks
    end
    Q ->> Q: Decompress -> Line Filter -> Parse -> Label Filter -> Deduplicate
    Q -->> QF: Return subquery results
    QF ->> QF: Merge, sort & populate Results Cache
    QF -->> User: Stream final logs / metric series
```

---

### 5. Storage Schema (TSDB v13), Compaction & Retention

Loki stores all durable state in a single object store using the **Single Store TSDB (`tsdb`)** index engine and **v13 schema**, managed by the Compactor.

- **TSDB v13 Schema**:
  - Replaced the deprecated BoltDB Shipper (`boltdb-shipper`) as the mandatory production index format in Loki 3.x.
  - **Required for Modern Features**: Schema `v13` + `store: tsdb` is strictly required for **Structured Metadata**, **native OTLP ingestion**, and **Bloom Filters**.
  - Index tables roll over every `24h` (`period: 24h`), producing compact immutable TSDB blocks uploaded to the same bucket as chunks.
- **Compactor & Index-Aware Retention**:
  - Every `compaction_interval` (default `10m`), the Compactor merges per-ingester TSDB index files in each 24h table into a single per-tenant index file.
  - **Retention Algorithm**:
    1. Evaluates global `retention_period` and per-stream `retention_stream` overrides (ordered by `priority`).
    2. Removes expired chunk references from the compacted TSDB index and writes their chunk IDs to a deletion marker file.
    3. Uploads the rewritten index and waits `retention_delete_delay` (default `2h`) so Index Gateways reload the new index before the sweeper physically deletes chunk objects from S3/GCS.
  - **Never Conflict with Bucket Lifecycle Rules**: Object-store TTL rules (e.g., S3 Lifecycle Expiration) are index-unaware; deleting chunks before the Compactor removes their index references causes query errors (`chunk not found`). Always use Compactor retention, or set bucket lifecycle expiration strictly longer than `max(retention_period) + 24h` as a safety net only.
- **Log Entry Deletion API**:
  - Supports targeted deletion (e.g., PII/GDPR compliance) via `POST /loki/api/v1/delete` with a stream selector and time range; the Compactor asynchronously strips matching chunk references and rewrites affected chunks.

```yaml
# loki.yaml — Minimal production-oriented Single Store TSDB v13 configuration
auth_enabled: true # Enforce X-Scope-OrgID multi-tenancy header

server:
  http_listen_port: 3100
  grpc_listen_port: 9095

common:
  path_prefix: /var/loki
  replication_factor: 3
  ring:
    kvstore:
      store: memberlist
  storage:
    s3:
      bucketnames: prod-loki-chunks
      region: us-east-1

schema_config:
  configs:
    - from: "2026-01-01"
      store: tsdb
      object_store: s3
      schema: v13
      index:
        prefix: loki_index_
        period: 24h

ingester:
  chunk_encoding: snappy
  chunk_idle_period: 30m
  max_chunk_age: 2h
  chunk_target_size: 1572864 # 1.5 MiB
  wal:
    enabled: true
    dir: /var/loki/wal

compactor:
  working_directory: /var/loki/compactor
  compaction_interval: 10m
  retention_enabled: true
  retention_delete_delay: 2h
  retention_delete_worker_count: 150
  delete_request_store: s3

limits_config:
  allow_structured_metadata: true
  retention_period: 720h # 30 days default
  retention_stream:
    - selector: '{env="prod", service_name="payment-api"}'
      priority: 1
      period: 2160h # 90 days for payment audit logs
  ingestion_rate_mb: 16
  ingestion_burst_size_mb: 32
  max_streams_per_user: 10000
  max_query_length: 721h
```

---

### 6. Ruler: Alerting Rules & Recording Rules

The **Ruler** evaluates LogQL metric queries on a schedule, converting noisy raw log streams into low-cost Prometheus alerts and pre-computed time series.

- **Alerting Rules**: Evaluates a LogQL metric expression (e.g., 5xx rate per service) and forwards firing alerts directly to **Prometheus Alertmanager** using the same YAML schema as Prometheus.
- **Recording Rules**: Evaluates expensive LogQL aggregations (e.g., per-route latency or error counts) every `1m` and pushes the resulting numeric time series to Prometheus or Grafana Mimir via `remote_write`—making long-range SLO dashboards instant without rescanning terabytes of historical logs.
- **Rule Storage**: Rule groups are stored per tenant in object storage (S3/GCS), local files, or managed via the Ruler HTTP API (`/loki/api/v1/rules/{namespace}`).

```yaml
# rules/prod-checkout-alerts.yaml — Loki Ruler alerting & recording rules
groups:
  - name: checkout-slo-rules
    interval: 1m
    rules:
      # Recording rule: pre-compute per-service 5xx rate and remote-write to Prometheus/Mimir
      - record: service:http_5xx_logs:rate5m
        expr: |
          sum by (service_name) (
            rate({env="prod", namespace="checkout"} |= "status" | json | status >= 500 [5m])
          )

      # Alerting rule: fire to Alertmanager when checkout 5xx log rate exceeds 5/sec for 3m
      - alert: CheckoutHighErrorLogRate
        expr: |
          sum by (service_name) (
            rate({env="prod", namespace="checkout"} |= "ERROR" [5m])
          ) > 5
        for: 3m
        labels:
          severity: critical
        annotations:
          summary: "High error log rate on {{ $labels.service_name }}"
          description: '{{ $labels.service_name }} is emitting {{ $value | printf "%.2f" }} ERROR logs/sec.'
```

---

### 7. Multi-Tenancy, Limits & Operational Guardrails

Loki isolates teams and workloads within a shared cluster using mandatory tenant headers, **Shuffle Sharding**, and per-tenant runtime limits.

- **Multi-Tenancy (`X-Scope-OrgID`)**:
  - When `auth_enabled: true`, every write and read HTTP request must include an `X-Scope-OrgID: <tenant>` header (typically injected by an authenticating reverse proxy).
  - Storage keys, TSDB indexes, caches, retention policies, and query queues are strictly partitioned per tenant; cross-tenant querying is supported by passing pipe-delimited IDs (`X-Scope-OrgID: tenant-a|tenant-b`) when enabled.
  - When `auth_enabled: false`, all requests map to the default `fake` tenant.
- **Shuffle Sharding (Blast-Radius Isolation)**:
  - Instead of spreading a single noisy tenant across all Ingesters and Queriers, Shuffle Sharding assigns each tenant a deterministic random subset of $K$ nodes (e.g., `ingestion_tenant_shard_size: 6` out of 30 ingesters).
  - A runaway tenant that floods streams or runs abusive regex queries only saturates its assigned shard subset, leaving other tenants unaffected.
- **Essential Guardrail Limits (`limits_config`)**:

| Limit Key                                       | What It Protects Against                                | Typical Starting Guidance                                   |
| :---------------------------------------------- | :------------------------------------------------------ | :---------------------------------------------------------- |
| `ingestion_rate_mb` / `ingestion_burst_size_mb` | Single tenant saturating distributor/ingester bandwidth | `10`–`50` MB/s sustained; `2x` burst                        |
| `max_streams_per_user`                          | Label cardinality explosion OOM-killing ingesters       | `5000`–`50000` depending on cluster RAM                     |
| `max_label_names_per_series`                    | Over-labeled streams bloating TSDB index                | `15` (Loki default)                                         |
| `max_line_size`                                 | Giant stack traces / JSON dumps stalling chunk encoding | `256KB` (use `max_line_size_truncate: true` to avoid drops) |
| `reject_old_samples_max_age`                    | Out-of-order / stale backfill logs reopening old chunks | `168h` (7 days)                                             |
| `max_query_parallelism`                         | One heavy query starving all Querier workers            | `32` (tune to Querier count × concurrency)                  |
| `max_query_series`                              | High-cardinality LogQL `sum by` blowing up frontend RAM | `500`–`5000`                                                |
| `split_queries_by_interval`                     | Monolithic queries timing out instead of parallelizing  | `30m`–`1h`                                                  |

- **Runtime Overrides (`runtime_config`)**: Store per-tenant limit overrides in a hot-reloaded YAML file (watched every `10s`) so operators can raise or throttle a specific tenant during an incident without restarting Loki pods.

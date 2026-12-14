# BigQuery Architecture & Engineering Guide for PostgreSQL Backend Engineers

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Sep 12, 2026               |
| Last Updated  | Dec 14, 2026               |

## References

- [BigQuery Official Documentation: Storage Overview](https://cloud.google.com/bigquery/docs/storage_overview): Colossus distributed storage, Capacitor columnar format, and decoupled architecture
- [BigQuery Official Documentation: Pricing](https://cloud.google.com/bigquery/pricing): On-Demand (\$6.25/TiB), Editions slot-hours, storage tiers, and Storage Write API billing
- [BigQuery Official Documentation: GoogleSQL Reference](https://cloud.google.com/bigquery/docs/reference/standard-sql/query-syntax): `ARRAY`/`STRUCT`, `UNNEST`, `QUALIFY`, `PIVOT`/`UNPIVOT`, and `MERGE` syntax
- [BigQuery Official Documentation: Quotas & Limits](https://cloud.google.com/bigquery/quotas): Partition caps, DML concurrency/queue quotas, and interactive query queuing
- [GitHub: `goccy/bigquery-emulator`](https://github.com/goccy/bigquery-emulator): Standalone Go-based local BigQuery emulator with HTTP and gRPC endpoints for CI/CD testing
- [partition.md](./partition.md): Deep dive into BigQuery table partitioning, partition pruning, clustering, and cost guardrails
- [row_oriented_heap.md](../postgres/row_oriented_heap.md): PostgreSQL 8 KB row-oriented heap page layout and I/O mechanics
- [indexing.md](../postgres/indexing.md): PostgreSQL B-Tree, Hash, GiST, GIN, and BRIN disk-backed indexes
- [connection_pool.md](../postgres/connection_pool.md): PostgreSQL process-per-connection model and external poolers (PgBouncer, RDS Proxy)
- [window_function.md](../postgres/window_function.md): Analytical window functions (`ROW_NUMBER`, `OVER`, `PARTITION BY`) in PostgreSQL
- [logical_replication.md](../postgres/logical_replication.md): PostgreSQL logical WAL replication (`wal_level = logical`) for CDC ingestion into BigQuery

## Description

**Google Cloud BigQuery** is a serverless, distributed **OLAP (Online Analytical Processing)** data warehouse built for petabyte-scale batch aggregations and analytical SQL. Unlike **PostgreSQL**—an **OLTP** row store tuned for sub-millisecond point reads, row-level locking, and normalized 3NF schemas—BigQuery decouples dynamic compute slots from columnar storage so backend engineers can scan billions of rows without managing servers or indexes.

## Concepts

### 1. Paradigm Shift: PostgreSQL (OLTP) vs. BigQuery (OLAP)

Backend instincts optimized for transactional databases often cause high latency, mutation conflicts, or runaway cloud bills in BigQuery. Keep user-facing CRUD in PostgreSQL and replicate or stream data into BigQuery for analytics.

| Dimension          | PostgreSQL (OLTP)                                                                                                                                 | BigQuery (OLAP)                                                                                                                               | Backend Engineering Takeaway                                                                                 |
| :----------------- | :------------------------------------------------------------------------------------------------------------------------------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------- |
| **Workload**       | High-frequency point CRUD (`WHERE id = $1`, `UPDATE balance`); sub-ms to low tens of ms                                                           | Bulk aggregations, window functions, time-series (`SUM`, `GROUP BY`, `QUALIFY`); ~1–2s min init overhead, flat scaling to petabytes           | Never back real-time user CRUD endpoints with BigQuery; replicate OLTP state for analytics                   |
| **Storage Layout** | 8 KB row-oriented heap pages co-locating all columns of a row ([row_oriented_heap.md](../postgres/row_oriented_heap.md))                          | **Capacitor** columnar files on Colossus with per-type compression (RLE, Dictionary, Frame of Reference)                                      | Unused columns multiply I/O and scan cost; always project exact columns and avoid `SELECT *`                 |
| **Scaling Model**  | Coupled CPU/RAM + local disk (NVMe/EBS/PD); vertical resize or read replicas                                                                      | Fully decoupled: **Colossus** storage + **Dremel** dynamic slots over **Jupiter** (1+ Petabit/s)                                              | Store petabytes without idle compute VMs; burst to thousands of cores for seconds per query                  |
| **Indexing**       | Physical disk indexes (B-Tree, Hash, GiST, GIN, BRIN) pointing to `ctid` ($O(\log N)$) ([indexing.md](../postgres/indexing.md))                   | No B-Trees; **Partition Pruning** (coarse segments) + **Clustering** (sorted up to 4 cols + Zone Maps)                                        | Replace index design with partitioning + clustering aligned to `WHERE` filter order                          |
| **Concurrency**    | Process-per-connection (5–10 MB RAM each); requires PgBouncer / RDS Proxy (~500–2,000 max) ([connection_pool.md](../postgres/connection_pool.md)) | Stateless REST/gRPC async **Jobs** (`jobs.insert`); dynamic slot concurrency + up to 1,000 queued interactive queries per project per region  | Drop connection pool singletons; use stateless SDK clients with job polling and row iterators                |
| **ACID & Writes**  | Multi-statement ACID, MVCC + `VACUUM`, serializable isolation, `SELECT ... FOR UPDATE` row locks                                                  | Multi-statement DML with snapshot isolation; **no row-level locks** (rewrites columnar chunks; conflicts raise `400 Concurrent update table`) | Avoid frequent single-row `UPDATE` state machines; ingest append-only logs and resolve via `QUALIFY`/`MERGE` |
| **Cost Economics** | Fixed provisioned VM uptime (e.g., `db.r6g.2xlarge`: 8 vCPU, 64 GB RAM ~\$0.50/hr + storage)                                                      | Pay-per-query **On-Demand** (**\$6.25/TiB scanned**); unpartitioned 40 TiB scan = **\$250/run** ([partition.md](./partition.md))              | Cost control is code: enforce `dryRun`, `maximum_bytes_billed`, and `require_partition_filter`               |
| **Schema Design**  | Normalized **3NF** (`orders`, `order_items`, `customers`) joined via foreign keys in RAM                                                          | Denormalized **nested & repeated** fields (`ARRAY<STRUCT<...>>`) co-locating 1-to-many children inside the parent row                         | Embed child line-items/tags inside parent rows to avoid distributed network shuffle joins                    |

![bigquery_row_vs_columnar_storage.svg](./attachments/bigquery_row_vs_columnar_storage.svg)

---

### 2. Core Architecture: Colossus, Jupiter & Dremel

BigQuery executes petabyte-scale queries in seconds by combining three Google infrastructure layers orchestrated by **Borg**.

![bigquery_decoupled_architecture.svg](./attachments/bigquery_decoupled_architecture.svg)

- **Storage Layer (Colossus & Capacitor)**:
  - **Colossus** (successor to GFS) provides planet-scale distributed storage with automatic replication and Reed-Solomon erasure coding across fault domains.
  - **Capacitor** (Google's proprietary columnar format, analogous to Parquet/ORC) writes each column to separate compressed blocks using type-tailored encodings (**Run-Length Encoding**, **Dictionary Encoding**, **Frame of Reference**, **Bit-Packing**).
  - **Embedded Zone Maps**: Block headers record min/max values and null counts, letting workers skip entire multi-megabyte blocks without reading them.
- **Network Layer (Jupiter)**:
  - Provides **1+ Petabit/s** bisection bandwidth, eliminating the network I/O bottleneck so thousands of compute slots stream from Colossus at local-NVMe speeds.
- **Compute Layer (Dremel & Slots)**:
  - A **Slot** is a unit of virtual CPU and RAM dynamically allocated to a query.
  - **Hierarchical Execution Tree**: **Root Coordinator** (SQL parse, plan optimization, final `ORDER BY`/`LIMIT`, 24h result caching) → **Intermediate Mixers** (parallel branch coordination, partial aggregate merging) → **Leaf Slots** (Colossus reads over Jupiter, decompression, row filtering, vectorized evaluation).
  - **Dremel Dynamic Shuffle**: Workers exchange intermediate results through a dedicated remote memory tier rather than direct worker-to-worker sockets, decoupling worker lifecycles and preventing stragglers from crashing queries.

#### Interaction

```mermaid
sequenceDiagram
    autonumber
    actor App as Backend Client / API
    participant API as BigQuery API / Router
    box Compute Engine (Dremel)
        participant Root as Dremel Root Coordinator
        participant Mixers as Intermediate Mixers
        participant Leaves as Leaf Slots (Workers)
    end
    participant Jup as Jupiter Network (1+ Pb/s)
    box Distributed Storage (Colossus)
        participant Col as Capacitor Columnar Blocks
    end

    App->>API: Submit Query (POST /jobs)
    API->>Root: Parse SQL, prune metadata, assign slots
    Root->>Mixers: Fan-out execution tree
    Mixers->>Leaves: Dispatch partition & block scan tasks
    Leaves->>Jup: Request projected column blocks concurrently
    Jup->>Col: Fetch compressed Capacitor chunks (Zone Maps applied)
    Col-->>Leaves: Stream compressed column data
    Note over Leaves: Decompress, filter rows, partial aggregation
    Leaves-->>Mixers: Write & exchange via Dynamic Memory Shuffle
    Note over Mixers: Merge partial aggregates
    Mixers-->>Root: Final aggregation, ORDER BY & LIMIT
    Root-->>API: Persist result to temporary table / 24h cache
    API-->>App: Job complete + RowIterator
```

---

### 3. Cost Economics & Production Guardrails

In PostgreSQL, a bad query degrades latency; in BigQuery On-Demand, it directly bills your cloud account based on bytes pulled from Colossus.

- **Pricing Models**:
  - **On-Demand (Default)**: **\$6.25 per TiB** ($2^{40}$ bytes) scanned (first **1 TiB/month** free per billing account); dynamically assigns up to ~2,000 shared slots per project.
  - **Capacity-Based (BigQuery Editions — Standard, Enterprise, Enterprise Plus)**: Provisioned **slot-hours** with auto-scaling baselines and maximums for predictable multi-tenant budgets.
- **Two Classic Traps for PostgreSQL Engineers**:
  - **`SELECT *` Trap**: Forces Dremel to open every column's Capacitor files across the entire table instead of only projected columns.
  - **`LIMIT` Myth**: `SELECT * FROM massive_audit_log LIMIT 10` still scans the **entire table** (e.g., 50 TiB = **\$312.50**). `LIMIT` executes at the Root Coordinator _after_ Leaf Slots pull all blocks from storage—it only cuts network egress, not scan cost.
- **Deterministic Query Caching (24 Hours, \$0 / 0 Bytes Billed)**:
  - Requires all four conditions: identical query text, unmodified underlying tables, deterministic functions only (no `CURRENT_TIMESTAMP()`, `RAND()`, `SESSION_USER()`), and no active streaming buffer holding uncommitted rows.

```python
from google.cloud import bigquery

client = bigquery.Client()
sql = "SELECT event_id, user_id FROM `my_project.analytics.events`"

# 1. Dry Run ($0 cost estimation before running)
dry_cfg = bigquery.QueryJobConfig(dry_run=True, use_query_cache=False)
dry_job = client.query(sql, job_config=dry_cfg)
bytes_scanned = dry_job.total_bytes_processed
est_usd = (bytes_scanned / (1024**4)) * 6.25
print(f"Scanned: {bytes_scanned / (1024**2):.2f} MiB | Est. Cost: ${est_usd:.4f}")

# 2. Hard Budget Circuit Breaker (aborts before execution with 0 bytes billed if exceeded)
safe_cfg = bigquery.QueryJobConfig(
    maximum_bytes_billed=10 * 1024 * 1024 * 1024  # 10 GiB cap (~$0.06)
)
rows = client.query(sql, job_config=safe_cfg).result()
```

---

### 4. Physical Layout: Partitioning & Clustering (Replacing Indexes)

Because BigQuery has no B-Tree indexes, physical data layout is controlled with **Partitioning** (coarse Colossus segments) and **Clustering** (fine-grained sorted Capacitor blocks with Zone Maps). See [partition.md](./partition.md) for full mechanics and pruning pitfalls.

- **Partitioning Types**:
  - **Time-unit column**: `DATE`, `DATETIME`, or `TIMESTAMP` (e.g., `PARTITION BY DATE(created_at)`).
  - **Ingestion time**: System pseudo-column `_PARTITIONTIME` or `_PARTITIONDATE`.
  - **Integer range**: `RANGE_BUCKET` over an `INT64` key (e.g., `customer_id` 0 to 100,000, step 1,000).
- **Limits & Maintenance**:
  - Maximum **10,000 partitions** per table (daily partitioning covers ~27.4 years).
  - **Clustering** sorts up to **4 columns** inside each partition (column order matters) and runs **automatic background re-clustering** with zero manual `VACUUM`/`REINDEX` overhead.

| Feature               | PostgreSQL B-Tree Index              | BigQuery Partitioning                                | BigQuery Clustering                                |
| :-------------------- | :----------------------------------- | :--------------------------------------------------- | :------------------------------------------------- |
| **Granularity**       | Row-level pointer ($O(\log N)$)      | Coarse segment (Hour, Day, Month, Year, Int Range)   | Fine-grained Capacitor file blocks (Zone Maps)     |
| **Cost Impact**       | Adds write latency & disk/RAM bloat  | Directly slashes On-Demand scan cost (known upfront) | Further cuts scanned bytes dynamically at runtime  |
| **Max Allowed**       | Unlimited (subject to write penalty) | Exactly **1 column** (max 10,000 partitions)         | Up to **4 columns** (filter leading columns first) |
| **Ideal Cardinality** | High (`uuid`, `id`)                  | Low to medium (`date`, `month`)                      | High to low (`tenant_id`, `status`, `user_id`)     |
| **Maintenance**       | `VACUUM`, `REINDEX`                  | Automatic on insert                                  | Automatic background re-clustering (\$0)           |

```sql
CREATE TABLE `my_project.ecommerce.orders` (
    order_id STRING NOT NULL,
    tenant_id INT64 NOT NULL,
    user_id INT64 NOT NULL,
    order_status STRING,
    total_amount NUMERIC,
    items ARRAY<STRUCT<sku STRING, qty INT64, price NUMERIC>>,
    created_at TIMESTAMP
)
PARTITION BY DATE(created_at)
CLUSTER BY tenant_id, order_status, user_id
OPTIONS (
    description = "Partitioned by day and clustered by tenant/status for analytical filtering",
    require_partition_filter = true
);
```

---

### 5. GoogleSQL vs. PostgreSQL Syntax & Null Safety

BigQuery runs **GoogleSQL** (formerly Standard SQL; never use deprecated Legacy SQL). Its type names and error-handling primitives differ from PostgreSQL.

| PostgreSQL                    | BigQuery (GoogleSQL)     | Notes                                                                                       |
| :---------------------------- | :----------------------- | :------------------------------------------------------------------------------------------ |
| `BIGINT`, `INT8`              | `INT64`                  | 64-bit signed integer                                                                       |
| `DOUBLE PRECISION`            | `FLOAT64`                | 64-bit IEEE 754 floating point                                                              |
| `VARCHAR(n)`, `TEXT`          | `STRING`                 | Variable-length UTF-8; no length specifiers required                                        |
| `BYTEA`                       | `BYTES`                  | Variable-length raw binary                                                                  |
| `BOOLEAN`                     | `BOOL`                   | `TRUE`, `FALSE`, or `NULL`                                                                  |
| `NUMERIC(p, s)`               | `NUMERIC` / `BIGNUMERIC` | Fixed precision: `NUMERIC` supports 38 digits (scale 9); `BIGNUMERIC` supports ~76.8 digits |
| `TIMESTAMP WITH TIME ZONE`    | `TIMESTAMP`              | Absolute point in time in UTC (microsecond precision)                                       |
| `TIMESTAMP WITHOUT TIME ZONE` | `DATETIME`               | Civil calendar date and time independent of time zone                                       |
| `JSONB`                       | `JSON`                   | Native binary JSON with direct dot-notation path extraction                                 |

- **Safe Scalar Functions**: Instead of aborting a multi-terabyte query on a bad cast or zero denominator, use `SAFE_` variants to return `NULL`:

```sql
SELECT
    SAFE_CAST('invalid_number' AS INT64) AS parsed_int,            -- NULL instead of cast error
    SAFE_DIVIDE(total_revenue, total_visitors) AS rev_per_visitor, -- NULL instead of division_by_zero
    [10, 20, 30][SAFE_OFFSET(5)] AS out_of_bounds_item;            -- NULL instead of out-of-bounds error
```

---

### 6. Nested & Repeated Data (`ARRAY` & `STRUCT`)

Distributed joins shuffle gigabytes across worker slots. BigQuery avoids 1-to-many joins by physically co-locating child records inside parent rows using `STRUCT` and `ARRAY`.

![bigquery_nested_vs_normalized.svg](./attachments/bigquery_nested_vs_normalized.svg)

- **`STRUCT`** (record/object): Named, typed container for a single nested entity (e.g., `address STRUCT<city STRING, zip STRING>`).
- **`ARRAY<T>`** (repeated field): Ordered list of zero or more elements of type `T`.
- **`ARRAY<STRUCT<...>>`**: A table embedded inside a row (e.g., order line items inside `orders`), still stored columnarly inside Capacitor.
- **`UNNEST` Semantics**: `CROSS JOIN UNNEST(o.items)` drops parent rows whose array is empty; use `LEFT JOIN UNNEST(o.items)` to preserve them.

```sql
-- 1. Flatten repeated line items without joining a second table
SELECT
    o.order_id,
    o.created_at,
    item.sku,
    item.qty,
    item.price,
    (item.qty * item.price) AS line_total
FROM `my_project.ecommerce.orders` o
CROSS JOIN UNNEST(o.items) AS item
WHERE DATE(o.created_at) = '2026-03-01'
  AND item.price > 25.0;

-- 2. Preserve orders that have empty item arrays
SELECT
    o.order_id,
    IFNULL(item.sku, 'NO_ITEMS') AS sku
FROM `my_project.ecommerce.orders` o
LEFT JOIN UNNEST(o.items) AS item;

-- 3. Pack rows back into bounded nested arrays with ARRAY_AGG
SELECT
    user_id,
    COUNT(1) AS total_events,
    ARRAY_AGG(STRUCT(event_name, event_time) ORDER BY event_time DESC LIMIT 5) AS latest_events
FROM `my_project.analytics.events`
GROUP BY user_id;
```

---

### 7. Power Clauses: `QUALIFY`, `PIVOT` / `UNPIVOT` & `MERGE`

GoogleSQL provides native analytical clauses that replace verbose CTEs, manual conditional aggregation, and multi-statement ETL upserts.

#### a. Filtering Window Functions with `QUALIFY`

In PostgreSQL, filtering window outputs (`ROW_NUMBER()`, `RANK()`) requires wrapping the query in a CTE or subquery (see [window_function.md](../postgres/window_function.md)). BigQuery evaluates **`QUALIFY`** directly after window functions in a single pass.

```sql
-- PostgreSQL pattern (requires CTE boilerplate):
WITH ranked_events AS (
    SELECT user_id, event_name, created_at,
           ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY created_at DESC) AS rn
    FROM events
)
SELECT user_id, event_name, created_at FROM ranked_events WHERE rn = 1;

-- BigQuery pattern (single-pass QUALIFY):
SELECT user_id, event_name, created_at
FROM `my_project.analytics.events`
WHERE DATE(created_at) >= '2026-03-01'
QUALIFY ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY created_at DESC) = 1;
```

#### b. Reshaping Tables with `PIVOT` & `UNPIVOT`

`PIVOT` rotates row categories into aggregated columns (replacing verbose PostgreSQL `CASE WHEN` conditional aggregations or `tablefunc`/`crosstab`); `UNPIVOT` normalizes wide columns back into key-value rows.

- **`PIVOT` Rules**:
  - **Aggregation Aliases**: Mandatory when specifying multiple aggregate expressions (`SUM(...) AS revenue, COUNT(1) AS order_count`).
  - **Static `FOR ... IN (...)`**: Pivot categories must be static literals; dynamic lists require `EXECUTE IMMEDIATE`.
  - **Output Naming**: Columns are named `<aggregation_alias>_<pivot_value>` (e.g., `revenue_COMPLETED`). Unmatched categories yield `NULL` for `SUM()` and `0` for `COUNT(1)`.
- **`UNPIVOT` Rules**:
  - **`EXCLUDE NULLS` (Default)**: Drops output rows whose unpivoted value is `NULL` (use `INCLUDE NULLS` to retain them).

> [!WARNING]
> **Implicit `GROUP BY` Trap in `PIVOT`**: BigQuery implicitly groups by **every input column** not referenced in an aggregate or the `FOR` clause. Always project only the grouping key, pivot key, and metric columns inside the input subquery—passing `SELECT *` includes `order_id`/`created_at` and prevents aggregation.

```sql
-- PIVOT: Narrow rows -> Wide status columns per tenant
SELECT * FROM (
    SELECT tenant_id, order_status, total_amount
    FROM `my_project.ecommerce.orders`
    WHERE created_at >= TIMESTAMP '2026-01-01 00:00:00'
)
PIVOT (
    SUM(total_amount) AS revenue,
    COUNT(1) AS order_count
    FOR order_status IN ('PENDING', 'COMPLETED', 'CANCELLED')
);

-- UNPIVOT: Wide quarterly columns -> Normalized rows (default EXCLUDE NULLS)
SELECT tenant_id, quarter, revenue
FROM `my_project.ecommerce.tenant_quarterly_revenue`
UNPIVOT (
    revenue FOR quarter IN (
        q1_revenue AS 'Q1',
        q2_revenue AS 'Q2',
        q3_revenue AS 'Q3',
        q4_revenue AS 'Q4'
    )
);
```

- **Transformation Examples**:
  - **`PIVOT` Input → Output**: `(tenant_1, PENDING, 100)`, `(tenant_1, COMPLETED, 250)`, `(tenant_1, COMPLETED, 150)`, `(tenant_2, COMPLETED, 500)` becomes:

| `tenant_id` | `revenue_PENDING` | `order_count_PENDING` | `revenue_COMPLETED` | `order_count_COMPLETED` | `revenue_CANCELLED` | `order_count_CANCELLED` |
| :---------- | :---------------- | :-------------------- | :------------------ | :---------------------- | :------------------ | :---------------------- |
| `tenant_1`  | `100.00`          | `1`                   | `400.00`            | `2`                     | `NULL`              | `0`                     |
| `tenant_2`  | `NULL`            | `0`                   | `500.00`            | `1`                     | `NULL`              | `0`                     |

- **`UNPIVOT` Input → Output**: `(tenant_1, q1=12000, q2=15000, q3=NULL, q4=18000)` with default `EXCLUDE NULLS` produces 3 rows: `(tenant_1, Q1, 12000)`, `(tenant_1, Q2, 15000)`, `(tenant_1, Q4, 18000)`.

#### c. Atomic Upserts & CDC Sync with `MERGE`

`MERGE` performs atomic `INSERT`, `UPDATE`, and `DELETE` against a persisted target table (views and external tables cannot be targets) in a single distributed hash join—the standard pattern for **CDC** (Debezium, Fivetran, Kafka, Datastream) and **SCD Type 1**.

- **Clause Evaluation**:
  - `WHEN MATCHED [AND cond]`: Evaluated **top-to-bottom**; first matching branch runs per row.
  - `WHEN NOT MATCHED [BY TARGET] [AND cond]`: Source row absent in target → typically `INSERT`.
  - `WHEN NOT MATCHED BY SOURCE [AND cond]`: Target row absent in source → ideal for full-snapshot soft deletes (`UPDATE SET status = 'CANCELLED'`) or purges.
- **Performance & Quota Guardrails**:
  - **Prune Target Partitions in `ON`**: Without a partition bound (e.g., `AND T.created_at >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 14 DAY)`), `MERGE` scans every historical partition.
  - **Cluster on Join Key**: `CLUSTER BY user_id` reduces hash-join shuffle I/O.
  - **Batch Micro-Merges**: Mutating DML (`UPDATE`/`DELETE`/`MERGE`) allows up to **2 concurrent running + 20 queued** statements per table, and partitioned tables cap at **5,000 partition modifications/day** (excluding streaming inserts). Batch `MERGE` every **5–15 minutes**, or use **Storage Write API CDC** (BigLake row-level deletion masks).

> [!CAUTION]
> **Cardinality Invariant**: Each target row can match **at most one** source row. Duplicate join keys in the source batch abort the entire statement with `UPDATE/MERGE must match at most one source row for each target row`. Always deduplicate the source inline with `QUALIFY ROW_NUMBER() OVER (...) = 1`.

| Characteristic              | PostgreSQL (`INSERT ... ON CONFLICT` / `MERGE`)          | BigQuery (`MERGE`)                                                    |
| :-------------------------- | :------------------------------------------------------- | :-------------------------------------------------------------------- |
| **Execution Mechanism**     | B-Tree index lookup with row-level locks on heap pages   | Distributed hash join across slots; rewrites/delta-masks blocks       |
| **Optimal Workload**        | Low-latency single-row or small-batch upserts            | High-latency bulk merges (millions of rows per batch)                 |
| **Concurrency Limits**      | Thousands of concurrent transactions                     | Up to **2 concurrent running** + **20 queued** mutating DML per table |
| **`NOT MATCHED BY SOURCE`** | Supported in **PostgreSQL 17+** (`MERGE` added in PG 15) | Native and optimized for large distributed snapshot syncs             |
| **Cost Impact**             | Fixed server CPU/RAM                                     | Billed by total bytes scanned in Target + Source tables               |

```sql
-- 1. Production CDC MERGE with inline QUALIFY deduplication & partition pruning
MERGE `my_project.analytics.users` T
USING (
    SELECT *
    FROM `my_project.staging.user_cdc_events`
    QUALIFY ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY event_timestamp DESC) = 1
) S
ON T.user_id = S.user_id
   AND T.created_at >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 14 DAY)
WHEN MATCHED AND S.op_type = 'DELETE' THEN
    DELETE
WHEN MATCHED AND S.op_type = 'UPDATE' THEN
    UPDATE SET T.email = S.email, T.full_name = S.full_name, T.updated_at = S.updated_at
WHEN NOT MATCHED BY TARGET AND S.op_type = 'INSERT' THEN
    INSERT (user_id, email, full_name, created_at, updated_at)
    VALUES (S.user_id, S.email, S.full_name, S.created_at, S.updated_at);

-- 2. Full snapshot sync with WHEN NOT MATCHED BY SOURCE (soft-delete dropped rows)
MERGE `my_project.analytics.active_subscriptions` T
USING `my_project.staging.stripe_daily_snapshot` S
ON T.subscription_id = S.subscription_id
WHEN MATCHED THEN
    UPDATE SET T.status = S.status, T.plan_id = S.plan_id, T.synced_at = CURRENT_TIMESTAMP()
WHEN NOT MATCHED BY TARGET THEN
    INSERT (subscription_id, customer_id, status, plan_id, synced_at)
    VALUES (S.subscription_id, S.customer_id, S.status, S.plan_id, CURRENT_TIMESTAMP())
WHEN NOT MATCHED BY SOURCE THEN
    UPDATE SET T.status = 'CANCELLED', T.synced_at = CURRENT_TIMESTAMP();
```

##### Interaction

```mermaid
flowchart TD
    S["Source Batch S (Deduplicated via QUALIFY)"] --> J{"Hash Join: ON T.user_id = S.user_id"}
    J -->|"Matched"| M{"S.op_type = 'DELETE'?"}
    M -->|"Yes"| Del["DELETE Target Row"]
    M -->|"No"| Upd["UPDATE Target Columns"]
    J -->|"Not Matched by Target"| InsCheck{"S.op_type = 'INSERT'?"}
    InsCheck -->|"Yes"| Ins["INSERT New Row into Target"]
    J -->|"Not Matched by Source"| Src["Optional: Soft-Delete or DELETE (Snapshot Sync)"]
```

---

### 8. Data Ingestion & Backend Integration Patterns

Choose between zero-cost batch load jobs and low-latency gRPC streaming based on freshness SLAs.

| Method                 | Latency    | Pricing                                        | Throughput             | Best Fit                                                                                  |
| :--------------------- | :--------- | :--------------------------------------------- | :--------------------- | :---------------------------------------------------------------------------------------- |
| **Batch Load Jobs**    | Minutes    | **FREE** compute (pay GCS + BQ storage only)   | GB to TB per job       | Hourly/daily ETL, DB snapshot exports, Parquet/Avro/ORC/CSV/JSON                          |
| **Storage Write API**  | Sub-second | **\$0.025 / GiB** (first **2 TiB/month free**) | Millions of rows / sec | Real-time events, CDC pipelines, payment audit logs (gRPC Protobuf, Exactly-Once offsets) |
| **Legacy `insertAll`** | Sub-second | \$0.01 / 200 MiB (~\$0.05 / GiB), no free tier | Limited                | Deprecated for new projects — use Storage Write API instead                               |

- **Batch Load via CLI** (zero compute cost from GCS):

```shell
bq load \
    --source_format=PARQUET \
    --time_partitioning_field=created_at \
    --clustering_fields=tenant_id,user_id \
    my_project:analytics.events \
    gs://my-bucket/events/2026/03/*.parquet
```

- **Streaming via Storage Write API (Go `managedwriter`)**: Supports Exactly-Once delivery with committed streams/offsets or at-least-once with `DefaultStream`.

```go
package main

import (
	"context"
	"fmt"

	storage "cloud.google.com/go/bigquery/storage/managedwriter"
)

func openEventStream(ctx context.Context, projectID, datasetID, tableID string) (*storage.ManagedStream, error) {
	client, err := storage.NewClient(ctx)
	if err != nil {
		return nil, fmt.Errorf("storage.NewClient: %w", err)
	}
	tableRef := fmt.Sprintf("projects/%s/datasets/%s/tables/%s", projectID, datasetID, tableID)

	// ManagedStream handles connection pooling, reconnects, and flow control
	return client.NewManagedStream(ctx,
		storage.WithDestinationTable(tableRef),
		storage.WithType(storage.DefaultStream),
	)
}
```

- **PostgreSQL-to-BigQuery CDC Pipeline**:
  1. Enable PostgreSQL `wal_level = logical` ([logical_replication.md](../postgres/logical_replication.md)).
  2. Extract changes via **Debezium** or **Google Cloud Datastream**, transported over **Pub/Sub** or **Kafka**.
  3. Stream append-only CDC records into a partitioned raw table (`raw_orders_cdc`).
  4. Expose live state via a `QUALIFY` view and compact hourly into a consolidated table via scheduled `MERGE`:

```sql
CREATE VIEW `my_project.analytics.v_current_orders` AS
SELECT * EXCEPT (cdc_op, cdc_timestamp)
FROM `my_project.analytics.raw_orders_cdc`
QUALIFY ROW_NUMBER() OVER (PARTITION BY order_id ORDER BY cdc_timestamp DESC) = 1
    AND cdc_op != 'D';
```

#### Interaction

```mermaid
flowchart LR
    subgraph Batch["Batch Ingestion (Free Compute)"]
        App1["Backend App"] -->|"Parquet / Avro"| GCS["Cloud Storage (GCS)"]
        GCS -->|"bq load Job"| BQ1["BigQuery Native Table"]
    end

    subgraph Stream["Streaming Ingestion (Sub-Second)"]
        App2["Backend / Kafka / Datastream"] -->|"gRPC Protobuf"| SW["Storage Write API"]
        SW --> Buf["Streaming Buffer"]
        Buf -->|"Auto Background Flush"| Cap["Capacitor Columnar Storage"]
    end
```

---

### 9. Development Environments & Platform Capabilities

#### a. Free Sandbox, Public Datasets & Local CI Emulator

- **BigQuery Sandbox** (100% free, no credit card via [Google Cloud Console](https://console.cloud.google.com/bigquery)): **10 GiB** active storage + **1 TiB/month** query processing, **60-day** default table expiration, On-Demand only.
- **Public Datasets**: Query production-scale tables in `bigquery-public-data` immediately (e.g., 100M+ Stack Overflow posts):

```sql
SELECT
    EXTRACT(YEAR FROM creation_date) AS post_year,
    COUNT(1) AS total_posts,
    ROUND(AVG(score), 2) AS avg_score
FROM `bigquery-public-data.stackoverflow.posts_questions`
WHERE creation_date >= TIMESTAMP '2020-01-01 00:00:00'
GROUP BY post_year
ORDER BY post_year DESC;
```

- **Local Emulator (`goccy/bigquery-emulator`)**: Standalone Go server supporting GoogleSQL over HTTP (`9050`) and gRPC Storage API (`9060`) for fast CI/CD tests without GCP credentials.

```yaml
# docker-compose.yml
services:
  bigquery-emulator:
    image: ghcr.io/goccy/bigquery-emulator:latest
    ports:
      - "9050:9050" # HTTP REST
      - "9060:9060" # gRPC Storage API
    command:
      - --project=test-project
      - --dataset=test_dataset
```

```python
from google.api_core.client_options import ClientOptions
from google.auth.credentials import AnonymousCredentials
from google.cloud import bigquery

client = bigquery.Client(
    project="test-project",
    client_options=ClientOptions(api_endpoint="http://localhost:9050"),
    credentials=AnonymousCredentials(),  # Bypass ADC for local emulator
)
for row in client.query("SELECT 1 AS status").result():
    print(row.status)  # Output: 1
```

#### b. Time Travel, Zero-Copy Clones/Snapshots, Materialized Views, BI Engine & BigLake

- **Time Travel**: Automatic change history (**7 days** default, configurable 2–7 days) queryable without restoring backups:

```sql
SELECT COUNT(1)
FROM `my_project.analytics.users`
FOR SYSTEM_TIME AS OF TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 2 HOUR);
```

- **Zero-Copy Clones & Snapshots**: Copy-on-write storage (billed only for rows that diverge after creation):

```sql
-- Writable copy-on-write table for staging/QA:
CREATE TABLE `my_project.staging.users_clone`
CLONE `my_project.analytics.users`;

-- Read-only point-in-time backup snapshot (supports expiration_timestamp):
CREATE SNAPSHOT TABLE `my_project.staging.users_snapshot_20260301`
CLONE `my_project.analytics.users`;
```

- **Materialized Views (Auto-Refresh & Smart Rewrite)**: Incrementally refreshed in the background without blocking writes. Queries targeting the base table are **automatically rewritten** by the optimizer to read the MV whenever it satisfies the aggregation:

```sql
CREATE MATERIALIZED VIEW `my_project.analytics.mv_daily_tenant_revenue`
PARTITION BY order_date
CLUSTER BY tenant_id
AS
SELECT
    DATE(created_at) AS order_date,
    tenant_id,
    COUNT(1) AS total_orders,
    SUM(total_amount) AS total_revenue
FROM `my_project.ecommerce.orders`
GROUP BY 1, 2;
```

- **BigQuery BI Engine**: Distributed in-memory cache that accelerates SQL queries to **10–100 ms** transparently without code changes—useful for BI dashboards or low-latency analytical APIs.
- **BigLake & External Tables**: Query Parquet, ORC, Avro, Apache Iceberg, and Delta Lake directly on GCS, AWS S3, or Azure Blob Storage with unified row- and column-level access control.

---

### 10. Anti-Patterns & Production Best Practices

- **Anti-Patterns to Avoid**:
  - **Never use `SELECT *` in production**: Every unreferenced column multiplies I/O and On-Demand billing.
  - **Never rely on `LIMIT` to save cost**: `LIMIT` runs at the Root Coordinator after full storage scans complete.
  - **Never execute single-row `INSERT ... VALUES` in loops**: Hits DML throttling/partition modification limits—use Storage Write API or batch load jobs.
  - **Never run frequent single-row `UPDATE` mutations**: Rewrites columnar chunks and triggers `400 Concurrent update table` errors; stream append-only events and deduplicate with `QUALIFY`.
  - **Never join massive unclustered tables on random string keys**: Triggers heavy distributed shuffles; join on partitioned/clustered keys or integer IDs.
  - **Never leave large tables without `require_partition_filter = true`**: Prevents accidental full-table scans from dashboards or ad-hoc queries.
- **Production Best Practices**:
  - **Automate `dryRun` checks** in CI/CD and staging to validate `total_bytes_processed` before deploying queries.
  - **Set `maximum_bytes_billed`** on all backend SDK clients as a hard budget circuit breaker.
  - **Denormalize 1-to-many entities with `ARRAY<STRUCT>`** to eliminate distributed shuffle joins.
  - **Order `CLUSTER BY` columns by filter frequency** (most selective/frequently filtered column first).
  - **Use `APPROX_COUNT_DISTINCT`** (HyperLogLog++, ~1% relative error) instead of exact `COUNT(DISTINCT uuid)` on billions of rows to avoid shuffling every distinct string across slots.
  - **Use BigQuery Storage Read API (gRPC Arrow)** instead of REST pagination when exporting millions of rows to backend services.

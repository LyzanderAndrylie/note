# NATS.io: Core Architecture & JetStream Engineering Guide

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Dec 4, 2026                |
| Last Updated  | Dec 4, 2026                |

## References

- [NATS Documentation](https://docs.nats.io/): Official architecture, Core NATS, JetStream, topologies, and security reference
- [NATS Protocol](https://docs.nats.io/reference/reference-protocols/nats-protocol): Lightweight text-based wire protocol (`PUB`, `SUB`, `MSG`, `HPUB`, `PING`/`PONG`)
- [JetStream Documentation](https://docs.nats.io/nats-concepts/jetstream): Built-in Raft-backed persistence, streams, consumers, Key-Value, and Object Store
- [kafka.md](./kafka.md): Companion guide to Apache Kafka's partitioned commit-log architecture for comparison
- [backpressure.md](./backpressure.md): Flow control and slow-consumer protection in distributed messaging
- [dlq.md](./dlq.md): Isolating poison-pill messages using JetStream max-delivery advisories
- [outbox.md](./outbox.md): Atomic database updates and event publishing without dual writes
- [tls.md](../auth/tls.md): Transport encryption and mutual TLS (mTLS) client authentication
- [jwt.md](../auth/jwt.md): JSON Web Token structure and signature verification used by NATS decentralized auth
- [oidc.md](../auth/oidc.md): OpenID Connect federation integrated via NATS Auth Callout

## Description

**NATS.io** is a lightweight, high-performance, cloud-native **connective messaging system** written in Go that unifies microservice RPC, pub/sub, and durable event streaming in a single binary (`nats-server`). It pairs ultra-low-latency, ephemeral **Core NATS** messaging with **JetStream**, a built-in Raft-replicated persistence engine providing durable streams, work queues, Key-Value stores, and Object Stores.

## Concepts

### 1. Subjects, Wildcards & Location Transparency

NATS routes all messages using **subjects**—hierarchical, dot-separated strings (e.g., `orders.us.created`)—rather than hostnames, IP addresses, or rigid topic-partition tuples.

- **Subject Wildcards**:
  - `*` matches **exactly one token** (e.g., `orders.*.created` matches `orders.us.created` and `orders.eu.created`, but not `orders.us.east.created`).
  - `>` matches **one or more trailing tokens** and must appear at the end (e.g., `orders.>` matches `orders.us`, `orders.us.created`, and `orders.eu.refund.v2`).
- **Location Transparency**: Publishers and subscribers only know subject names. Services can move across containers, regions, or edge devices without changing client addresses or DNS.
- **Lightweight Wire Protocol**: Uses a simple text-framed TCP protocol (`PUB`, `SUB`, `MSG`, `HPUB`, `HMSG`, `PING`/`PONG`) with minimal framing overhead, enabling sub-millisecond latency and millions of messages per second per server.

```shell
# Subscribe to all order events across any region
nats sub "orders.*.created"

# Subscribe to everything under orders
nats sub "orders.>"

# Publish a message with a custom header
nats pub orders.us.created '{"order_id":"ord-42"}' -H "X-Region:us-east"
```

---

### 2. Core NATS Messaging Patterns (At-Most-Once)

**Core NATS** operates purely in memory with **at-most-once** ("fire-and-forget") delivery: if no subscriber is currently listening on a subject, the message is dropped immediately.

- **Publish-Subscribe (1:N Fan-Out)**: Every active subscriber whose subject filter matches receives a copy of the message.
- **Queue Groups (Competing Consumers)**: Multiple subscribers specifying the same **queue group** name form a load-balanced pool—NATS delivers each message to **one random member** of the group. Unlike Kafka, horizontal scaling is not capped by a fixed partition count.
- **Request-Reply (RPC & Scatter-Gather)**:
  - The requester subscribes to a unique ephemeral inbox subject (`_INBOX.<random>`) and publishes a request with `reply-to` set to that inbox.
  - Any service subscribed to the request subject (typically in a queue group) processes the request and publishes the response to the `reply-to` subject.
  - Supports both **1:1 RPC** (wait for first reply) and **1:N scatter-gather** (collect multiple replies within a timeout).

#### Interaction

```mermaid
sequenceDiagram
    participant Client as Requester
    participant NATS as NATS Server
    participant S1 as Pricing Worker 1 (Queue: pricing)
    participant S2 as Pricing Worker 2 (Queue: pricing)

    Client->>NATS: SUB _INBOX.9f2a (auto-unsub after 1)
    Client->>NATS: PUB pricing.quote reply-to=_INBOX.9f2a
    NATS->>S1: MSG pricing.quote reply-to=_INBOX.9f2a
    Note over S2: Queue group ensures only 1 worker handles request
    S1->>NATS: PUB _INBOX.9f2a {"price": 49.99}
    NATS-->>Client: MSG _INBOX.9f2a {"price": 49.99}
```

```shell
# Start two load-balanced responders in the same queue group
nats reply "pricing.quote" --queue=pricing '{"price": 49.99}'

# Send a synchronous request and wait for the reply
nats request "pricing.quote" '{"sku":"book-123"}'
```

---

### 3. JetStream: Persistence, Streams & Consumers

**JetStream** is NATS's built-in persistence and streaming engine (enabled via `nats-server -js`), adding Raft-backed durability, replay, **at-least-once**, and **exactly-once** delivery without external dependencies.

#### a. Raft Architecture, Storage & Stream Limits

JetStream separates cluster metadata consensus from data consensus using independent Raft groups:

- **Meta-Group (`_meta_`)**: A single cluster-wide Raft group storing stream/consumer definitions, account limits, and replica placement.
- **Stream & Consumer Raft Groups**: Each replicated stream (and replicated durable consumer) runs its own Raft group (`replicas=3` or `5`) with a leader handling writes and followers replicating quorum commits.
- **Storage & Placement**:
  - Supports `file` (persistent disk) and `memory` (in-RAM) storage engines.
  - **Placement Tags** (`--cluster`, `--tag`) pin streams to specific regions, NVMe tiers, or compliance zones.
  - **Horizontal Scaling**: Because a single stream has one Raft leader, scale write throughput beyond a single leader by **subject partitioning** (splitting subjects across multiple streams via deterministic subject mapping, e.g., `orders.{{partition(8,1)}}.*`).
- **Retention & Discard Policies**:
  - **Discard Policy**: When a `Limits` stream hits `max_msgs`, `max_bytes`, `max_age`, or `max_msgs_per_subject`, `DiscardOld` (default) evicts the oldest records, while `DiscardNew` (or `DiscardNewPerSubject`) rejects new publishes to apply strict backpressure.
  - **Direct Get (`allow_direct=true`)**: Allows fast key/last-message lookups directly from any replica without going through Raft consensus.
  - **Rollups (`allow_rollup=true`)**: Publishing a snapshot with header `Nats-Rollup: sub` (or `all`) atomically purges all prior messages for that subject (or stream) and replaces them with the new record.

| Retention Policy | Deletion Rule                                                           | Primary Use Case                             |
| :--------------- | :---------------------------------------------------------------------- | :------------------------------------------- |
| `Limits`         | Drops oldest (or rejects new) when `max_msgs`, `max_bytes`, or `max_age` is hit | Event logs, audit trails, replayable streams |
| `WorkQueue`      | Deletes a message immediately once acknowledged by a consumer           | Distributed task/job queues                  |
| `Interest`       | Retains a message only while at least one subscribed consumer needs it  | Durable pub/sub with multiple services       |

#### b. Publishing Semantics & Optimistic Concurrency

Unlike Core NATS fire-and-forget, JetStream publishes return a **`PubAck`** confirming the message was persisted by a Raft quorum (including `stream`, assigned `seq`, and `duplicate` flag).

| Publish Header                   | Behavior                                                                         | Use Case                                       |
| :------------------------------- | :------------------------------------------------------------------------------- | :--------------------------------------------- |
| `Nats-Msg-Id`                    | Deduplicates retried publishes within `duplicate_window` (default `2` min)       | Idempotent producers & exactly-once ingestion  |
| `Nats-Expected-Stream`           | Rejects publish if target subject does not map to the expected stream name       | Preventing accidental misrouting               |
| `Nats-Expected-Last-Seq`         | Rejects publish if the stream's last sequence does not match                     | Stream-wide compare-and-swap (CAS)             |
| `Nats-Expected-Last-Subject-Seq` | Rejects publish if the subject's last sequence does not match (`0` = must be new) | Lock-free event sourcing / entity concurrency  |
| `Nats-Expected-Last-Msg-Id`      | Rejects publish if the previous message's `Nats-Msg-Id` does not match           | Strictly ordered idempotent message chaining   |

#### c. Consumers: Pull, Durable, Ordered & Ack Lifecycle

A **JetStream Consumer** is a stateful view over a stream that tracks delivery/ack cursors and supports server-side **subject filtering** (`filter_subject`, e.g., `orders.us.*`) and replay policies (`All`, `Last`, `LastPerSubject`, `New`, `ByStartSeq`, `ByStartTime`).

- **Durable vs. Ephemeral**:
  - **Durable** consumers retain their name and cursor across restarts until deleted or idle past `inactive_threshold`.
  - **Ephemeral** consumers auto-delete shortly after clients disconnect.
- **Pull vs. Push Consumers**:
  - **Pull consumers** are recommended for production—workers explicitly fetch batches (`Fetch` / `Consume`) on demand for natural [backpressure.md](./backpressure.md) and zero-rebalance horizontal scaling.
  - Key flow-control knobs: `max_ack_pending` (caps unacknowledged in-flight messages across all workers), `max_waiting` (max queued pull requests), and `ack_wait` (redelivery timeout).
- **Ordered Consumers**: Lightweight ephemeral consumers guaranteeing strict sequence order; if a sequence gap or disconnect occurs, the client automatically recreates the consumer from the last seen sequence (ideal for projections and read-only replays).
- **Acknowledgments, Backoff & DLQ**:
  - `Ack()` marks complete; `AckSync()` (double-ack) waits for the server to persist the ack before returning (used with `Nats-Msg-Id` for exactly-once processing).
  - `Nak()` / `NakWithDelay(d)` requests immediate or delayed redelivery; `InProgress()` resets `ack_wait` for long-running jobs; `Term()` permanently stops redelivery.
  - Configure a server-side **`backoff`** array (e.g., `10s, 30s, 2m`) to space out automatic redeliveries before hitting `max_deliver`.
  - Subscribe to `$JS.EVENT.ADVISORY.CONSUMER.MAX_DELIVERIES.<stream>.<consumer>` (or route failed payloads explicitly) to implement a [dlq.md](./dlq.md).

##### Interaction

```mermaid
sequenceDiagram
    participant Pub as Producer
    participant Stream as JetStream Stream (Raft R=3)
    participant Worker as Pull Consumer Worker
    participant DLQ as Advisory / DLQ Handler

    Pub->>Stream: Publish orders.us.created (Nats-Msg-Id: m-1)
    Stream-->>Pub: PubAck (seq: 101, duplicate: false)
    Worker->>Stream: Fetch next batch (max_ack_pending)
    Stream-->>Worker: Deliver seq 101 (attempt 1)
    Worker->>Stream: NakWithDelay (30s)
    Note over Stream,Worker: After 30s backoff, redeliver until max_deliver
    Stream-->>Worker: Deliver seq 101 (attempt 5 - final)
    Worker->>Stream: Nak (failed)
    Stream-->>DLQ: Publish MAX_DELIVERIES advisory (seq 101)
```

#### d. Stream Composition: Mirrors, Sources & Subject Transforms

JetStream streams can be composed across clusters, regions, and accounts without external ETL pipelines:

- **Mirror (1:1)**: Maintains an exact, asynchronous read-only replica of a single origin stream (preserving original sequence numbers and timestamps)—ideal for cross-region disaster recovery or local read replicas.
- **Source (N:1)**: Aggregates multiple streams (even across regions, leaf nodes, or accounts) into one unified stream for centralized analytics or global event aggregation.
- **Subject Transforms**: Rewrite subjects on ingest or during sourcing (e.g., mapping `orders.<region>.<id>` → `<region>.orders.<id>` or adding partition tokens).
- **Republish**: Automatically republishes stored stream messages (full payload or headers-only) to a Core NATS subject for lightweight real-time notifications.

##### Interaction

```mermaid
flowchart LR
    P1["US Producers"] -->|"orders.us.*"| S1["Stream: ORDERS_US<br>(US-East Cluster)"]
    P2["EU Producers"] -->|"orders.eu.*"| S2["Stream: ORDERS_EU<br>(EU-West Cluster)"]
    S1 -->|"Source (N:1)"| SG["Stream: ORDERS_GLOBAL<br>(Analytics Hub)"]
    S2 -->|"Source (N:1)"| SG
    S1 -.->|"Mirror (1:1 DR)"| SDR["Stream: ORDERS_US_MIRROR<br>(US-West Cluster)"]
    SG -->|"filter: orders.us.*"| C1["Pull Consumer:<br>us-billing"]
    SG -->|"filter: orders.eu.*"| C2["Pull Consumer:<br>eu-billing"]
```

```shell
# Create a replicated file-backed stream capturing orders.>
nats stream add ORDERS \
  --subjects="orders.>" \
  --storage=file --replicas=3 \
  --retention=limits --discard=old --max-age=7d \
  --dupe-window=2m --allow-direct --defaults

# Create a durable pull consumer with server-side backoff and max deliveries
nats consumer add ORDERS us-billing \
  --filter="orders.us.*" \
  --pull --deliver=all --ack=explicit \
  --max-pending=1000 --max-deliver=5 --wait=30s \
  --backoff=linear --backoff-min=10s --backoff-max=2m --backoff-steps=4 --defaults

# Publish with deduplication and optimistic concurrency check
nats pub orders.us.created '{"order_id":"ord-42"}' \
  -H "Nats-Msg-Id:ord-42-v1" \
  -H "Nats-Expected-Last-Subject-Seq:0"

# Fetch and acknowledge the next message
nats consumer next ORDERS us-billing --ack
```

---

### 4. Built-In Data Primitives: Key-Value & Object Store

JetStream layers higher-level distributed storage abstractions directly on top of streams, eliminating the need for separate Redis/etcd clusters for many workloads.

- **Key-Value (KV) Store**:
  - Backed by a JetStream stream where each key maps to a subject (`$KV.<bucket>.<key>`) with `max_msgs_per_subject` retaining configurable revision history.
  - Supports `get`, `put`, `delete` (tombstone), `purge`, per-bucket TTL, **optimistic concurrency control** (`update` with expected revision), and real-time **`watch`** subscriptions (including wildcard key watches like `config.db.*`).
  - Ideal for dynamic configuration, feature flags, service metadata, and lightweight distributed state.
- **Object Store**:
  - Splits arbitrarily large files/blobs into chunks stored inside a JetStream stream (`$O.<bucket>.C.*`) with a SHA-256 digest and metadata entry (`$O.<bucket>.M.*`).
  - Supports streaming reads/writes and watching for object updates—useful for syncing ML models, binaries, or static configs to edge nodes.

```shell
# Create a replicated KV bucket keeping the last 5 revisions per key
nats kv add app-config --history=5 --replicas=3

# Write, read, and watch keys in real time
nats kv put app-config feature.checkout_v2 "enabled"
nats kv get app-config feature.checkout_v2
nats kv watch app-config "feature.*"
```

---

### 5. Topologies, Multi-Tenancy & Security

NATS scales from a single embedded binary to global multi-cloud and edge deployments while keeping routing, tenant isolation, and cryptographic authentication built into the server.

#### a. Network Topologies: Clusters, Superclusters & Leaf Nodes

| Topology              | Connectivity                     | Routing Model                                      | WAN Friendly | Primary Use Case                                       |
| :-------------------- | :------------------------------- | :------------------------------------------------- | :----------- | :----------------------------------------------------- |
| **Cluster**           | Full-mesh (`3` or `5` nodes)     | 1-hop interest-based gossip                        | No (LAN)     | Single-region HA, JetStream Raft quorum                |
| **Supercluster**      | Clusters linked via **Gateways** | 1-hop optimistic interest routing (`RS-` pruning)  | Yes          | Multi-region / multi-cloud global mesh                 |
| **Leaf Nodes**        | Hub-and-spoke outbound bridge    | Bridges local interest to hub account              | Yes          | Edge/IoT, retail stores, on-prem VPCs behind NAT       |

- **Cluster (Full-Mesh, 1-Hop)**:
  - Servers auto-discover peers via gossip `routes`; clients only need one seed URL to receive the full server list for failover.
  - Messages traverse **at most 1 hop** inside a cluster (preventing routing loops), and servers only forward traffic to peers with matching subscribers.
  - Keep clusters to `3` or `5` nodes; scale horizontally across regions by linking clusters into a supercluster rather than building huge single meshes.
- **Supercluster (Gateways & Geo-Aware Queue Groups)**:
  - **Optimistic Routing**: Instead of gossiping every subject globally across WANs, a gateway optimistically forwards to remote clusters and prunes routes via `RS-` (no-interest) signals when no remote subscriber matches.
  - **Geo-Aware Load Balancing**: Queue group requests automatically prefer responders in the **local cluster** (lowest RTT) and spill over to remote clusters only when local responders are unavailable.
- **Leaf Nodes (Edge Survivability & JetStream Domains)**:
  - Connects remote edge NATS servers to a central hub over a single outbound TCP/TLS connection (friendly to NATs and strict firewalls).
  - Local pub/sub and JetStream keep running when the WAN drops; configure a distinct **JetStream Domain** (`domain: edge-store-1`) so edge streams operate independently and sync asynchronously to the hub via Mirrors/Sources upon reconnect.

##### Interaction

```mermaid
flowchart LR
    Edge["Leaf Node<br>(Edge / Domain: store-1)"] <-->|"Single Outbound<br>WAN Bridge"| C1

    subgraph C1 ["Cluster A (US-East, 3 Nodes)"]
        A1["nats-1"] --- A2["nats-2"]
        A2 --- A3["nats-3"]
        A3 --- A1
    end

    subgraph C2 ["Cluster B (EU-West, 3 Nodes)"]
        B1["nats-4"] --- B2["nats-5"]
        B2 --- B3["nats-6"]
        B3 --- B1
    end

    C1 <-->|"Supercluster Gateway<br>(Optimistic Routing + Geo-Aware Queues)"| C2
```

#### b. Multi-Tenancy: Accounts, Exports/Imports & System Account

- **Accounts**: Hard logical isolation boundaries on a shared cluster. Each account owns a private subject namespace (two accounts can both publish to `orders.created` with zero collision), independent JetStream storage/memory/stream quotas, and connection/payload limits.
- **Cross-Account Sharing (Exports & Imports)**:
  - Accounts are completely isolated by default. To share data, an owning account defines an **Export**—either a **Stream** (pub/sub) or a **Service** (request-reply)—and a consuming account defines a matching **Import** (optionally remapping the subject prefix locally).
  - Exports can be **public** or **private** (requiring a signed **Activation Token** issued by the exporting account).
- **System Account (`$SYS`)**: A dedicated internal account used for cluster health telemetry, connection/JetStream advisories, and live distribution of account JWT updates across the cluster.

#### c. Decentralized Security: TLS, NKeys, JWTs & Auth Callout

- **Transport Security (TLS / mTLS)**: Encrypts client, cluster route, gateway, and leaf-node links; supports mutual TLS (`verify_and_map`) to bind client certificates directly to NATS users (see [tls.md](../auth/tls.md)).
- **Decentralized Auth (`Operator → Account → User`)**:
  - Built on **Ed25519** public-key cryptography (**NKeys**) and signed **JWTs** (see [jwt.md](../auth/jwt.md)). Private keys ("seeds") never leave the client or admin workstation—servers only store public keys and signed JWTs.
  - **Zero-Downtime Governance**: Updating an account's JWT (revoking a user, changing `pub`/`sub` allow/deny rules, adjusting JetStream quotas) is pushed live to the `$SYS` account resolver (`nsc push`) with no config edits or broker restarts.
- **Subject-Level Permissions**: Granular `pub.allow`, `pub.deny`, `sub.allow`, `sub.deny`, and `resp` (permission to reply to `_INBOX` subjects) enforced per user on every message.
- **Auth Callout**: Integrates with external identity providers (OIDC, OAuth2, LDAP; see [oidc.md](../auth/oidc.md)) by delegating client authentication to a NATS microservice (`$SYS.REQ.USER.AUTH`) that validates external tokens and dynamically returns scoped user permissions on connect.

##### Interaction

```mermaid
sequenceDiagram
    participant Client as NATS Client (User NKey Seed + JWT)
    participant Server as NATS Server (Operator Public Key)
    participant Resolver as $SYS Account Resolver

    Server-->>Client: INFO (random nonce)
    Client->>Client: Sign nonce with private User NKey seed
    Client->>Server: CONNECT (User JWT + signed nonce)
    Server->>Resolver: Fetch Account JWT (cached)
    Server->>Server: Verify Operator -> Account -> User JWT chain & nonce signature
    Server-->>Client: +OK (Session bound to Account & subject permissions)
```

```shell
# Bootstrap decentralized auth with nsc (Operator -> Account -> User)
nsc add operator --name acme --sys
nsc add account --name billing
nsc edit account --name billing --js-disk-storage 10G --js-mem-storage 1G
nsc add user --account billing --name worker-1 \
  --allow-pub "orders.>" --allow-sub "orders.us.*" --allow-sub "_INBOX.>"

# Push updated Account JWT live to a running cluster (no restart required)
nsc push -A -u nats://localhost:4222
```

---

### 6. NATS vs. Apache Kafka: Choosing the Right Tool

Both systems excel at event-driven architectures, but they optimize for different primary workloads (see [kafka.md](./kafka.md)).

| Dimension              | NATS.io (Core + JetStream)                                          | Apache Kafka                                                      |
| :--------------------- | :------------------------------------------------------------------ | :---------------------------------------------------------------- |
| **Core Model**         | Subject-based messaging + optional JetStream Raft streams           | Partitioned, append-only distributed commit log                   |
| **Routing & Filtering**| Native hierarchical wildcards (`*`, `>`) & server-side subject filter | Static topics; consumers filter client-side or split into topics  |
| **Scaling Unit**       | Queue groups / Pull consumers (no partition count ceiling)          | Partitions (max active consumers per group = partition count)     |
| **Ordering Guarantee** | Strict order within a stream (or per-subject / consumer sequence)   | Strict FIFO order per partition                                   |
| **Request-Reply / RPC**| Built-in first-class primitive (`_INBOX` reply subjects)            | Not native (requires manual correlation IDs + reply topics)       |
| **Delivery Semantics** | Core: At-most-once; JetStream: At-least-once & windowed EOS         | At-most-once, at-least-once, and transactional Kafka-to-Kafka EOS |
| **Extra Primitives**   | Built-in Key-Value store, Object Store, Leaf Nodes                  | Ecosystem components (Kafka Connect, Kafka Streams, Schema Reg.)  |
| **Ops Footprint**      | Single ~20 MB Go binary; tiny RAM/CPU footprint                     | JVM-based; heavier memory/disk tuning; built for massive TB logs  |
| **Best Fit**           | Microservice RPC, edge/IoT, fan-out, work queues, lightweight streams | Petabyte-scale event streaming, CDC pipelines, heavy analytics    |

---

### 7. Operational Guardrails & Slow Consumers

- **Slow Consumer Protection (Core NATS)**: To protect the server from OOM crashes, Core NATS disconnects any subscriber whose pending outbound buffer exceeds `max_pending` (default `64` MB / `65536` messages) and logs a `Slow Consumer` error. Use JetStream pull consumers for workloads that cannot drop messages (see [backpressure.md](./backpressure.md)).
- **Extend `AckWait` for Long Jobs**: If a JetStream consumer takes longer than `AckWait` (default `30` s) to process a message, call `msg.InProgress()` periodically to reset the timer instead of triggering premature redeliveries.
- **Raft Quorum Sizing**: Always use an odd replica count (`3` or `5`) for JetStream streams and the JetStream meta-group. Never run a 2-node JetStream cluster (losing 1 node breaks Raft quorum).
- **Avoid Stream Sprawl**: Prefer fewer streams with broad subject filters (e.g., `orders.>`) and filtered consumers rather than thousands of tiny streams—each replicated stream maintains its own Raft group and heartbeat overhead.
- **Bound Subject Cardinality**: Avoid putting unbounded unique IDs (like random UUIDs) into subjects when using `max_msgs_per_subject` or KV buckets without TTLs, as per-subject tracking consumes server memory.

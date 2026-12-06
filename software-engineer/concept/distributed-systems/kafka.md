# Apache Kafka: Core Architecture & Engineering Guide

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Dec 4, 2026                |
| Last Updated  | Dec 4, 2026                |

## References

- [Apache Kafka Documentation](https://kafka.apache.org/documentation/): Official architecture, configuration, operations, and client API reference
- [Apache Kafka Protocol Guide](https://kafka.apache.org/protocol.html): Binary wire protocol, request/response framing, and API versioning
- [KIP-500: Replace ZooKeeper with a Self-Managed Metadata Quorum (KRaft)](https://cwiki.apache.org/confluence/display/KAFKA/KIP-500%3A+Replace+ZooKeeper+with+a+Self-Managed+Metadata+Quorum): Raft-based controller quorum replacing ZooKeeper
- [KIP-848: The Next Generation of the Consumer Rebalance Protocol](https://cwiki.apache.org/confluence/display/KAFKA/KIP-848%3A+The+Next+Generation+of+the+Consumer+Rebalance+Protocol): Server-driven, incremental consumer group rebalancing without stop-the-world pauses
- [nats.md](./nats.md): Companion guide to NATS.io and JetStream with a side-by-side comparison against Kafka
- [outbox.md](./outbox.md): Transactional Outbox pattern for atomic database writes and Kafka event publishing
- [dlq.md](./dlq.md): Dead Letter Queue pattern for isolating poison-pill records without stalling partitions
- [backpressure.md](./backpressure.md): Managing producer and consumer flow rates under load
- [logical_replication.md](../data/postgres/logical_replication.md): Streaming PostgreSQL WAL changes into Kafka via Change Data Capture (CDC)

## Description

**Apache Kafka** is a distributed, append-only **event streaming platform** that decouples producers from consumers through durable, partitioned, and replicated commit logs. Unlike traditional message queues that delete messages once delivered, Kafka retains ordered event streams on disk for a configurable window—supporting high-throughput pub/sub, independent replay, event sourcing, and real-time stream processing.

## Concepts

### 1. Commit Log, Topics, Partitions & Offsets

Kafka models every stream as an **immutable, append-only commit log** split into shards called partitions, achieving disk-backed durability at near-memory speeds.

- **Record & Batch Anatomy**:
  - Each record contains a `key` (optional bytes), `value` (bytes), `timestamp`, `headers` (optional key-value metadata), and a broker-assigned `offset`.
  - Records are transmitted and persisted as **Record Batches** carrying a base offset, **CRC checksum** (end-to-end corruption detection), compression codec, and attributes—allowing one sequential disk write per batch.
  - **Opaque Bytes & Schema Evolution**: Brokers never deserialize payloads; use a **Schema Registry** (Avro/Protobuf) to enforce forward/backward compatibility across producers and consumers.
- **Topics & Partitions**:
  - A **topic** is a logical event stream (e.g., `orders.created`) divided into one or more **partitions** (`0, 1, ..., N-1`) distributed across brokers.
  - **Ordering Guarantee**: Strict FIFO order is guaranteed **only within a single partition**, never across partitions of a topic.
  - **Parallelism Unit**: Partitions are the unit of both storage distribution and consumer parallelism.
- **Offsets**: A monotonically increasing 64-bit integer (`0, 1, 2, ...`) uniquely identifying each record within its partition. Consumers track their own offsets, so multiple consumers can read the same stream at different speeds or replay historical data.
- **On-Disk Segments & Speed (WAL)**:
  - Each partition is a Write-Ahead Log (WAL) split into rolling segment files: `.log` (raw record batches), `.index` (offset → byte position), and `.timeindex` (timestamp → offset).
  - Only the newest **active segment** accepts appends; once it hits `segment.bytes` (default `1` GB) or `segment.ms`, it closes into an **inactive (read-only) segment** eligible for deletion or compaction.
  - High throughput comes from **sequential disk I/O** (fast even on spinning HDDs), heavy reliance on the **OS page cache** (avoiding JVM heap bloat), and **zero-copy (`sendfile`)** transfers directly from page cache to the network socket.

#### Interaction

```mermaid
flowchart LR
    P["Producer"] -->|"key hash or sticky"| P0["Topic: orders<br>Partition 0: [0][1][2][3]"]
    P -->|"key hash or sticky"| P1["Topic: orders<br>Partition 1: [0][1][2]"]
    P -->|"key hash or sticky"| P2["Topic: orders<br>Partition 2: [0][1][2][3][4]"]

    P0 -->|"offset 3"| G1["Consumer Group A<br>(Billing Service)"]
    P1 -->|"offset 2"| G1
    P2 -->|"offset 4"| G1

    P0 -->|"offset 1 (replaying)"| G2["Consumer Group B<br>(Analytics Pipeline)"]
    P1 -->|"offset 0 (replaying)"| G2
    P2 -->|"offset 2 (replaying)"| G2
```

```shell
# Create a topic with 6 partitions and replication factor 3
kafka-topics.sh --bootstrap-server localhost:9092 \
  --create --topic orders.created \
  --partitions 6 --replication-factor 3

# Inspect partition leaders, replicas, and In-Sync Replicas (ISR)
kafka-topics.sh --bootstrap-server localhost:9092 \
  --describe --topic orders.created
```

---

### 2. Cluster Architecture: Brokers, Replication & KRaft

A Kafka cluster consists of **brokers** that store and serve partition data and a **KRaft controller quorum** that manages cluster metadata.

- **Metadata vs. State Storage Separation**:
  - **Metadata storage** (topics, partition counts, replica distribution plans, ISR, ACLs) lives in the Raft-replicated `__cluster_metadata` log managed by KRaft controllers.
  - **State storage** (consumer group membership, partition assignments, committed offsets) lives in the internal `__consumer_offsets` topic managed by broker-side Group Coordinators.
- **Brokers, Replicas & Distribution Plans**:
  - The controller computes a **replica distribution plan** spreading `replication.factor` copies across distinct brokers and failure domains (`broker.rack`) while balancing leaders evenly across the cluster.
  - **Leader**: One replica per partition handles all client produce requests and (by default) fetch requests.
  - **Followers**: Passively pull record batches from the leader to stay synchronized.
- **In-Sync Replicas (ISR) & Availability vs. Durability**:
  - The ISR is the set of replicas caught up with the leader within `replica.lag.time.max.ms` (default `30000` ms).
  - With `replication.factor=3`, `min.insync.replicas=2`, and `acks=all`, the partition tolerates **1 broker failure** with zero data loss; if **2 brokers fail**, writes fail fast (`NotEnoughReplicasException`)—trading write availability for durability (CP).
  - Keep `unclean.leader.election.enable=false` (default) to prevent promoting an out-of-sync replica and silently losing committed data.
- **High Watermark (HW) & Leader Epoch Truncation**:
  - The HW is the highest offset replicated across **all** members of the ISR; consumers can only fetch up to the HW.
  - On leader failover, followers query the new leader's **Leader Epoch** offset and truncate any uncommitted tail records above it so logs never diverge.
- **KRaft (Kafka Raft Metadata Mode)**:
  - Replaced Apache ZooKeeper as Kafka's metadata layer (ZooKeeper support was completely removed in **Apache Kafka 4.0**).
  - A dedicated quorum of `3` or `5` **controller** nodes replicates `__cluster_metadata` via Raft, enabling faster controller failovers and scaling to millions of partitions.

#### Interaction

```mermaid
sequenceDiagram
    participant Producer
    participant Leader as Broker 1 (Leader)
    participant F1 as Broker 2 (Follower / ISR)
    participant F2 as Broker 3 (Follower / ISR)
    participant Consumer

    Producer->>Leader: Produce batch (offsets 10..12, acks=all)
    Leader->>Leader: Append batch to local log
    par Followers pull from Leader
        F1->>Leader: Fetch from offset 10
        Leader-->>F1: Batch (10..12)
        F1->>F1: Append to local log
    and
        F2->>Leader: Fetch from offset 10
        Leader-->>F2: Batch (10..12)
        F2->>F2: Append to local log
    end
    F1->>Leader: Next Fetch (signals offset 12 replicated)
    F2->>Leader: Next Fetch (signals offset 12 replicated)
    Leader->>Leader: Advance High Watermark to 12
    Leader-->>Producer: Ack (success)
    Consumer->>Leader: Fetch up to High Watermark (12)
    Leader-->>Consumer: Return committed batch (10..12)
```

---

### 3. Producers: Partitioning, Batching & Durability (`acks`)

Producers control how records are routed to partitions, grouped into network batches, and acknowledged for durability.

- **Partitioning**:
  - **With Key**: Default partitioner hashes the key (`murmur2(key) % num_partitions`), guaranteeing all events for the same entity (e.g., `order_id`) land in the same partition in order.
  - **Without Key**: Uses the **Sticky Partitioner**, sending records to one partition until a batch fills (`batch.size` or `linger.ms`) before switching—improving compression and reducing request overhead over round-robin.
  - **Gotcha**: Increasing a topic's partition count changes `hash % N` and breaks key-to-partition affinity for new records relative to historical records.
- **Batching & Compression**:
  - `linger.ms` (e.g., `5`–`20` ms) waits briefly to accumulate more records into a batch up to `batch.size` (default `16384` bytes; often tuned to `65536`–`131072`).
  - `compression.type` (`lz4` or `zstd` recommended) compresses entire batches end-to-end (producer → broker disk → consumer), cutting network bandwidth and disk footprint.
- **Idempotent Producer (`enable.idempotence=true`)**:
  - Enabled by default since Kafka 3.0. The broker assigns a **Producer ID (`PID`)** and tracks per-partition sequence numbers, deduplicating retried batches without duplicates or reordering (safe with `max.in.flight.requests.per.connection <= 5`).

| `acks` Setting | When Broker Replies                        | Durability Guarantee                                       | Latency |
| :------------- | :----------------------------------------- | :--------------------------------------------------------- | :------ |
| `acks=0`       | Immediately (producer does not wait)       | None; silent data loss on network/broker failure           | Lowest  |
| `acks=1`       | After leader writes to its local log       | Lost if leader crashes before followers replicate          | Medium  |
| `acks=all`     | After all current ISR members append batch | Zero data loss when paired with `min.insync.replicas >= 2` | Highest |

> [!IMPORTANT]
> `acks=all` alone does **not** prevent data loss if the ISR shrinks to `1` (only the leader). Always pair `acks=all` with `replication.factor=3` and topic/broker `min.insync.replicas=2` so writes fail fast (`NotEnoughReplicasException`) rather than acknowledging an unreplicated write.

```properties
# Production-grade durable, high-throughput producer config
acks=all
enable.idempotence=true
retries=2147483647
delivery.timeout.ms=120000
linger.ms=10
batch.size=65536
compression.type=lz4
```

---

### 4. Consumers, Consumer Groups & Rebalancing

Consumers use a **pull model** (`poll()`), fetching batches at their own pace so slow downstream dependencies cannot overwhelm them (see [backpressure.md](./backpressure.md)).

- **Consumer Group Semantics**:
  - **Within a group**: Each partition is owned by **at most one** consumer instance at a time (competing-consumers / work-queue scaling).
  - **Across groups**: Every distinct `group.id` independently receives all records in the topic (publish-subscribe fan-out).
  - **Scaling Ceiling**: Adding more consumers to a group than the topic has partitions leaves extra consumers idle.
- **Offset Commits**:
  - Committed offsets are persisted in the internal compacted topic `__consumer_offsets`.
  - **Auto-commit (`enable.auto.commit=true`)**: Commits polled offsets periodically (`auto.commit.interval.ms`, default `5000` ms); risks message loss if a crash occurs after commit but before processing finishes.
  - **Manual commit (`enable.auto.commit=false`)**: Call `commitSync()` / `commitAsync()` **after** processing completes for at-least-once delivery.
- **Rebalance Protocols**:
  - Rebalancing redistributes partitions whenever a consumer joins, leaves, crashes, or topic partitions change.
  - **Eager (legacy)**: Stop-the-world pause—every consumer revokes all partitions before reassignment.
  - **Cooperative Sticky**: Incremental—only partitions that need to move are revoked; other partitions keep processing.
  - **KIP-848 (Next-Gen Protocol, GA in Kafka 4.0)**: Moves assignment logic to the broker-side Group Coordinator (`group.protocol=consumer`), eliminating global synchronization barriers and cutting rebalance latency to milliseconds.
- **Liveness vs. Processing Timeouts**:
  - `session.timeout.ms` / `heartbeat.interval.ms`: Background heartbeat thread detects dead consumer processes.
  - `max.poll.interval.ms` (default `300000` ms / 5 min) & `max.poll.records` (default `500`): If processing a batch takes longer than `max.poll.interval.ms`, the broker assumes the consumer is stuck, evicts it from the group, and triggers a rebalance.

#### Interaction

```mermaid
flowchart LR
    subgraph Topic ["Topic: orders (4 Partitions)"]
        P0["Partition 0"]
        P1["Partition 1"]
        P2["Partition 2"]
        P3["Partition 3"]
    end

    subgraph GroupA ["Consumer Group A (2 Instances)"]
        C1["Consumer A1"]
        C2["Consumer A2"]
    end

    subgraph GroupB ["Consumer Group B (1 Instance)"]
        C3["Consumer B1"]
    end

    P0 --> C1
    P1 --> C1
    P2 --> C2
    P3 --> C2

    P0 --> C3
    P1 --> C3
    P2 --> C3
    P3 --> C3
```

#### a. Push vs. Pull Model & Long Polling

Kafka deliberately uses a **pull** model rather than broker-pushed delivery so consumers stay in control of throughput and batching.

| Dimension        | Push Model (e.g., RabbitMQ)                      | Pull Model (Kafka)                                                                                                              |
| :--------------- | :----------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------ |
| **Backpressure** | Broker can overwhelm slow consumers              | Consumers `poll()` at their own pace (natural backpressure)                                                                     |
| **Batching**     | Hard to accumulate optimal batches on the broker | Consumers pull large batches efficiently (`fetch.min.bytes`, `max.poll.records`)                                                |
| **Broker State** | Must track per-consumer delivery & rate state    | Stateless fetch path; scales cleanly to thousands of consumers                                                                  |
| **Idle Latency** | Near-instant push when a record arrives          | Mitigated via **long polling**: broker blocks up to `fetch.max.wait.ms` (default `500` ms) until `fetch.min.bytes` is available |

#### b. Group Coordinator & Rebalance Flow

Every consumer group is coordinated by a single broker called the **Group Coordinator**, chosen deterministically by hashing `group.id` (`abs(hash(group.id)) % num_consumer_offsets_partitions` → leader of that `__consumer_offsets` partition).

- **Classic Protocol (`JoinGroup` / `SyncGroup`)**:
  1. Consumers discover their Group Coordinator (`FindCoordinator`) and send `JoinGroup`.
  2. The Coordinator elects the first member as the **Group Leader** and sends it the full member list.
  3. The Group Leader runs the configured **Partition Assignor** (`Range`, `RoundRobin`, `Sticky`, or `CooperativeSticky`) and sends the plan back via `SyncGroup`.
  4. The Coordinator broadcasts each member's assigned partitions and tracks liveness via periodic heartbeats.
- **Next-Gen Protocol (KIP-848)**: Eliminates the client-side Group Leader election and global `JoinGroup`/`SyncGroup` barriers—the broker-side Group Coordinator computes and pushes incremental assignments directly on each heartbeat.

##### Interaction

```mermaid
sequenceDiagram
    participant C1 as Consumer 1 (Group Leader)
    participant C2 as Consumer 2
    participant GC as Group Coordinator Broker

    C1->>GC: FindCoordinator + JoinGroup (group.id)
    C2->>GC: FindCoordinator + JoinGroup (group.id)
    GC-->>C1: JoinGroup Response (elected Leader + member list)
    GC-->>C2: JoinGroup Response (member)
    C1->>C1: Run Partition Assignor (e.g., CooperativeSticky)
    C1->>GC: SyncGroup (partition assignment plan)
    C2->>GC: SyncGroup (empty)
    GC-->>C1: Assigned [P0, P1]
    GC-->>C2: Assigned [P2, P3]
    loop Steady State
        C1->>GC: Heartbeat
        C2->>GC: Heartbeat
    end
```

---

### 5. Delivery Semantics & Transactions

Kafka supports all three distributed delivery guarantees depending on producer settings, commit ordering, and transaction usage.

| Semantic          | How to Configure                                                                    | Failure Behavior                                         | Typical Use Case                                 |
| :---------------- | :---------------------------------------------------------------------------------- | :------------------------------------------------------- | :----------------------------------------------- |
| **At-Most-Once**  | Commit offset **before** processing (or `acks=0` / no retries)                      | Records may be lost on crash; never duplicated           | High-volume metrics, clickstream                 |
| **At-Least-Once** | `acks=all`, `enable.idempotence=true`, manual commit **after** processing           | Zero loss; duplicates possible on consumer crash/restart | Most backend services (with idempotent handlers) |
| **Exactly-Once**  | Kafka Transactions (`transactional.id`) + consumer `isolation.level=read_committed` | Atomic read-process-write across Kafka topics            | Stream processing (Kafka Streams, Flink)         |

- **How Kafka Exactly-Once Semantics (EOS) Works**:
  - Combines the **Idempotent Producer** with a broker-side **Transaction Coordinator** backed by the internal `__transaction_state` topic.
  - A consume-transform-produce app opens a transaction, writes output records to destination topics, and includes the input consumer offsets in the same transaction (`sendOffsetsToTransaction`).
  - On commit, the coordinator writes a commit marker to all participating partitions; downstream consumers configured with `isolation.level=read_committed` only read records from committed transactions (ignoring aborted or in-flight ones).

#### Interaction

```mermaid
sequenceDiagram
    participant App as Stream App (Producer + Consumer)
    participant TC as Transaction Coordinator
    participant Out as Output Topic Partition
    participant Offsets as __consumer_offsets

    App->>TC: Init / BeginTransaction (transactional.id)
    App->>Out: Produce transformed records
    App->>TC: AddOffsetsToTxn + sendOffsetsToTransaction
    TC->>Offsets: Write consumer offsets (uncommitted)
    App->>TC: CommitTransaction
    TC->>TC: Log PREPARE_COMMIT to __transaction_state
    par Write Commit Markers
        TC->>Out: Write COMMIT marker
    and
        TC->>Offsets: Write COMMIT marker
    end
    TC->>TC: Log COMPLETE_COMMIT
    TC-->>App: Transaction committed
```

> [!WARNING]
> Kafka's built-in EOS only guarantees atomicity **within Kafka** (Kafka → Kafka). When a service updates an external database and publishes to Kafka, use the **Transactional Outbox** pattern ([outbox.md](./outbox.md)) or CDC ([logical_replication.md](../data/postgres/logical_replication.md)) and make downstream consumers idempotent.

---

### 6. Retention, Log Compaction & Tiered Storage

Kafka decouples data retention from consumer acknowledgments, letting you retain logs by time, size, or latest key state.

| Policy (`cleanup.policy`) | Mechanism                                                                              | Primary Use Case                                   |
| :------------------------ | :------------------------------------------------------------------------------------- | :------------------------------------------------- |
| `delete` (default)        | Drops closed segments older than `retention.ms` (default 7d) or over `retention.bytes` | Event streams, audit logs, telemetry               |
| `compact`                 | Background cleaner keeps at least the **latest value per key** indefinitely            | Entity state changelogs, `__consumer_offsets`, CDC |
| `compact,delete`          | Compacts keys while still expiring records past `retention.ms`                         | Bounded state tables with TTL                      |

- **Tombstones in Compacted Topics**: Publishing a record with a non-null `key` and a `null` `value` marks that key for deletion. Consumers see the tombstone to delete local state, and the log cleaner removes the tombstone after `delete.retention.ms` (default `24` hours).
- **Active Segment Rule**: Neither deletion nor compaction touches the currently active (open) segment; a segment must roll first (`segment.bytes` or `segment.ms`).
- **Tiered Storage (KIP-405)**: Automatically offloads closed log segments from local broker disks to remote object storage (e.g., S3, GCS). Local brokers keep only recent hot segments, enabling months or years of replayable history without bloating broker disk size or slowing partition reassignments.

---

### 7. Advanced Patterns: Message Filtering & Delayed Messages

Because Kafka brokers treat records as opaque, append-only byte sequences, features like content-based filtering and delayed delivery require explicit architectural patterns.

#### a. Message Filtering

Brokers intentionally do **not** deserialize message payloads to filter records—doing so would break zero-copy (`sendfile`), burn broker CPU, and tightly couple brokers to application schemas.

| Approach                 | How It Works                                                               | Trade-Offs                                                             |
| :----------------------- | :------------------------------------------------------------------------- | :--------------------------------------------------------------------- |
| **Separate Topics**      | Route distinct event subtypes into dedicated topics (e.g., `orders.paid`)  | Zero wasted consumer bandwidth; increases topic/partition count        |
| **Record Headers**       | Attach lightweight tags (e.g., `region=ap-southeast`, `event_type=refund`) | Consumers skip unwanted records without deserializing the main payload |
| **Consumer-Side Filter** | Consumer deserializes every record and discards non-matching ones          | Simplest producer side; wastes network bandwidth and consumer CPU      |

#### b. Delayed & Scheduled Messages

Append-only logs order records strictly by arrival time, so Kafka has no native per-message delay queue (unlike RabbitMQ delayed exchanges or SQS `DelaySeconds`).

- **Fixed-Tier Delay Topics + Timing Service**:
  - Producers publish delayed events to bucketed delay topics (e.g., `delay.1m`, `delay.5m`, `delay.30m`) with a `deliver_at` header/timestamp.
  - Because every record in a single delay topic shares the same delay duration, the topic stays naturally sorted by delivery time.
  - A **Timing Service** consumes each delay topic, pauses/sleeps until `now >= deliver_at`, and republishes the record to the real target topic (`orders.retry`, `notifications.send`).
- **Arbitrary Delays**: For non-fixed schedules (e.g., "remind user at 09:00 next Tuesday"), persist scheduled jobs in a database or hierarchical timing wheel and publish to Kafka only when due.

##### Interaction

```mermaid
flowchart LR
    P["Producer"] -->|"deliver_at = T + 5m"| DT["Delay Topic<br>(delay.5m)"]
    DT -->|"Poll & wait until T + 5m"| TS["Timing Service<br>(Delay Relay)"]
    TS -->|"Republish when due"| TT["Target Topic<br>(orders.retry)"]
    TT --> C["Consumer Group"]
```

---

### 8. Common Operational Pitfalls & CLI Reference

Most production Kafka incidents stem from partition skew, slow consumer batches, or poison-pill records rather than broker bugs.

| Pitfall                         | Symptom                                                     | Root Cause & Fix                                                                                    |
| :------------------------------ | :---------------------------------------------------------- | :-------------------------------------------------------------------------------------------------- |
| **Hot Partition**               | One broker/consumer hits 100% CPU while peers are idle      | Skewed message keys (e.g., `tenant_id` of a whale customer). Salt keys or isolate heavy tenants.    |
| **Rebalance Storm**             | Repeated `CommitFailedException`, rising consumer lag       | Batch processing exceeds `max.poll.interval.ms`. Lower `max.poll.records` or offload slow I/O.      |
| **Poison Pill / HoL Blocking**  | Single partition stalls indefinitely on the same offset     | Unparseable or permanently failing record retried forever. Route to a DLQ ([dlq.md](./dlq.md)).     |
| **Over-Partitioning**           | High broker memory, slow restarts, elevated produce latency | Too many tiny partitions per broker. Size partitions from target throughput, not arbitrary guesses. |
| **Under-Replicated Partitions** | `UnderReplicatedPartitions > 0`, `NotEnoughReplicas` errors | Broker down, disk saturation, or network bottleneck. Monitor ISR shrink rate and disk I/O closely.  |

```shell
# Produce key:value test messages from stdin
kafka-console-producer.sh --bootstrap-server localhost:9092 \
  --topic orders.created \
  --property parse.key=true --property key.separator=:

# Consume from the beginning while printing keys, offsets, and partitions
kafka-console-consumer.sh --bootstrap-server localhost:9092 \
  --topic orders.created --from-beginning \
  --property print.key=true --property print.offset=true --property print.partition=true

# Check consumer group lag per partition
kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --describe --group billing-service
```

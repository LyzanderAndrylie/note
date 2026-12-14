# Transactional Outbox Pattern in Distributed Systems

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Sep 24, 2026               |
| Last Updated  | Dec 14, 2026               |

## References

- [Microservices.io: Transactional Outbox Pattern](https://microservices.io/patterns/data/transactional-outbox.html): Canonical pattern definition, Polling Publisher, and Transaction Log Tailing
- [Debezium Documentation: Outbox Event Router SMT](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html): Transforming WAL-decoded outbox inserts directly into routed Kafka events
- [PostgreSQL Official Documentation: `SELECT` Locking Clause (`SKIP LOCKED`)](https://www.postgresql.org/docs/current/sql-select.html#SQL-FOR-UPDATE-SHARE): Non-blocking concurrent batch claiming for polling workers
- [logical_replication.md](../data/postgres/logical_replication.md): PostgreSQL publications, logical replication slots, and `pgoutput` WAL decoding for CDC
- [lock.md](../data/postgres/lock.md): PostgreSQL row-level locking and `FOR UPDATE SKIP LOCKED` mechanics
- [connection_pool.md](../data/postgres/connection_pool.md): Connection pool sizing and avoiding polling-induced pool exhaustion
- [dlq.md](./dlq.md): Quarantining poison outbox events after bounded publish retries
- [backpressure.md](./backpressure.md): Applying bounded queues and flow control to outbox event publishers
- [kafka.md](./kafka.md): Per-aggregate partition ordering using `aggregate_id` as the message key
- [nats.md](./nats.md): Reliable event streaming and deduplication with NATS JetStream
- [lock.md](../data/redis/lock.md): Coordinating external side effects across stateless replicas

## Description

The **Transactional Outbox Pattern** allows microservices to **update local database state and publish domain events atomically** without using fragile, high-latency distributed transactions (Two-Phase Commit / XA). Instead of performing an unsafe dual write across a database and message broker, the service persists the event into an **outbox table** inside the same local ACID transaction and relays it asynchronously.

> [!IMPORTANT]
> **Guiding Principle**: _"Never attempt a dual write across two independent distributed systems. Commit the event locally within the database transaction, then publish asynchronously."_

## Concepts

### 1. The Dual-Write Problem vs. Transactional Outbox

When a service sequentially updates a database and emits a broker message (**Dual Write**), networks, brokers, and processes can fail independently—producing irreversible state drift:

- **Scenario A — Publish Fails After DB Commit**: The database commits, then the network drops or the broker is down. Downstream services never receive the event (inventory is never reserved, confirmation emails are lost, billing never triggers).
- **Scenario B — DB Rollback After Publish**: The event is published before commit (or publish-first), then the database transaction aborts. Consumers execute a **phantom event** (charging a credit card or decrementing stock for an order that was never saved).
- **Why Not Two-Phase Commit (2PC / XA)?**: Requires every participant (database, broker, coordinator) to support XA, introduces heavy lock contention, high latency, and a coordinator single point of failure—and modern brokers like Kafka and AWS SQS do not support XA.

![outbox_dual_write_vs_transactional.svg](./attachments/outbox_dual_write_vs_transactional.svg)

| Outbox Advantage      | Technical Rationale                                                                                                               |
| :-------------------- | :-------------------------------------------------------------------------------------------------------------------------------- |
| **Strict Atomicity**  | Business mutations and outbox rows commit or roll back together in one local ACID transaction—no partial failure is possible      |
| **Zero Message Loss** | If the network drops or the broker is temporarily unreachable, events persist safely in the outbox table awaiting retry           |
| **Decoupled Latency** | User-facing HTTP requests return immediately after local commit without blocking on broker roundtrips or partition elections      |
| **No 2PC Overhead**   | Uses native single-database ACID guarantees with zero distributed lock coordination; proven across banking, e-commerce, and audit |

---

### 2. End-to-End Transactional Outbox Lifecycle

Every state mutation flows through five decoupled stages:

1. **Write Data & Event**: Application inserts or updates the business table (`orders`) and inserts the corresponding event row into `outbox_events` within one local transaction.
2. **Atomic Commit**: PostgreSQL commits both writes atomically; the service immediately returns `HTTP 201 Created` to the caller.
3. **Poll or Tail Log**: An asynchronous **Outbox Publisher / Relay** reads pending rows (polling or WAL CDC).
4. **Publish to Broker**: The relay publishes the event to Kafka, RabbitMQ, or SQS using `aggregate_id` as the message/partition key.
5. **Ack & Cleanup**: The relay marks the row `PUBLISHED` (or deletes/archives it), while downstream consumers deduplicate by event UUID.

#### Interaction

```mermaid
sequenceDiagram
    autonumber
    actor Client as User / API Client
    participant App as Order Service
    participant DB as PostgreSQL Database
    participant Relay as Outbox Publisher
    participant Broker as Kafka / RabbitMQ
    participant Consumer as Payment Service

    Client->>App: POST /orders (Create Order)
    activate App

    Note over App,DB: Phase 1 - Single Local ACID Transaction
    App->>DB: BEGIN TRANSACTION
    activate DB
    App->>DB: INSERT INTO orders (ord_101, u_42, 250, PENDING)
    App->>DB: INSERT INTO outbox_events (evt_901, Order, ord_101, OrderCreated, PENDING)
    App->>DB: COMMIT
    deactivate DB

    App-->>Client: HTTP 201 Created (Order ord_101)
    deactivate App

    Note over DB,Relay: Phase 2 - Asynchronous Outbox Relay
    Relay->>DB: SELECT ... FROM outbox_events WHERE status = PENDING FOR UPDATE SKIP LOCKED LIMIT 50
    DB-->>Relay: Batch of pending events (evt_901)

    Relay->>Broker: Publish (Topic: order-events, Key: ord_101, Payload)
    Broker-->>Relay: ACK (Partition Offset 40812)

    Note over Relay,DB: Phase 3 - Mark Published / Cleanup
    Relay->>DB: UPDATE outbox_events SET status = PUBLISHED, published_at = NOW() WHERE id = evt_901

    Note over Broker,Consumer: Phase 4 - Idempotent Downstream Ingestion
    Broker->>Consumer: Deliver OrderCreated (evt_901)
    Consumer->>Consumer: Deduplicate by evt_901 and Process Payment
```

---

### 3. Outbox Schema Design (PostgreSQL)

Keep the outbox in a **dedicated, generic table** separate from business entity tables, capturing routing, tracing, ordering, and retry metadata:

```sql
CREATE TABLE outbox_events (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    aggregate_type VARCHAR(100) NOT NULL,          -- e.g., 'Order', 'User', 'Payment'
    aggregate_id VARCHAR(100) NOT NULL,            -- e.g., 'ord_101928' (Kafka partition key)
    event_type VARCHAR(100) NOT NULL,              -- e.g., 'OrderCreated', 'OrderCancelled'
    payload JSONB NOT NULL,                        -- Domain event payload in JSON
    headers JSONB DEFAULT '{}'::jsonb,             -- Tracing context (traceparent, correlation_id)
    status VARCHAR(20) NOT NULL DEFAULT 'PENDING', -- 'PENDING', 'PROCESSING', 'PUBLISHED', 'FAILED'
    retry_count INT NOT NULL DEFAULT 0,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    published_at TIMESTAMPTZ,
    last_error TEXT
);

-- Partial index keeps pending-event polling fast even as published history grows
CREATE INDEX idx_outbox_pending_events
ON outbox_events (created_at ASC)
WHERE status = 'PENDING';

-- Aggregate lookup index for debugging and auditing
CREATE INDEX idx_outbox_aggregate
ON outbox_events (aggregate_type, aggregate_id);
```

- **`aggregate_id`**: Used as the Kafka message/partition key so all events for the same aggregate land in the same partition, guaranteeing **strict per-aggregate ordering** (see [kafka.md](./kafka.md)).
- **`headers`**: Carries distributed tracing metadata (`traceparent`, OpenTelemetry spans, `correlation_id`) across asynchronous broker boundaries.
- **Partial Index (`WHERE status = 'PENDING'`)**: Keeps the polling index compact and avoids sequential scans as published rows accumulate.

---

### 4. Relay Implementation Strategies: Polling Publisher vs. CDC

Two architectures relay committed outbox rows to the message broker: **Polling Publisher** and **Change Data Capture (CDC) / Transaction Log Tailing**.

![outbox_polling_vs_cdc.svg](./attachments/outbox_polling_vs_cdc.svg)

| Dimension               | Polling Publisher (`SKIP LOCKED`)                      | CDC / Transaction Log Tailing (Debezium)                           |
| :---------------------- | :----------------------------------------------------- | :----------------------------------------------------------------- |
| **Delivery Latency**    | Bounded by poll interval (~500 ms–2 s)                 | Sub-millisecond real-time upon WAL flush                           |
| **DB Read / Pool Load** | Repeated `SELECT` queries & connection pool usage      | Zero `SELECT` heap queries; streams sequentially from WAL / binlog |
| **Write / Bloat Cost**  | `UPDATE status = 'PUBLISHED'` creates MVCC dead tuples | Append-only `INSERT`; archive or drop partitions in bulk           |
| **Infrastructure**      | None—runs inside existing app workers on any RDBMS     | Requires Kafka Connect, Debezium, and replication slot monitoring  |
| **Best Fit**            | Modest throughput, simple stacks without Kafka Connect | High-throughput, mission-critical, sub-second event streaming      |

#### a. Polling Publisher (`FOR UPDATE SKIP LOCKED`)

Scheduled background workers query pending rows in batches (e.g., **50–500 rows**), publish to the broker, and mark them published. Use `FOR UPDATE SKIP LOCKED` so concurrent poller instances claim disjoint batches without blocking or duplicating work (see [lock.md](../data/postgres/lock.md)):

```sql
BEGIN;

SELECT id, aggregate_type, aggregate_id, event_type, payload
FROM outbox_events
WHERE status = 'PENDING'
ORDER BY created_at ASC
LIMIT 100
FOR UPDATE SKIP LOCKED;

-- Publish the claimed batch to the message broker here

UPDATE outbox_events
SET status = 'PUBLISHED',
    published_at = NOW()
WHERE id IN ('evt_1', 'evt_2');

COMMIT;
```

> [!TIP]
> Because holding a database transaction open across external broker network I/O holds row locks and a pool connection (see [connection_pool.md](../data/postgres/connection_pool.md)), keep poll batches bounded with strict broker publish timeouts—or transition rows to `status = 'PROCESSING'` with a lease reaper before publishing outside the transaction.

#### b. Change Data Capture (CDC) & Transaction Log Tailing

An external CDC agent (**Debezium**, **AWS DMS**, or Kafka Connect) tails the database transaction log (**WAL** in PostgreSQL, **binlog** in MySQL) directly via a logical replication slot.

- When an `INSERT` into `outbox_events` commits, PostgreSQL's `pgoutput` plugin decodes the row change and streams it through Debezium's **Outbox Event Router SMT**, which extracts the payload and routes it directly to the target Kafka topic.
- Eliminates `SELECT` polling overhead and `UPDATE` contention; monitor logical replication slot lag closely so a stalled connector never causes unbounded WAL disk growth (see [logical_replication.md](../data/postgres/logical_replication.md)).

---

### 5. At-Least-Once Delivery & Idempotent Consumers

The Transactional Outbox Pattern guarantees **At-Least-Once Delivery**, not distributed Exactly-Once Delivery. If the relay crashes **after** receiving a broker `ACK` but **before** marking the row `PUBLISHED`, the restarted relay picks up the same `PENDING` row and republishes a duplicate.

Consumers must therefore implement the **Idempotent Consumer Pattern**:

- **Global Deduplication Key**: Use `outbox_events.id` (UUID) as the message's unique idempotency key.
- **Atomic Deduplication Table**: Inside the consumer's own local database transaction (alongside its business update), insert into `processed_messages`; if **0 rows** are inserted, skip business execution safely and acknowledge the message:

```sql
INSERT INTO processed_messages (message_id, processed_at)
VALUES (:messageId, NOW())
ON CONFLICT (message_id) DO NOTHING;
-- Output: 0 rows affected => duplicate delivery, skip business logic safely
```

#### Interaction

```mermaid
flowchart TD
    Relay["Outbox Publisher"] -->|"1. Publish Event"| Broker["Message Broker"]
    Broker -->|"2. ACK Received"| Relay
    Relay -.->|"Crash Before DB Update"| Fail["Publisher Process Dies"]
    Fail -.->|"3. Restart / Next Poller"| Replay["Picks Up Same Row (Still PENDING)"]
    Replay -->|"4. Republish Duplicate Event"| Broker
    Broker -->|"Duplicate Deliveries"| Consumer["Downstream Consumer"]
    Consumer --> Check{"Seen Event ID Before?"}
    Check -->|"No (New)"| Execute["Process Message & Store Event ID"]
    Check -->|"Yes (Duplicate)"| Discard["Acknowledge & Discard"]
```

---

### 6. Handling Publish Failures, Poison Events & Backpressure

A corrupt payload, invalid schema, or unreachable partition key can cause repeated publish failures and Head-of-Line block subsequent outbox rows:

- **Exponential Backoff with Jitter**: Retry transient broker or network errors with bounded exponential backoff and randomized jitter to avoid thundering herds.
- **Dead Letter Quarantine**: Once an event breaches the retry cap (e.g., `retry_count >= 5`), set `status = 'FAILED'`, record `last_error`, and divert it to a Dead Letter Queue or dead outbox table for forensic triage (see [dlq.md](./dlq.md)).
- **Publisher Flow Control**: Enforce bounded batching and backpressure on relays so backlog drains do not saturate broker ingress (see [backpressure.md](./backpressure.md)).

#### Interaction

```mermaid
flowchart LR
    Outbox["Outbox Events (Evt 1, Poison Evt 2, Evt 3)"] --> Publisher["Outbox Publisher"]
    Publisher --> Try["Attempt Publish"]
    Try -->|"Success"| Broker["Primary Message Broker"]
    Try -->|"Failed"| Count{"retry_count >= Max (e.g., 5)?"}
    Count -->|"No"| Backoff["Exponential Backoff + Jitter"]
    Backoff --> Try
    Count -->|"Yes (Poison)"| DLQ["Mark FAILED / Route to DLQ"]
```

---

### 7. Production Best Practices

- **Database Design & Retention**:
  - Keep a dedicated `outbox_events` table with `id`, `aggregate_type`, `aggregate_id`, `event_type`, `payload` (`JSONB`), `headers`, `status`, and `created_at`.
  - Add a partial index (`WHERE status = 'PENDING'`) for polling and use `aggregate_id` as the message key for per-aggregate ordering.
  - Prevent unbounded table bloat via periodic purge jobs (e.g., delete `PUBLISHED` rows after **7 days**) or PostgreSQL **declarative table partitioning** (e.g., monthly partitions dropped cleanly in bulk).
- **Publishing Reliability**:
  - Relay events in batches (**50–500 rows**) to amortize network roundtrips, using `FOR UPDATE SKIP LOCKED` for concurrent pollers or Debezium CDC for sub-second high-throughput pipelines.
  - Apply bounded backoff on broker errors, isolate poison events to a [dlq.md](./dlq.md) after $N$ retries, and enforce [backpressure.md](./backpressure.md) during backlog drains.
- **Consumer Safety**:
  - Treat delivery as **at-least-once** everywhere and deduplicate every consumer using `outbox_events.id` inside the consumer's local transaction.
- **Observability & Alerting**:
  - Monitor pending outbox lag (`COUNT(*) WHERE status = 'PENDING'`) and oldest pending event age, alerting when lag breaches SLA (e.g., oldest pending event **> 10 seconds**).

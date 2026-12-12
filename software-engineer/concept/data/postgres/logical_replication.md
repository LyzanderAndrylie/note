# PostgreSQL Logical Replication

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Aug 17, 2026               |
| Last Updated  | Dec 12, 2026               |

## References

- [PostgreSQL Official Documentation: Logical Replication](https://www.postgresql.org/docs/current/logical-replication.html): Publish-subscribe architecture, publications, subscriptions, row filters, column lists, and restrictions
- [PostgreSQL Official Documentation: Logical Decoding](https://www.postgresql.org/docs/current/logicaldecoding.html): WAL logical decoding, output plugins (`pgoutput`), replication slots, and `pg_logical_emit_message`
- [PostgreSQL Official Documentation: `pg_replication_slots`](https://www.postgresql.org/docs/current/view-pg-replication-slots.html): Slot state columns (`restart_lsn`, `confirmed_flush_lsn`, `wal_status`, `safe_wal_size`)
- [PostgreSQL Official Documentation: `CREATE PUBLICATION`](https://www.postgresql.org/docs/current/sql-createpublication.html): Publication syntax, row filtering, column lists, and `publish` action parameters
- [Debezium Documentation: PostgreSQL Connector](https://debezium.io/documentation/reference/stable/connectors/postgresql.html): Streaming changes with `pgoutput`, heartbeat action queries, and Outbox Event Router integration
- [outbox.md](../../distributed-systems/outbox.md): Transactional Outbox pattern using logical replication and Debezium CDC
- [kafka.md](../../distributed-systems/kafka.md): Streaming decoded PostgreSQL WAL changes into Kafka / Redpanda topics

## Description

**PostgreSQL Logical Replication** uses a publish-subscribe model to stream row-level data changes (`INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`) decoded from Write-Ahead Logs (WAL) rather than copying raw disk blocks byte-for-byte like physical replication. It enables selective table/row replication across PostgreSQL instances and real-time Change Data Capture (CDC) pipelines (such as Debezium into Kafka/Redpanda).

## Concepts

### 1. Core Publish-Subscribe Architecture (Publication, Shared WAL, Slot)

Logical replication coordinates three publisher-side primitives to capture, decode, filter, and stream transactional changes:

- **Publication (Blueprint)**: Passive catalog definition on the publisher specifying _which_ tables, columns, DML actions, and row-level filters (`WHERE` clauses) are exposed.
- **Shared WAL Pool (`pg_wal`)**: Single cluster-wide directory of Write-Ahead Logs. With `wal_level = logical`, PostgreSQL writes sufficient metadata to reconstruct row-level SQL changes.
- **Logical Replication Slot (Bookmark)**: Active server-side pointer tracking a subscriber's progress via `confirmed_flush_lsn` (last LSN acknowledged by the consumer) and `restart_lsn` (oldest WAL position required to restart decoding). It prevents PostgreSQL from deleting unread WAL segments.
- **End-to-End Lifecycle**:
  1. **Write**: Application commits a mutation (e.g., into `outbox_event`); PostgreSQL appends it to the shared WAL pool.
  2. **Decode & Filter**: The `walsender` background process reads WAL records, decodes them with the `pgoutput` output plugin into structured row events, and checks the publication catalog (table membership and row filters like `WHERE topic = '<topic-name>'`); non-matching rows are skipped.
  3. **Stream & Advance**: `walsender` streams decoded logical events (not raw WAL bytes) to the subscriber (e.g., Kafka Connect / Debezium). Once the subscriber acknowledges a flush LSN, `walsender` advances the slot's `confirmed_flush_lsn` and `restart_lsn`.
  4. **Transform (CDC)**: Debezium's Outbox SMT routes the payload directly into target Kafka / Redpanda topics (see [outbox.md](../../distributed-systems/outbox.md)).

#### Interaction

```mermaid
sequenceDiagram
    autonumber
    actor App as Application

    box PostgreSQL Database Engine
        participant WAL as Shared WAL Pool<br/>(File 101, 102, 103)
        participant WS as WAL Sender + pgoutput Plugin
        participant Pub as Publication Catalog<br/>(account_outbox_pub)
        participant Slot as Replication Slot State<br/>(Debezium Bookmark)
    end

    box Kafka Connect JVM
        participant Deb as Debezium Postgres Connector
    end

    participant Kafka as Redpanda / Kafka

    App->>WAL: Write Outbox Event (SQL Mutation)
    activate WAL
    Note over WAL: Append transaction data<br/>to current WAL file
    deactivate WAL

    alt Subscriber connected
        WS->>WAL: Read WAL records
        WS->>Pub: Check publication membership & row filters
        Note over WS: Decode WAL to logical change events<br/>(using pgoutput plugin)

        alt Row matches publication filter
            WS->>Deb: Stream Decoded Logical Change Events
            activate Deb
            Note over Deb: Receive logical events,<br/>run Outbox SMT, route to target topic
            Deb->>Kafka: Publish to Dynamic Outbox Topic
            Deb-->>WS: Send ACK (Flush LSN)
            deactivate Deb
            WS->>Slot: Advance confirmed_flush_lsn & restart_lsn
        else Row does not match filter
            Note over WS: Filtered out / Skipped
        end
    else Subscriber disconnected (slot inactive)
        Note over Slot: Slot pins WAL Files 102+<br/>and blocks deletion on disk
    end
```

### 2. Shared WAL Retention & the Low-Traffic Slot Problem

Because all replication slots share the same cluster-wide `pg_wal` directory, PostgreSQL **never removes a WAL segment** until the slowest slot (active **or** inactive) no longer needs it.

![replication_slot_lsn_lag.jpg](./attachments/replication_slot_lsn_lag.jpg)

- **LSN Ordering & Lag Formulas**: Always `restart_lsn` ≤ `confirmed_flush_lsn` ≤ `pg_current_wal_lsn()`. `retained_wal` (`pg_current_wal_lsn() - restart_lsn`) is the total WAL pinned on disk (including any in-flight transaction restart buffer); `flush_lag` (`pg_current_wal_lsn() - confirmed_flush_lsn`) is unconfirmed consumer lag.
- **Disk Exhaustion Risk**: A permanently offline subscriber freezes its slot, causing `pg_wal` to grow until the primary runs out of disk and crashes.
- **Safety Cap (`max_slot_wal_keep_size`, PG 13+)**: Caps the maximum WAL retained per slot. Once exceeded, PostgreSQL invalidates the slot (`wal_status = 'lost'`) and purges old WAL to protect the primary.
- **Recovery Cost**: `safe_wal_size` reports remaining headroom before invalidation. A `lost` slot must be recreated, and any missed rows in the gap must be recovered (e.g., by re-snapshotting).

#### a. Active Low-Traffic Slot Lag

Even when `active = true` and a Debezium connector is healthy, a slot whose publication rarely receives writes can pin gigabytes of WAL:

| `slot_name`       | `active` | `retained_wal` | `flush_lag` |
| ----------------- | -------- | -------------- | ----------- |
| `debezium_slot`   | `true`   | 1187 kB        | 705 kB      |
| `debezium_slot_2` | `true`   | **20 GB**      | **18 GB**   |

- **Root Cause**: All slots read the same cluster-wide WAL. `debezium_slot_2`'s `walsender` decodes everything and drops changes outside its publication, so Debezium receives nothing (keepalives do not advance offsets). Because Debezium only advances `confirmed_flush_lsn` after emitting and committing a record, the slot stays pinned at its last published event while other traffic fills `pg_wal`.

> [!NOTE]
> `restart_lsn` trailing `confirmed_flush_lsn` is normal. The warning sign is `confirmed_flush_lsn` falling far behind `pg_current_wal_lsn()`.

##### Interaction

```mermaid
flowchart LR
    E["slot_2 event<br/>debezium_slot_2<br/>confirmed_flush_lsn (stuck)"]
    O1["other"]
    O2["other"]
    O3["... 20 GB of other traffic ...<br/>(retained on disk)"]
    N["now<br/>debezium_slot<br/>(keeps up)"]
    E --> O1 --> O2 --> O3 --> N

    classDef stuck stroke:#e5534b,stroke-width:2px
    classDef ok stroke:#57ab5a,stroke-width:2px
    class E stuck
    class N ok
```

#### b. Fix: Heartbeat Interval + Action Query

A Debezium slot only advances when the entire offset-commit chain completes:

```mermaid
flowchart LR
    A["Debezium receives<br/>a change"] --> B["offset =<br/>change LSN"]
    B --> C["Record passes through<br/>Kafka Connect"]
    C --> D["Connect commits<br/>the offset"]
    D --> E["Debezium confirms<br/>LSN to Postgres"]
    E --> F["Slot advances"]
```

A low-traffic slot breaks this chain in two places; `heartbeat.interval.ms` drives both on every tick, and omitting `heartbeat.action.query` only fixes the second gap (Debezium keeps committing the same stuck offset):

| Broken Link                                                           | Fixed By                                                                           |
| --------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| **Nothing arrives**: No published changes, so the offset never moves. | `heartbeat.action.query` writes a WAL change that this slot _will_ receive.        |
| **Nothing is emitted**: No records, so Kafka Connect never commits.   | The **heartbeat record** emitted on each `heartbeat.interval.ms` tick triggers it. |

##### Interaction

```mermaid
sequenceDiagram
    autonumber
    participant Deb as Debezium
    participant PG as Postgres (WAL + slot)
    participant KC as Kafka Connect

    Note over Deb,PG: Slot stuck at 84/A8, current WAL at 89/47
    Deb->>PG: Tick: run heartbeat.action.query
    Note over PG: New WAL record at 89/47
    PG->>Deb: pgoutput streams the change
    Note over Deb: offset = 89/47
    Deb->>KC: Emit heartbeat record
    KC->>KC: Commit offset 89/47
    Deb->>PG: Confirm flush LSN 89/47
    Note over PG: Slot advances, old WAL can be removed
```

Choose one of two `heartbeat.action.query` strategies:

| Option                                    | DB Setup                                                                       | Watch Out For                                                                                                  |
| ----------------------------------------- | ------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
| **A. `pg_logical_emit_message` (PG 14+)** | None (`pgoutput` forwards logical decoding messages regardless of publication) | Emits a record to `<topic.prefix>.message`; must be filtered out before the outbox transform.                  |
| **B. Heartbeat table**                    | Create table and run `ALTER PUBLICATION <pub> ADD TABLE debezium_heartbeat;`   | Keep out of `table.include.list` so Debezium updates its offset then drops the event before the outbox router. |

- **Filter Heartbeats Before Outbox SMT**: Outbox connectors using `ByteArrayConverter` only serialize raw bytes; heartbeat and Option A message records carry a `Struct` and crash the task if not dropped. Dropping records in a Filter SMT does **not** undo the offset update because Debezium records the offset when polling the change, before transforms execute.

```jsonc
{
  "heartbeat.interval.ms": "60000",

  // Option A (PG 14+): logical decoding message (no table setup needed)
  "heartbeat.action.query": "SELECT pg_logical_emit_message(false, 'heartbeat', now()::varchar)",

  // Option B: heartbeat table (add to publication, omit from table.include.list)
  // "heartbeat.action.query": "INSERT INTO debezium_heartbeat (id, ts) VALUES (1, now()) ON CONFLICT (id) DO UPDATE SET ts = EXCLUDED.ts",

  // Drop heartbeat (and Option A .message) Struct records before ByteArrayConverter / Outbox SMT
  "transforms": "dropHeartbeat,outbox",
  "transforms.dropHeartbeat.type": "org.apache.kafka.connect.transforms.Filter",
  "transforms.dropHeartbeat.predicate": "isHeartbeat",
  "predicates": "isHeartbeat",
  "predicates.isHeartbeat.type": "org.apache.kafka.connect.transforms.predicates.TopicNameMatches",
  "predicates.isHeartbeat.pattern": "__debezium-heartbeat\\..*|<topic.prefix>\\.message",
}
```

### 3. Publications (Publisher-Side Blueprints)

Publications define the tables, columns, rows, and DML actions exposed to subscribers without holding WAL on their own.

- **Scope Options**: Publish all current and future tables (`FOR ALL TABLES`), specific tables, filtered rows (PG 15+), specific columns to omit sensitive fields (PG 15+), or specific DML actions (`WITH (publish = 'insert')` for append-only audit/outbox streams).
- **Drop & Recreate Caveat**: `DROP PUBLICATION` destroys the publication completely; resuming replication requires recreating it on the publisher and running `ALTER SUBSCRIPTION ... REFRESH PUBLICATION` on the subscriber.

```sql
-- Publish all tables (automatically includes future tables)
CREATE PUBLICATION my_all_tables_pub FOR ALL TABLES;

-- Publish specific tables
CREATE PUBLICATION my_specific_pub FOR TABLE users, orders;

-- Publish with row filtering (PG 15+)
CREATE PUBLICATION us_users_pub
FOR TABLE users WHERE (country = 'US' AND status = 'active');

-- Publish specific columns only (PG 15+)
CREATE PUBLICATION public_profile_pub
FOR TABLE users (id, username, email);

-- Publish INSERTs only (ignores UPDATE/DELETE; useful for audit logs)
CREATE PUBLICATION insert_only_pub
FOR TABLE logs WITH (publish = 'insert');

-- Modify or drop an existing publication
ALTER PUBLICATION my_specific_pub ADD TABLE products;
ALTER PUBLICATION my_specific_pub DROP TABLE orders;
ALTER PUBLICATION my_specific_pub SET TABLE customers, invoices;
DROP PUBLICATION IF EXISTS my_pub;
```

### 4. Replica Identity (Old Row Keys for `UPDATE` & `DELETE`)

When replicating `UPDATE` or `DELETE`, PostgreSQL logs an "old row key" in WAL—controlled by **Replica Identity**—so subscribers can locate the exact target row. Without one, mutations fail immediately:

```text
ERROR: cannot update table "orders" because it does not have a replica identity and publishes updates
```

> [!TIP]
> Publications restricted to `INSERT` only (`WITH (publish = 'insert')`) do **not** require a replica identity because inserts never match existing rows.

| Mode          | Old Values Logged in WAL        | Requirements                                                           | Performance / Behavior                                                               |
| ------------- | ------------------------------- | ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| `DEFAULT`     | **Primary Key** columns only    | Table has a Primary Key (otherwise behaves like `NOTHING`)             | Best — minimal WAL overhead                                                          |
| `USING INDEX` | Chosen **unique index** columns | Non-partial, non-deferrable `UNIQUE` index with all columns `NOT NULL` | Good — comparable to PK                                                              |
| `FULL`        | **All columns** of the old row  | None (works on any table)                                              | Heavy — higher WAL volume, slower subscriber lookups, expensive with TOASTed columns |
| `NOTHING`     | None                            | N/A                                                                    | `UPDATE` / `DELETE` cannot be replicated                                             |

```sql
-- Inspect current replica identity ('d'=default, 'n'=nothing, 'f'=full, 'i'=index)
SELECT relname, relreplident
FROM pg_class
WHERE relname = 'orders';

-- Configure replica identity
ALTER TABLE orders REPLICA IDENTITY USING INDEX orders_external_id_idx;
ALTER TABLE legacy_events REPLICA IDENTITY FULL;
ALTER TABLE orders REPLICA IDENTITY DEFAULT;
```

> [!WARNING]
>
> - **Partitioned Tables**: `ALTER TABLE ... REPLICA IDENTITY` on a parent table does **not** propagate to existing or future child partitions; set it on every leaf partition individually.
> - **Row Filters (PG 15+)**: Every column referenced in a publication's `WHERE` clause must be part of the table's replica identity (or use `REPLICA IDENTITY FULL`), otherwise `UPDATE` and `DELETE` fail.

#### a. `USING INDEX` Requirements

- **Non-Partial**: No `WHERE` predicate on the index so every row in the table is uniquely covered.
- **All Columns `NOT NULL`**: `NULL ≠ NULL` prevents deterministic equality matching on the subscriber.
- **Non-Deferrable**: PostgreSQL logs WAL records at **statement execution time**, not at `COMMIT`. A `DEFERRABLE` unique constraint permits temporary duplicates mid-transaction (such as swapping values between two rows), which would emit an ambiguous old key to WAL before commit-time validation runs:

```sql
-- Why DEFERRABLE unique indexes are rejected for replica identity:
CREATE TABLE seats (
    id INT PRIMARY KEY,
    seat_number INT UNIQUE DEFERRABLE INITIALLY DEFERRED
);

BEGIN;
UPDATE seats SET seat_number = 2 WHERE id = 1;  -- seat 2 briefly duplicated in WAL
UPDATE seats SET seat_number = 1 WHERE id = 2;  -- swap finishes before check
COMMIT;  -- passes at commit, but WAL already logged an ambiguous old key
```

### 5. Replication Slot Monitoring & Cleanup (Publisher Side)

Slots are typically created automatically by subscriptions or CDC connectors, but require continuous lag monitoring and manual cleanup when subscribers are decommissioned.

- **Alert on Lag, Not Only `active = false`**: Active low-traffic slots can still exhaust disk.
- **`restart_lsn` vs. `confirmed_flush_lsn`**: `restart_lsn` tracks on-disk WAL retention (what blocks WAL removal); `confirmed_flush_lsn` tracks consumer processing lag.
- **PG 13+ Health Columns**: `wal_status` (`reserved`, `extended`, `unreserved`, `lost`) and `safe_wal_size` expose proximity to `max_slot_wal_keep_size` invalidation.

```sql
-- 1. Monitor slot status, retained WAL, flush lag, and invalidation headroom (wal_status/safe_wal_size: PG 13+)
SELECT slot_name,
       plugin,
       active,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn))        AS retained_wal,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), confirmed_flush_lsn)) AS flush_lag,
       pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)                        AS wal_retained_bytes,
       pg_wal_lsn_diff(pg_current_wal_lsn(), confirmed_flush_lsn)                AS consumer_lag_bytes,
       wal_status,
       safe_wal_size
FROM pg_replication_slots
ORDER BY pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn) DESC;

-- 2. Clean up a stale slot whose subscriber was permanently destroyed
-- Terminate any zombie walsender still attached to the slot
SELECT pg_terminate_backend(active_pid)
FROM pg_replication_slots
WHERE slot_name = 'your_slot_name' AND active = true;

-- Drop the slot to release pinned WAL segments
SELECT pg_drop_replication_slot('your_slot_name');
```

### 6. Subscription Control & `psql` Inspection (Subscriber Side)

During maintenance or troubleshooting, pause replication from the subscriber side instead of dropping publications—disabling a subscription halts streaming while preserving the slot bookmark on the publisher.

```sql
-- Pause streaming while keeping the publisher slot intact
ALTER SUBSCRIPTION my_sub DISABLE;

-- Resume streaming from the exact paused LSN
ALTER SUBSCRIPTION my_sub ENABLE;

-- Sync new tables or a recreated publication
ALTER SUBSCRIPTION my_sub REFRESH PUBLICATION;
```

| `psql` Command | Scope      | Purpose                                                               |
| -------------- | ---------- | --------------------------------------------------------------------- |
| `\dRp`         | Publisher  | List all publications                                                 |
| `\dRp+`        | Publisher  | Show publication details (tables, row filters, column lists, actions) |
| `\dRs`         | Subscriber | List all subscriptions                                                |

# PostgreSQL Multi-Version Concurrency Control (MVCC)

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Sep 12, 2026               |
| Last Updated  | Dec 12, 2026               |

## References

- [PostgreSQL Official Documentation: Chapter 13. Concurrency Control](https://www.postgresql.org/docs/current/mvcc.html): MVCC architecture, transaction isolation levels, explicit locking, and visibility semantics
- [PostgreSQL Official Documentation: Transaction Isolation & EvalPlanQual](https://www.postgresql.org/docs/current/transaction-iso.html#XACT-READ-COMMITTED): Read Committed re-evaluation (EPQ), Repeatable Read, and Serializable Snapshot Isolation (SSI)
- [PostgreSQL Official Documentation: Routine Vacuuming](https://www.postgresql.org/docs/current/routine-vacuuming.html): Dead tuple reclamation, Visibility Map, autovacuum tuning, and XID wraparound prevention
- [PostgreSQL Official Documentation: Heap-Only Tuples (HOT)](https://www.postgresql.org/docs/current/storage-hot.html): In-page tuple chaining, opportunistic pruning, and secondary index write reduction
- [H. Berenson et al.: A Critique of ANSI SQL Isolation Levels (SIGMOD 1995)](https://www.microsoft.com/en-us/research/publication/a-critique-of-ansi-sql-isolation-levels/): Formal classification of concurrency anomalies and snapshot isolation
- [Eyo Chen: A Straightforward Guide for MVCC in Postgres](https://dev.to/eyochen/a-straightforward-guide-for-mvcc-in-postgres-15b4): Visual walkthrough of `xmin`/`xmax` tuple headers, snapshots, and vacuuming
- [row_oriented_heap.md](./row_oriented_heap.md): 8 KB heap page structure, line pointers, physical `ctid` addresses, and `shared_buffers`
- [lock.md](./lock.md): Application-level optimistic vs. pessimistic locking and row-level lock modes (`FOR UPDATE`, `SKIP LOCKED`)
- [indexing.md](./indexing.md): How indexes reference heap `ctid`s, Visibility Map index-only scans, and HOT update interactions
- [explain_analyze.md](./explain_analyze.md): Reading `EXPLAIN (ANALYZE, BUFFERS)` plans and diagnosing Visibility Map `Heap Fetches`
- [advance_query.md](./advance_query.md): CTE execution, `ON CONFLICT`, and advanced query behavior under MVCC
- [dbos.md](../../../lib/go/dbos.md): Durable workflow orchestration leveraging PostgreSQL MVCC and transactional checkpoints

## Description

**Multi-Version Concurrency Control (MVCC)** is PostgreSQL's concurrency engine for maintaining ACID transaction isolation without forcing readers and writers to block each other. Instead of overwriting rows in place under strict Two-Phase Locking (2PL), PostgreSQL appends new physical tuple versions to heap pages and filters them per query or transaction using point-in-time snapshots.

## Concepts

### 1. Core MVCC Paradigm: Readers Never Block Writers

Under traditional lock-based protocols (strict 2PL), shared read locks block writers and exclusive write locks block both readers and other writers, crippling throughput under contention. PostgreSQL avoids reader-writer blocking by versioning rows directly inside the heap:

- **Non-In-Place Updates**: `UPDATE` does **not** overwrite an existing row; it inserts a brand-new tuple version into the heap and stamps the old version as expired. `DELETE` only stamps the tuple as expired without immediately removing its bytes.
- **Version Chains (`t_ctid`)**: Successive updates link older tuples forward to newer physical versions via tuple pointer offsets (`t_ctid`).
- **Point-in-Time Snapshots**: Every statement or transaction evaluates rows against a **Snapshot**, walking version chains and returning only the tuple version visible at that snapshot's horizon.
- **Lazy Transaction ID Allocation**: Read-only transactions receive a lightweight **Virtual Transaction ID (`vxid`)** at `BEGIN`; PostgreSQL allocates a real 32-bit `xid` only on the first write (or explicit `pg_current_xact_id()`), preventing read traffic from accelerating XID wraparound.

---

### 2. Tuple Headers (`HeapTupleHeaderData`) & Snapshots (`SnapshotData`)

PostgreSQL embeds MVCC metadata directly inside every tuple's **23-byte fixed header** (padded to **24 bytes** on 64-bit `MAXALIGN`, plus an optional null bitmap) inside each 8 KB heap page (see [row_oriented_heap.md](./row_oriented_heap.md)), and evaluates visibility against an in-memory **Snapshot**.

![mvcc_tuple_and_snapshot.jpg](./attachments/mvcc_tuple_and_snapshot.jpg)

#### a. Heap Tuple Header Fields (`HeapTupleHeaderData`)

| Header Field      | Size                           | Purpose                                                                                                                                                                                                                             |
| :---------------- | :----------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`t_xmin`**      | 4 bytes (32-bit `xid`)         | Transaction ID that **inserted/created** this tuple version.                                                                                                                                                                        |
| **`t_xmax`**      | 4 bytes (32-bit `xid`)         | Transaction ID that **deleted, updated, or row-locked** this tuple (`0` / `InvalidXid` if untouched). Holds a `MultiXactId` (`HEAP_XMAX_IS_MULTI`) for shared row locks.                                                            |
| **`t_cid`**       | 4 bytes                        | Command ID (`0, 1, 2...`) tracking which statement inside a single transaction created (`cmin`) or deleted (`cmax`) the tuple; uses a backend-local **Combo CID** if both occur in one transaction. Overlays `t_xvac` in a C union. |
| **`t_ctid`**      | 6 bytes (`BlockId` + `Offset`) | Physical address `(page_number, item_offset)`. Points to itself for the latest version, or forward to the next tuple version after an `UPDATE`.                                                                                     |
| **`t_infomask2`** | 2 bytes                        | Column (attribute) count plus HOT flags (`HEAP_HOT_UPDATED`, `HEAP_ONLY_TUPLE`).                                                                                                                                                    |
| **`t_infomask`**  | 2 bytes                        | **Hint bits** caching commit/abort/lock/freeze states (`HEAP_XMIN_COMMITTED`, `HEAP_XMIN_INVALID`, `HEAP_XMAX_COMMITTED`, `HEAP_XMAX_LOCK_ONLY`, `HEAP_XMIN_FROZEN`) to avoid repeated Commit Log (`pg_xact`) lookups.              |
| **`t_hoff`**      | 1 byte                         | Byte offset from header start to user column data (always a multiple of `MAXALIGN`).                                                                                                                                                |

> [!NOTE]
> **Read Queries Can Dirty Pages**: The first reader that verifies a tuple's `pg_xact` commit status writes the result back into `t_infomask` hint bits. Setting hint bits dirties the 8 KB page in `shared_buffers`—and generates WAL if `wal_log_hints = on` or data checksums are enabled—so even pure `SELECT` queries after a bulk load can trigger disk writes.

#### b. Transaction Snapshots (`SnapshotData`)

In PostgreSQL internals (and exposed as `xmin:xmax:xip_list` via `pg_current_snapshot()`), a snapshot is defined as:

$$\text{Snapshot} = (\text{xmin}, \text{xmax}, [\text{xip\_list}])$$

- **`xmin`**: Lowest transaction ID still in flight when the snapshot was taken (equals `min(xip_list)`, or `xmax` if no writers are active). Every transaction with $\text{xid} < \text{xmin}$ has already committed or aborted.
- **`xmax`**: Highest assigned transaction ID $+ 1$. Every transaction with $\text{xid} \ge \text{xmax}$ started after the snapshot and is unconditionally invisible.
- **`xip_list`**: Active in-flight transaction IDs in $[\text{xmin}, \text{xmax})$ at snapshot time. IDs in `xip_list` are invisible; IDs in $[\text{xmin}, \text{xmax}) \setminus \text{xip\_list}$ finished before the snapshot and are visible if committed.

```sql
-- Inspect hidden MVCC system columns on any table
SELECT ctid, xmin, xmax, cmin, cmax, id, balance
FROM accounts
WHERE id = 101;

-- Inspect the active snapshot (xmin:xmax:xip_list) and current transaction ID (PG 13+)
SELECT pg_current_snapshot(), pg_current_xact_id_if_assigned();
-- Example output: 102:108:102,105 | NULL (read-only tx holds only a virtual XID)
```

---

### 3. Tuple Visibility Rules (`HeapTupleSatisfiesMVCC`)

During a heap scan, PostgreSQL dispatches each tuple through `HeapTupleSatisfiesVisibility` (calling `HeapTupleSatisfiesMVCC` for standard MVCC snapshots), checking **creator (`t_xmin`)**, **command order (`cmin`/`cmax`)**, **row-lock vs. delete (`HEAP_XMAX_LOCK_ONLY`)**, and **deleter (`t_xmax`)**:

- **Self-visibility & Halloween Protection**: Changes by the current transaction (`My_TrxID`) are visible only if created by an **earlier** command (`cmin < curcid`), preventing a single `UPDATE` from re-scanning tuples it just wrote; rows deleted by an earlier command of `My_TrxID` (`xmax == My_TrxID` and `cmax < curcid`) are invisible.
- **Row Locks Are Not Deletes**: Because `SELECT ... FOR UPDATE` / `FOR SHARE` also writes to `t_xmax`, visibility checks treat `HEAP_XMAX_INVALID` and `HEAP_XMAX_LOCK_ONLY` identically to `xmax = 0` (the tuple remains visible).
- **Frozen Fast-Path**: If `HEAP_XMIN_FROZEN` is set in `t_infomask`, `t_xmin` is unconditionally treated as committed before all snapshots without consulting `pg_xact`.

#### Interaction

```mermaid
flowchart TD
    Start["Inspect Tuple Version"] --> Q_Self{"xmin == My_TrxID?"}

    Q_Self -->|"Yes"| Q_Cmin{"Created by earlier command?<br/>(cmin < curcid)"}
    Q_Cmin -->|"No"| InvCurCmd["INVISIBLE (Current/future command)"]
    Q_Cmin -->|"Yes"| Q_SelfDel{"Real delete by self earlier?<br/>(xmax == My_TrxID, not LOCK_ONLY, cmax < curcid)"}
    Q_SelfDel -->|"Yes"| InvSelf["INVISIBLE (Deleted by self)"]
    Q_SelfDel -->|"No"| VisSelf["VISIBLE (Created by self)"]

    Q_Self -->|"No"| Q_XminFrozen{"HEAP_XMIN_FROZEN set?"}
    Q_XminFrozen -->|"Yes"| Q_XmaxActive
    Q_XminFrozen -->|"No"| Q_XminCommit{"Has xmin committed?"}
    Q_XminCommit -->|"No / Aborted"| InvAbort["INVISIBLE (Uncommitted / Aborted creator)"]
    Q_XminCommit -->|"Yes"| Q_XminSnap{"Is xmin before snapshot?<br/>(xmin < snap.xmin OR (xmin < snap.xmax AND not in xip_list))"}
    Q_XminSnap -->|"No"| InvFuture["INVISIBLE (In-flight or started after snapshot)"]

    Q_XminSnap -->|"Yes"| Q_XmaxActive{"Is xmax a real delete/update?<br/>(xmax != 0 AND not INVALID AND not LOCK_ONLY)"}
    Q_XmaxActive -->|"No"| VisLive["VISIBLE (Alive or lock-only)"]

    Q_XmaxActive -->|"Yes"| Q_XmaxSelf{"xmax == My_TrxID?"}
    Q_XmaxSelf -->|"Yes (cmax < curcid)"| InvSelfDel2["INVISIBLE (Deleted by self)"]
    Q_XmaxSelf -->|"Yes (cmax >= curcid)"| VisLive
    Q_XmaxSelf -->|"No"| Q_XmaxAbort{"Did xmax abort?"}
    Q_XmaxAbort -->|"Yes"| VisAbortDel["VISIBLE (Deletion rolled back)"]
    Q_XmaxAbort -->|"No"| Q_XmaxSnap{"Did xmax commit BEFORE snapshot?<br/>(committed AND visible in snap)"}
    Q_XmaxSnap -->|"Yes"| InvDel["INVISIBLE (Deleted before snapshot)"]
    Q_XmaxSnap -->|"No"| VisConcDel["VISIBLE (Deletion in-flight or after snapshot)"]
```

---

### 4. PostgreSQL Isolation Levels

PostgreSQL controls **when snapshots are refreshed** and **how concurrent write conflicts are resolved** via four SQL isolation levels.

> [!IMPORTANT]
> **PostgreSQL Default Is `READ COMMITTED`**: Introductory MVCC articles often claim "a snapshot is taken once at transaction start." That describes **`REPEATABLE READ`**, not PostgreSQL's default. Under PostgreSQL's default **`READ COMMITTED`**, a fresh snapshot is built for **every individual SQL statement**.

| Isolation Level                | Snapshot Built At   | Concurrent Write Behavior                               | Dirty Read | Non-Repeatable Read | Phantom Read        | Lost Update (Multi-Stmt) | Serialization Anomaly (Write Skew)\* |
| :----------------------------- | :------------------ | :------------------------------------------------------ | :--------- | :------------------ | :------------------ | :----------------------- | :----------------------------------- |
| **Read Uncommitted**           | Per statement       | Silently mapped to `READ COMMITTED`                     | Prevented  | Allowed             | Allowed             | Allowed                  | Allowed                              |
| **Read Committed** _(Default)_ | **Each statement**  | Blocks → `EvalPlanQual` (EPQ) re-evaluates latest tuple | Prevented  | Allowed             | Allowed             | Allowed                  | Allowed                              |
| **Repeatable Read**            | **First statement** | Blocks → Aborts (`40001`) on concurrent commit          | Prevented  | Prevented           | Prevented _(in PG)_ | Prevented                | Allowed                              |
| **Serializable (SSI)**         | **First statement** | Tracks `SIREAD` locks → Aborts (`40001`) on rw-cycles   | Prevented  | Prevented           | Prevented           | Prevented                | **Prevented**                        |

_\*Serialization anomalies include **Write Skew** (concurrent transactions read overlapping rows, satisfy invariant checks independently, and write disjoint rows that break a global invariant) and the **Read-Only Transaction Anomaly**._

```sql
-- Set isolation level for a single transaction (must run before first query)
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;
SELECT balance FROM accounts WHERE id = 1;
UPDATE accounts SET balance = balance - 50 WHERE id = 1;
COMMIT;

-- Safe, zero-abort snapshot for long-running read-only reporting under SSI
BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE READ ONLY DEFERRABLE;
SELECT sum(balance) FROM accounts;
COMMIT;
```

#### a. Read Committed (Default) & `EvalPlanQual` (EPQ)

- **Snapshot Timing**: A fresh snapshot is generated at the start of **each SQL statement**. If Transaction B commits new rows between two `SELECT` statements in Transaction A, Transaction A immediately sees them (**Non-Repeatable Reads** and **Phantom Reads** are allowed).
- **Concurrent Updates (`EvalPlanQual`)**:
  1. T1 acquires an exclusive row lock (`t_xmax` stamped) and writes a new uncommitted tuple version.
  2. T2 blocks waiting on T1's transaction ID.
  3. If T1 **rolls back**, T2 unblocks and updates the original tuple.
  4. If T1 **commits**, T2 unblocks and invokes **`EvalPlanQual` (EPQ)**: it follows `t_ctid` to the latest committed tuple, re-evaluates the `WHERE` predicate against it, and updates the new version if it still matches (or skips the row if the predicate now evaluates to false).

##### Interaction

```mermaid
sequenceDiagram
    autonumber
    participant T1 as Transaction 1 (Read Committed)
    participant DB as PostgreSQL Heap (Row ID 1)
    participant T2 as Transaction 2 (Read Committed)

    Note over DB: Tuple V1: balance = 100
    T1->>DB: UPDATE account SET balance = 120 WHERE id = 1
    Note over DB: T1 locks row and writes Tuple V2 (uncommitted)
    T2->>DB: UPDATE account SET balance = balance + 50 WHERE id = 1
    Note over DB: T2 BLOCKS on row lock held by T1
    T1->>DB: COMMIT
    Note over DB: V2 committed (balance = 120). Lock released.
    Note over DB,T2: T2 unblocks and triggers EvalPlanQual (EPQ)
    Note over T2: EPQ fetches V2, re-checks WHERE id = 1 (true), computes 120 + 50
    T2->>DB: Writes Tuple V3 (balance = 170)
    T2->>DB: COMMIT
    Note over DB: Final State: balance = 170 (no lost update for atomic statement)
```

> [!WARNING]
> `EvalPlanQual` only protects **single-statement atomic updates** (`SET balance = balance + 50`). It does **not** prevent lost updates across **multi-statement read-modify-write workflows** (`SELECT balance` → application calculation → `UPDATE SET balance = :new`). Use explicit row locks (`SELECT ... FOR UPDATE`) or optimistic version columns under Read Committed (see [lock.md](./lock.md)).

#### b. Repeatable Read ("First Committer Wins")

- **Snapshot Timing**: Snapshot is created at the **first non-transaction-control statement** (`SELECT`, `INSERT`, `UPDATE`, `DELETE`—not `BEGIN`) and stays frozen until transaction end.
- **Stronger Than ANSI SQL**: Prevents Dirty Reads, Non-Repeatable Reads, **Phantom Reads** (predicate scans walk the frozen snapshot), and Lost Updates.
- **First-Committer-Wins**: If T2 attempts to `UPDATE`, `DELETE`, or `SELECT ... FOR UPDATE` a row concurrently modified and committed by T1 after T2's snapshot, T2 blocks until T1 finishes and then immediately aborts on commit:

```text
ERROR: could not serialize access due to concurrent update (SQLSTATE 40001)
```

- **PostgreSQL vs. MySQL (InnoDB) Repeatable Read**:
  - **MySQL InnoDB**: Plain `SELECT` uses a snapshot ("consistent read"), while `UPDATE`/`DELETE`/`SELECT ... FOR UPDATE` use the latest committed row on disk ("current read"), which can silently overwrite concurrent updates unless locked upfront.
  - **PostgreSQL**: Strictly forbids modifying a tuple newer than the transaction's snapshot, aborting the follower with `40001` and eliminating lost updates.
- **Limits**: Does **not** prevent **Write Skew**; unique index checks on `INSERT` still validate against the latest committed state (raising `23505` on conflict). Applications must retry on `SQLSTATE 40001`.

##### Interaction

```mermaid
sequenceDiagram
    autonumber
    participant T1 as Transaction 1 (Repeatable Read)
    participant DB as PostgreSQL Heap (Row ID 1)
    participant T2 as Transaction 2 (Repeatable Read)

    T2->>DB: SELECT balance FROM account WHERE id = 1
    Note over T2: Snapshot frozen at XID 200. Sees V1 (balance = 100)
    T1->>DB: UPDATE account SET balance = 150 WHERE id = 1
    T1->>DB: COMMIT
    Note over DB: Tuple V2 committed by T1
    T2->>DB: UPDATE account SET balance = 110 WHERE id = 1
    Note over DB,T2: Conflict: V2 committed after T2 snapshot
    DB-->>T2: ERROR 40001: could not serialize access due to concurrent update
    Note over T2: T2 must ROLLBACK and retry
```

#### c. Serializable (SSI — Serializable Snapshot Isolation)

PostgreSQL achieves true serializability via **Serializable Snapshot Isolation (SSI)** without blocking readers or taking heavy read locks:

- **Non-Blocking `SIREAD` Predicate Locks**: Tracks lightweight in-memory locks at tuple, 8 KB page, or relation granularity solely to record **who read what**—never blocking concurrent reads or writes.
- **Dangerous Structure Detection ($rw$-antidependencies)**: Whenever a transaction writes a tuple read by a concurrent serializable transaction, SSI records an $rw$-antidependency edge ($T_1 \xrightarrow{rw} T_2$: $T_1$ read a version before $T_2$ replaced it). Instead of costly full graph cycle searches, PostgreSQL aborts a transaction when it detects a **dangerous structure**—two consecutive $rw$-edges ($T_1 \xrightarrow{rw} T_2 \xrightarrow{rw} T_3$, including a 2-cycle $T_1 \xrightarrow{rw} T_2 \xrightarrow{rw} T_1$) where $T_3$ commits first:

```text
ERROR: could not serialize access due to read/write dependencies among transactions (SQLSTATE 40001)
```

- **Trade-Offs & Tuning**:
  - **False Positives**: Both the two-edge heuristic and `SIREAD` lock escalation (tuple → page → table when `max_pred_locks_per_transaction` / `max_pred_locks_per_page` / `max_pred_locks_per_relation` fill up) can trigger `40001` aborts even when a serial order exists; application retry loops on `SQLSTATE 40001` are mandatory.
  - **Read-Only Optimization**: `SERIALIZABLE READ ONLY DEFERRABLE` waits briefly for a safe snapshot and then runs with zero serialization aborts.

##### Interaction

```mermaid
sequenceDiagram
    autonumber
    participant T1 as Transaction 1 (Doctor Alice)
    participant SSI as PostgreSQL SSI Engine
    participant T2 as Transaction 2 (Doctor Bob)

    Note over SSI: Invariant: >= 1 doctor on call. Alice & Bob are both active.
    T1->>SSI: SELECT count(*) FROM on_call (Result = 2)
    Note over SSI: Acquires SIREAD lock on on_call for T1
    T2->>SSI: SELECT count(*) FROM on_call (Result = 2)
    Note over SSI: Acquires SIREAD lock on on_call for T2

    T1->>SSI: UPDATE on_call SET active = false WHERE doctor = 'Alice'
    Note over SSI: Records rw-edge: T2 -> T1 (T2 read set modified by T1)
    T2->>SSI: UPDATE on_call SET active = false WHERE doctor = 'Bob'
    Note over SSI: Records rw-edge: T1 -> T2 (T1 read set modified by T2)

    T1->>SSI: COMMIT
    SSI-->>T1: COMMIT OK (Alice goes off call)
    T2->>SSI: COMMIT
    Note over SSI: Dangerous structure committed: T1 -> T2 -> T1 (Write Skew)
    SSI-->>T2: ERROR 40001: could not serialize access due to read/write dependencies
    Note over T2: T2 aborts! Bob stays on call; invariant preserved.
```

#### d. Read Uncommitted

- **Not Implemented**: Executing `SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED` is syntactically accepted per ANSI SQL but silently mapped to **`READ COMMITTED`**.
- **Architectural Reason**: Tuple visibility strictly checks `t_xmin` against `pg_xact` commit status; uncommitted versions from other transactions are physically invisible to readers, making dirty reads impossible.

---

### 5. MVCC Costs: Bloat, HOT Updates, `VACUUM` & XID Wraparound

Because updates append full row copies instead of mutating in place, MVCC trades reader-writer concurrency for storage bloat, secondary index write amplification, and background garbage collection.

![mvcc_hot_vs_vacuum.jpg](./attachments/mvcc_hot_vs_vacuum.jpg)

#### a. Tuple Bloat, Write Amplification & HOT Optimization

- **Tuple Bloat**: Updating one row 1,000 times writes **1,000 physical tuples** to heap pages; dead versions keep occupying disk and `shared_buffers` until reclaimed.
- **Secondary Index Write Amplification**: Every PostgreSQL index stores physical `ctid` pointers. On a non-HOT update, **every secondary index** on the table must insert a new entry pointing to the new tuple's `ctid` (see [indexing.md](./indexing.md)).
- **HOT (Heap-Only Tuples)**: Skips all index writes when two conditions hold:
  1. The `UPDATE` modifies **zero indexed columns**, AND
  2. The new tuple fits inside the **same 8 KB heap page**.
  - PostgreSQL marks the old tuple `HEAP_HOT_UPDATED` and the new tuple `HEAP_ONLY_TUPLE` in `t_infomask2` and links them via an in-page `t_ctid` chain. Index lookups land on the root line pointer and follow the chain in memory.
  - **Opportunistic Pruning**: Regular queries reading a page can prune dead intermediate HOT tuples in place without waiting for `VACUUM`.

> [!TIP]
> On update-heavy tables, lower table `fillfactor` below the default `100` (e.g., `ALTER TABLE accounts SET (fillfactor = 80);`) to reserve free space on each 8 KB heap page for in-page HOT updates.

#### b. `VACUUM`, Autovacuum, FSM & Visibility Map

A tuple becomes a **dead tuple** once its `t_xmax` has committed and is older than the **oldest active transaction snapshot (`backend_xmin`)** across the cluster.

- **Standard `VACUUM` / Autovacuum**: Runs concurrently (`SHARE UPDATE EXCLUSIVE` lock—does not block normal reads/writes), removes dead tuples and stale index entries, records freed intra-page space in the **Free Space Map (FSM)** for future writes, and updates the **Visibility Map (VM)**.
  - **Visibility Map (`all-visible` / `all-frozen`)**: Marking pages `all-visible` allows **Index-Only Scans** to skip heap fetches (`Heap Fetches: 0` in `EXPLAIN (ANALYZE, BUFFERS)`; see [explain_analyze.md](./explain_analyze.md)), and marking them `all-frozen` lets future `VACUUM` runs skip the page entirely.
  - Does **not** return disk space to the OS (except rarely truncating empty trailing pages).
- **`VACUUM FULL`**: Rewrites the entire table into a compact new file to reclaim OS disk space, but takes an **`ACCESS EXCLUSIVE` lock** (blocks all reads and writes) and temporarily needs ~2x table disk space (use `pg_repack` for online compaction).
- **Long-Running Snapshot Gotcha**: A single long-running query, `idle in transaction` session, prepared transaction, or stalled logical replication slot pins the global `xmin` horizon—preventing `VACUUM` from reclaiming **any** dead tuples created after that snapshot and causing severe bloat.

#### c. Transaction ID Wraparound & Freezing

- **32-Bit Modular Window**: PostgreSQL XIDs are 32-bit unsigned integers ($2^{32} \approx 4.29$ billion values) compared with modular arithmetic, yielding a usable horizon of ~**2 billion** ($2^{31}$) transactions in the past and future.
- **Freezing (`VACUUM FREEZE`)**: To prevent old committed tuples from wrapping into the "future" and becoming invisible, `VACUUM` freezes tuples older than `vacuum_freeze_min_age`. Since PostgreSQL 9.4, freezing sets the **`HEAP_XMIN_FROZEN`** flag (`HEAP_XMIN_COMMITTED | HEAP_XMIN_INVALID`) in `t_infomask` while preserving the original `t_xmin` (replacing pre-9.4 overwriting with `FrozenTransactionId = 2`).
- **Wraparound Safeguards**:
  - At **`autovacuum_freeze_max_age`** (default **200 million** XIDs), PostgreSQL forces an aggressive anti-wraparound autovacuum (runs even if `autovacuum = off`).
  - Approaching **2 billion** XIDs without freezing, PostgreSQL refuses new write commands to protect data integrity until a manual `VACUUM` completes.

```sql
-- 1. Check dead tuples and last autovacuum per table
SELECT relname, n_live_tup, n_dead_tup, last_autovacuum, n_tup_hot_upd
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC
LIMIT 10;

-- 2. Check table XID age (watch for approaching 200M / 2B wraparound limits)
SELECT relname, age(relfrozenxid) AS xid_age, pg_size_pretty(pg_total_relation_size(oid)) AS total_size
FROM pg_class
WHERE relkind = 'r'
ORDER BY xid_age DESC
LIMIT 10;

-- 3. Find sessions pinning the global xmin horizon (blocking VACUUM cleanup)
SELECT pid, state, backend_xmin, now() - xact_start AS xact_age, left(query, 80) AS query
FROM pg_stat_activity
WHERE backend_xmin IS NOT NULL
ORDER BY age(backend_xmin) DESC;
```

---

### 6. Architectural Trade-Offs & Real-World Case Studies

PostgreSQL's **append-only heap MVCC** contrasts sharply with **undo-log MVCC** (used by MySQL InnoDB and Oracle):

| Dimension                   | PostgreSQL (Heap Versioning)                                       | MySQL InnoDB (Undo Log + Clustered PK)                              |
| :-------------------------- | :----------------------------------------------------------------- | :------------------------------------------------------------------ |
| **Where Old Versions Live** | Inline inside 8 KB heap pages alongside live tuples                | Separate rollback segments (**undo logs**)                          |
| **Updates**                 | Append new tuple copy; mark old `t_xmax`                           | Mutate clustered PK row in place; copy previous image to undo log   |
| **Secondary Indexes**       | Point to physical `ctid` (updated on every non-HOT write)          | Point to logical primary key (untouched when non-PK columns change) |
| **Garbage Collection**      | `VACUUM` / autovacuum scans heap & indexes; needs XID freezing     | Background purge thread truncates undo logs                         |
| **Rollback Cost**           | $O(1)$ instant (abort bit in `pg_xact`; dead tuples cleaned later) | Must replay undo log entries to restore previous row state          |

- **Uber (2016 Migration from PostgreSQL to MySQL InnoDB)**:
  - **Secondary Index Write Amplification**: Non-HOT updates on heavily indexed tables forced every secondary index to write new `ctid` entries on disk.
  - **Buffer Pool Pressure**: Continuous full-tuple copies dirtied large volumes of `shared_buffers` pages, saturating disk write bandwidth.
  - **Why InnoDB Helped**: Secondary indexes store primary keys instead of physical disk offsets, isolating non-PK updates to the clustered index and undo log buffers.
- **Notion (Horizontal PostgreSQL Sharding)**:
  - Scaled PostgreSQL to hundreds of millions of users by sharding horizontally into dozens of physical PostgreSQL instances.
  - Keeping individual table sizes bounded ensured `autovacuum` workers kept pace with high write velocity without falling behind and triggering table bloat spikes.

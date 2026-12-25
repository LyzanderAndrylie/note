# PostgreSQL Multi-Version Concurrency Control (MVCC)

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Sep 12, 2026               |
| Last Updated  | Dec 25, 2026               |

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

![mvcc_tuple_and_snapshot.svg](./attachments/mvcc_tuple_and_snapshot.svg)

#### a. Key MVCC Tuple Header Fields (`HeapTupleHeaderData`)

| Header Field     | Size    | MVCC Purpose                                                                                                                                                                               |
| :--------------- | :------ | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`t_xmin`**     | 4 bytes | Transaction ID (`xid`) that **created/inserted** this tuple version.                                                                                                                       |
| **`t_xmax`**     | 4 bytes | Transaction ID that **deleted, updated, or row-locked** this tuple (`0` if alive; holds a `MultiXactId` when multiple transactions concurrently hold `FOR SHARE` / `FOR KEY SHARE` locks). |
| **`t_cid`**      | 4 bytes | Command ID (`cmin` / `cmax`) ordering statements within the same transaction (enables self-visibility and prevents a statement from seeing its own writes).                                |
| **`t_ctid`**     | 6 bytes | Physical `(page, offset)` pointer linking an old tuple forward to its newer version after an `UPDATE` (points to itself if latest).                                                        |
| **`t_infomask`** | 2 bytes | **Hint bits** caching commit/abort/lock/freeze states (`HEAP_XMIN_COMMITTED`, `HEAP_XMAX_LOCK_ONLY`, `HEAP_XMIN_FROZEN`) to avoid repeated Commit Log (`pg_xact`) lookups.                 |

> [!NOTE]
> **Read Queries Can Dirty Pages**: When rows are inserted (especially during a **bulk load** like `COPY ... FROM`, `INSERT ... SELECT`, or `pg_restore`), `HEAP_XMIN_COMMITTED` starts unset, and `COMMIT` only marks the transaction in `pg_xact` without revisiting the heap pages. The first `SELECT` that scans those pages caches the commit status by setting `t_infomask` hint bits—dirtying the 8 KB pages in `shared_buffers` and triggering disk writes (plus WAL if `wal_log_hints = on` or data checksums are enabled). Run `VACUUM` after a bulk load (or use `COPY ... FREEZE`) to set hint bits upfront.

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

For example, given the snapshot `102:108:102,105` (`xmin = 102`, `xmax = 108`, `xip_list = [102, 105]`), the range $[\text{xmin}, \text{xmax})$ is `{102, 103, 104, 105, 106, 107}`, and PostgreSQL partitions all transaction IDs into four buckets:

| Transaction IDs                                                                  | Status at Snapshot Time                                   | Visible to This Snapshot?                             |
| :------------------------------------------------------------------------------- | :-------------------------------------------------------- | :---------------------------------------------------- |
| `< 102` (below `xmin`)                                                           | Finished before snapshot                                  | Yes, if committed (No if aborted)                     |
| `{102, 105}` (in `xip_list`)                                                     | **Still running (in-flight)**                             | **No** — invisible even if they commit a moment later |
| `{103, 104, 106, 107}` ($[\text{xmin}, \text{xmax}) \setminus \text{xip\_list}$) | Started after `102`, **already finished** before snapshot | **Yes, if committed** (No if rolled back/aborted)     |
| `>= 108` (`>= xmax`)                                                             | Had not started yet                                       | **No** — unconditionally invisible                    |

---

### 3. Tuple Visibility Rules (`HeapTupleSatisfiesMVCC`)

During a heap scan, PostgreSQL decides whether a tuple version is **visible** to your snapshot using a simple two-part rule: **it must have been born before the snapshot**, and **it must not have been deleted/replaced before the snapshot** (its lifespan crosses the snapshot line).

![mvcc_tuple_visibility.svg](./attachments/mvcc_tuple_visibility.svg)

Three edge cases refine those two checks:

- **Your own uncommitted changes (`cmin`/`cmax`)**: A transaction sees rows inserted by its own **earlier** statements (`cmin < curcid`) and hides rows deleted by its own earlier statements (`cmax < curcid`), while ignoring rows created by the _currently running_ statement (preventing an `UPDATE` from re-scanning tuples it just wrote — **Halloween protection**).
- **Row locks reuse `t_xmax` (no in-memory lock table)**: To avoid per-row lock memory overhead and lock escalation, `SELECT ... FOR UPDATE` / `FOR SHARE` stores the locker's XID directly in `t_xmax` and sets `HEAP_XMAX_LOCK_ONLY` in `t_infomask`. Concurrent writers block on `t_xmax`, while readers ignore `HEAP_XMAX_LOCK_ONLY` (and `HEAP_XMAX_INVALID` from aborted deletes) just like `xmax = 0`, keeping the row visible.
- **Frozen fast-path (`HEAP_XMIN_FROZEN`)**: Old tuples frozen by `VACUUM` skip `pg_xact` commit-log lookups and automatically pass the "born before snapshot" check for every snapshot.

---

### 4. PostgreSQL Isolation Levels

PostgreSQL controls **when snapshots are refreshed** and **how concurrent write conflicts are resolved** via four SQL isolation levels.

> [!IMPORTANT]
> **PostgreSQL Default Is `READ COMMITTED`**: Introductory MVCC articles often claim "a snapshot is taken once at transaction start." That describes **`REPEATABLE READ`**, not PostgreSQL's default. Under PostgreSQL's default **`READ COMMITTED`**, a fresh snapshot is built for **every individual SQL statement**.

| Isolation Level                | Snapshot Built At   | Concurrent Write Behavior                               | Dirty Read | Non-Repeatable Read | Phantom Read        | Lost Update (Multi-Stmt) | Serialization Anomaly (Write Skew)\* |
| :----------------------------- | :------------------ | :------------------------------------------------------ | :--------- | :------------------ | :------------------ | :----------------------- | :----------------------------------- |
| **Read Uncommitted**           | **Each statement**  | Silently mapped to `READ COMMITTED`                     | Prevented  | Allowed             | Allowed             | Allowed                  | Allowed                              |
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

#### a. Concurrency Anomalies

##### 1. Dirty Read _(Prevented at all levels in PostgreSQL)_

A transaction reads another transaction's **uncommitted** write, which is later rolled back.

```mermaid
sequenceDiagram
    autonumber
    participant T1 as Transaction 1
    participant DB as Database (Row id = 1)
    participant T2 as Transaction 2

    Note over DB: balance = 100
    T1->>DB: UPDATE accounts SET balance = 200 WHERE id = 1
    Note over DB: Uncommitted write (balance = 200)
    T2->>DB: SELECT balance FROM accounts WHERE id = 1
    DB-->>T2: 200 (reads T1's uncommitted value)
    T1->>DB: ROLLBACK
    Note over DB: Reverted to balance = 100 — T2 acted on data that never existed!
```

##### 2. Non-Repeatable Read _(Prevented in Repeatable Read & Serializable)_

Re-reading the **same row** within one transaction returns a different value after a concurrent transaction commits an `UPDATE` or `DELETE`.

```mermaid
sequenceDiagram
    autonumber
    participant T1 as Transaction 1
    participant DB as Database (Row id = 1)
    participant T2 as Transaction 2

    Note over DB: balance = 100
    T1->>DB: SELECT balance FROM accounts WHERE id = 1
    DB-->>T1: 100
    T2->>DB: UPDATE accounts SET balance = 200 WHERE id = 1
    T2->>DB: COMMIT
    T1->>DB: SELECT balance FROM accounts WHERE id = 1
    DB-->>T1: 200 (same row changed mid-transaction!)
    T1->>DB: COMMIT
```

##### 3. Phantom Read _(Prevented in Repeatable Read & Serializable in PostgreSQL)_

Re-running the **same range/predicate query** returns a different set of rows after a concurrent transaction commits an `INSERT` or `DELETE` matching that predicate.

```mermaid
sequenceDiagram
    autonumber
    participant T1 as Transaction 1
    participant DB as Database (accounts)
    participant T2 as Transaction 2

    Note over DB: 1 row matches balance > 100
    T1->>DB: SELECT count(*) FROM accounts WHERE balance > 100
    DB-->>T1: 1
    T2->>DB: INSERT INTO accounts VALUES (2, 300)
    T2->>DB: COMMIT
    T1->>DB: SELECT count(*) FROM accounts WHERE balance > 100
    DB-->>T1: 2 (new "phantom" row appeared mid-transaction!)
    T1->>DB: COMMIT
```

##### 4. Lost Update (Multi-Statement) _(Prevented in Repeatable Read & Serializable)_

Two transactions read the **same row**, compute new values independently in application code, and overwrite each other so the first commit's change vanishes.

```mermaid
sequenceDiagram
    autonumber
    participant T1 as Transaction 1
    participant DB as Database (Row id = 1)
    participant T2 as Transaction 2

    Note over DB: balance = 100
    T1->>DB: SELECT balance FROM accounts WHERE id = 1
    DB-->>T1: 100
    T2->>DB: SELECT balance FROM accounts WHERE id = 1
    DB-->>T2: 100
    T1->>DB: UPDATE accounts SET balance = 150 WHERE id = 1
    T1->>DB: COMMIT
    T2->>DB: UPDATE accounts SET balance = 130 WHERE id = 1
    T2->>DB: COMMIT
    Note over DB: Final balance = 130 (expected 180 — T1's +50 update was lost!)
```

##### 5. Serialization Anomaly (Write Skew) _(Prevented only in Serializable / SSI)_

Two transactions read an **overlapping set of rows** to validate a shared invariant, then commit updates to **disjoint rows** — bypassing row-level conflict checks and breaking the global invariant.

```mermaid
sequenceDiagram
    autonumber
    participant T1 as Transaction 1 (Alice)
    participant DB as Database (on_call)
    participant T2 as Transaction 2 (Bob)

    Note over DB: Invariant: >= 1 doctor on call (Alice = true, Bob = true)
    T1->>DB: SELECT count(*) FROM on_call WHERE active = true
    DB-->>T1: 2 (safe to leave)
    T2->>DB: SELECT count(*) FROM on_call WHERE active = true
    DB-->>T2: 2 (safe to leave)
    T1->>DB: UPDATE on_call SET active = false WHERE doctor = 'Alice'
    T2->>DB: UPDATE on_call SET active = false WHERE doctor = 'Bob'
    T1->>DB: COMMIT
    T2->>DB: COMMIT
    Note over DB: Both committed disjoint rows — 0 doctors on call (invariant broken!)
```

##### 6. Read-Only Transaction Anomaly _(Prevented only in Serializable / SSI)_

Even when two write transactions (`T1`, `T2`) are serializable on their own, adding a **pure read-only transaction (`T3`)** under Snapshot Isolation (`REPEATABLE READ`) can observe a state impossible in **any** serial execution order (Fekete et al., 2004).

```mermaid
sequenceDiagram
    autonumber
    participant T1 as T1 (Deposit)
    participant DB as Database (2 rows: checking, savings)
    participant T2 as T2 (Withdraw)
    participant T3 as T3 (Read-Only Audit)

    Note over DB: Two separate rows: checking = 0, savings = 0 (1 USD overdraft fee if total < 0)
    T2->>DB: SELECT type, balance FROM accounts
    DB-->>T2: checking = 0, savings = 0 (withdrawing 11 USD triggers 1 USD fee: 0 - 11 - 1 = -12)
    T2->>DB: UPDATE accounts SET balance = -12 WHERE type = 'checking'
    Note over T2: Locks 'checking' row only — has NOT committed yet
    T1->>DB: UPDATE accounts SET balance = balance + 20 WHERE type = 'savings'
    T1->>DB: COMMIT
    Note over DB: 'savings' = 20 committed (disjoint row, no block) — T2 still in-flight
    T3->>DB: SELECT type, balance FROM accounts
    DB-->>T3: checking = 0, savings = 20 (sees T1, misses T2)
    T3->>DB: COMMIT
    T2->>DB: COMMIT
    Note over DB: Impossible cycle: T2 < T1 (fee charged) < T3 (saw T1) < T2 (missed T2)!
```

- **Why no serial order exists**: Because `T2` charged an overdraft fee, `T2` must have run before `T1`'s deposit (`T2 < T1`); because `T3` saw `T1`'s deposit, `T1 < T3`; and because `T3` missed `T2`'s withdrawal, `T3 < T2` — forming the impossible cycle `T2 < T1 < T3 < T2`.
- **How PostgreSQL prevents it**: `SERIALIZABLE` (SSI) detects the consecutive $rw$-edges ($T_3 \xrightarrow{rw} T_2 \xrightarrow{rw} T_1$) and aborts with `40001`. Using `SERIALIZABLE READ ONLY DEFERRABLE` avoids aborts by waiting briefly for in-flight writers like `T2` to finish before taking `T3`'s snapshot.

#### b. Read Committed (Default) & `EvalPlanQual` (EPQ)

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

#### c. Repeatable Read ("First Committer Wins")

- **Snapshot Timing**: Snapshot is created at the **first non-transaction-control statement** (`SELECT`, `INSERT`, `UPDATE`, `DELETE`—not `BEGIN`) and stays frozen until transaction end.
- **Stronger Than ANSI SQL**: Prevents Dirty Reads, Non-Repeatable Reads, **Phantom Reads** (predicate scans walk the frozen snapshot), and Lost Updates.
- **First-Committer-Wins**: If T2 attempts to `UPDATE`, `DELETE`, or `SELECT ... FOR UPDATE` a row concurrently modified and committed by T1 after T2's snapshot, T2 blocks until T1 finishes and then immediately aborts on commit:

```text
ERROR: could not serialize access due to concurrent update (SQLSTATE 40001)
```

- **PostgreSQL vs. MySQL (InnoDB) Repeatable Read**:
  - **MySQL InnoDB**: Plain `SELECT` uses a snapshot ("consistent read"), while `UPDATE`/`DELETE`/`SELECT ... FOR UPDATE` use the latest committed row on disk ("current read"), which can silently overwrite concurrent updates unless locked upfront.
  - **PostgreSQL**: Strictly forbids modifying a tuple newer than the transaction's snapshot, aborting the follower with `40001` and eliminating lost updates.
- **Limits**:
  - **Write Skew & Read-Only Anomalies**: First-Committer-Wins only catches conflicts on the **same row**. Updates to **different rows** can still break cross-row rules (see sections 4a.5–4a.6). Use `SERIALIZABLE` or explicit locks (`SELECT ... FOR UPDATE`; see [lock.md](./lock.md)) to prevent them.
  - **Unique Index Checks (`SQLSTATE 23505`)**: `UNIQUE` and `PRIMARY KEY` constraints always check the latest committed data, not the frozen snapshot. An `INSERT` can fail with `23505` (duplicate key) even if a `SELECT` in the same transaction cannot see the row that another transaction just committed. (`ON CONFLICT DO NOTHING` skips it; `ON CONFLICT DO UPDATE` fails with `40001`.)
  - **Application Retries Required (`SQLSTATE 40001`)**: Unlike Read Committed, PostgreSQL does not auto-retry conflicting updates. On `40001`, the app must `ROLLBACK` and re-run the whole transaction from `BEGIN`.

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

#### d. Serializable (SSI — Serializable Snapshot Isolation)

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
    Note over T2: T2 aborts! Bob stays on call — invariant preserved.
```

#### e. Read Uncommitted

- **Not Implemented**: Executing `SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED` is syntactically accepted per ANSI SQL but silently mapped to **`READ COMMITTED`**.
- **Architectural Reason**: Tuple visibility strictly checks `t_xmin` against `pg_xact` commit status; uncommitted versions from other transactions are physically invisible to readers, making dirty reads impossible.

#### f. Concurrent Unique Index `INSERT`s (Dirty Snapshots & `transactionid` Waits)

Although normal MVCC snapshots hide uncommitted rows from `SELECT`, **`PRIMARY KEY` and `UNIQUE` index checks deliberately use a dirty snapshot (`SnapshotDirty`)** so concurrent `INSERT`s can detect each other's uncommitted keys across all isolation levels:

- **Single Duplicate Key (`evt_1`) — `transactionid` Blocking**:
  - Every write transaction holds an `ExclusiveLock` on its own `transactionid` until `COMMIT` or `ROLLBACK`.
  - When `T1` inserts `evt_1` (uncommitted) and `T2` concurrently inserts `evt_1`, `T2`'s B-Tree uniqueness check sees `T1`'s index entry pointing to an in-progress `t_xmin`. Instead of failing immediately (since `T1` could still roll back), **`T2` blocks** waiting for a `ShareLock` on `T1`'s `transactionid`.
  - **If `T1` commits**:
    - Plain `INSERT`: `T2` fails with `SQLSTATE 23505` (`duplicate key value violates unique constraint`); `T2`'s already-written heap tuple becomes a dead tuple for `VACUUM`.
    - `INSERT ... ON CONFLICT DO NOTHING`: PostgreSQL uses **speculative insertion** (briefly synchronizing on `T1`'s speculative token if needed, then `T1`'s `transactionid`), cleanly aborts `T2`'s speculative tuple, and returns **`0 rows affected`** without aborting the transaction.
    - `INSERT ... ON CONFLICT DO UPDATE`: Under `READ COMMITTED`, `T2` updates `T1`'s newly committed row (via EPQ); under `REPEATABLE READ` / `SERIALIZABLE`, `T2` aborts with `SQLSTATE 40001`.
  - **If `T1` rolls back**: `T2` wakes up, completes its insert (**`1 row affected`**), and continues. (If `T3` was also waiting on `T1`, `T2` and `T3` race for the key—one wins and the other blocks on the new winner's `transactionid`.)
- **Same Two Rows (`evt_1`, `evt_2`) — Multi-Row Deadlock Risk**:
  - PostgreSQL inserts rows **one by one in statement / `VALUES` order**, even within a single multi-row `INSERT INTO ... VALUES (...), (...)`.
  - **Same Order** (`T1` and `T2` both insert `evt_1` then `evt_2`): `T2` blocks on `evt_1` until `T1` commits, then fails on `evt_1` (`23505`) or skips both (`0 rows affected` with `ON CONFLICT DO NOTHING`)—no deadlock.
  - **Opposite Order** (`T1` inserts `evt_1` then `evt_2`; `T2` inserts `evt_2` then `evt_1`): `T1` blocks on `T2`'s `transactionid` for `evt_2` while `T2` blocks on `T1`'s `transactionid` for `evt_1`—triggering **`SQLSTATE 40P01` (`deadlock detected`)** after `deadlock_timeout` (default **1 s**), **even with `ON CONFLICT DO NOTHING`**.
  - **Prevention**: Sort multi-row insert batches deterministically by the unique key before executing `INSERT` (same deterministic-ordering rule as [lock.md](./lock.md)).

```sql
-- Safe batch insert: deterministic key order prevents opposite-order deadlocks
INSERT INTO processed_messages (message_id)
VALUES ('evt_1'), ('evt_2')
ON CONFLICT (message_id) DO NOTHING;
```

##### Interaction

```mermaid
sequenceDiagram
    autonumber
    participant T1 as Transaction 1
    participant DB as PostgreSQL (Unique Index)
    participant T2 as Transaction 2

    Note over T1,T2: Case 1 — Same Key (evt_1): transactionid Wait
    T1->>DB: INSERT (evt_1) — writes heap tuple (xmin = T1) and index entry
    T2->>DB: INSERT (evt_1) ON CONFLICT DO NOTHING
    Note over DB,T2: Dirty snapshot sees T1 uncommitted entry — T2 blocks on T1 transactionid
    alt T1 Commits
        T1->>DB: COMMIT
        DB-->>T2: Unblocks — conflict confirmed (0 rows affected, or SQLSTATE 23505 for plain INSERT)
    else T1 Rolls Back
        T1->>DB: ROLLBACK
        DB-->>T2: Unblocks — T2 acquires key (1 row affected)
    end

    Note over T1,T2: Case 2 — Same Two Keys in Opposite Order: Deadlock
    T1->>DB: INSERT (evt_1) — uncommitted, holds T1 transactionid
    T2->>DB: INSERT (evt_2) — uncommitted, holds T2 transactionid
    T1->>DB: INSERT (evt_2) — blocks waiting on T2 transactionid
    T2->>DB: INSERT (evt_1) — blocks waiting on T1 transactionid
    DB-->>T2: ERROR 40P01: deadlock detected (aborts one tx after deadlock_timeout)
```

---

### 5. MVCC Costs: Bloat, HOT Updates, `VACUUM` & XID Wraparound

Because updates append full row copies instead of mutating in place, MVCC trades reader-writer concurrency for storage bloat, secondary index write amplification, and background garbage collection.

![mvcc_hot_vs_vacuum.svg](./attachments/mvcc_hot_vs_vacuum.svg)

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
| **Secondary Index Reads**   | Single lookup: index → direct heap `ctid` fetch                    | Double B-Tree lookup: secondary index → PK → clustered PK B-Tree    |
| **Garbage Collection**      | `VACUUM` / autovacuum scans heap & indexes; needs XID freezing     | Background purge thread truncates undo logs                         |
| **Rollback Cost**           | $O(1)$ instant (abort bit in `pg_xact`; dead tuples cleaned later) | Must replay undo log entries to restore previous row state          |

- **`INSERT`-Heavy vs. `UPDATE`-Heavy**: PostgreSQL handles append-only / `INSERT`-heavy workloads well—even outperforming InnoDB on random-PK (e.g., UUID) inserts, which trigger clustered B-Tree page splits in InnoDB. PostgreSQL's worst case is specifically **`UPDATE`-heavy workloads on wide, heavily indexed tables** where non-HOT updates cannot be avoided.
- **Uber (2016 Migration from PostgreSQL to MySQL InnoDB)**:
  - **Secondary Index Write Amplification**: Frequent non-HOT `UPDATE`s on heavily indexed tables forced every secondary index to write new `ctid` entries on disk—even for indexes whose columns did not change.
  - **Buffer Pool Pressure**: Continuous full-tuple copies dirtied large volumes of `shared_buffers` pages, saturating disk write bandwidth and WAL replication.
  - **Why InnoDB Helped**: Secondary indexes store primary keys instead of physical disk offsets, isolating non-PK updates to the clustered index and undo log buffers.
  - **Modern PostgreSQL Context**: Uber ran PostgreSQL 9.2 in 2016; B-Tree deduplication (PG 13) and bottom-up index deletion (PG 14) significantly reduced non-HOT index bloat, though the underlying `ctid` vs. clustered-PK trade-off remains.
- **Notion (Horizontal PostgreSQL Sharding)**:
  - Scaled PostgreSQL to hundreds of millions of users by sharding horizontally into dozens of physical PostgreSQL instances.
  - Keeping individual table sizes bounded ensured `autovacuum` workers kept pace with high write velocity without falling behind and triggering table bloat spikes.

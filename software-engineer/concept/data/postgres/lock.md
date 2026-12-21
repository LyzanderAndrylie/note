# PostgreSQL Concurrency Control: Optimistic vs. Pessimistic Locking

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Sep 24, 2026               |
| Last Updated  | Dec 21, 2026               |

## References

- [PostgreSQL Official Documentation: Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html): Table-level locks, row-level lock modes, conflict matrix, and deadlock detection
- [PostgreSQL Official Documentation: Chapter 13. Concurrency Control](https://www.postgresql.org/docs/current/mvcc.html): MVCC visibility semantics, isolation levels, and concurrent write behavior
- [PostgreSQL Official Documentation: `SELECT` Locking Clause](https://www.postgresql.org/docs/current/sql-select.html#SQL-FOR-UPDATE-SHARE): `FOR UPDATE`, `FOR NO KEY UPDATE`, `FOR SHARE`, `FOR KEY SHARE`, `NOWAIT`, and `SKIP LOCKED`
- [mvcc.md](./mvcc.md): MVCC tuple headers (`xmin`/`xmax`), `EvalPlanQual`, and isolation levels (`Read Committed`, `Repeatable Read`, `Serializable`)
- [connection_pool.md](./connection_pool.md): Process-per-connection overhead and how long-held locks cause connection pool exhaustion
- [outbox.md](../../distributed-systems/outbox.md): Concurrent outbox polling using `FOR UPDATE SKIP LOCKED`
- [dbos.md](../../../lib/go/dbos.md): Durable workflow queues powered by PostgreSQL `FOR UPDATE SKIP LOCKED`

## Description

PostgreSQL's MVCC ensures readers never block writers and writers never block readers, but it does not automatically prevent application-level **write-write conflicts** across multi-statement read-modify-write workflows. Applications prevent race conditions, data corruption, and lost updates by choosing between **Optimistic Locking** (version validation at write time) and **Pessimistic Locking** (explicit row locks acquired upfront).

## Concepts

### 1. The Lost Update Anomaly: Why MVCC Alone Is Not Enough

Under PostgreSQL's default `Read Committed` isolation, `EvalPlanQual` only protects single-statement atomic updates (`SET balance = balance - 500`); it does **not** protect multi-statement read-modify-write flows (`SELECT` → compute in app memory → `UPDATE`; see [mvcc.md](./mvcc.md)).

- **Setup**: Account `#1` starts with `balance = 1000`. User A attempts to withdraw `500` while User B concurrently attempts to withdraw `700`.
- **Failure Mode**: Both transactions read `balance = 1000`, compute new balances locally (`500` and `300`), and issue blind `UPDATE` statements.
- **Outcome**: User B's write silently overwrites User A's deduction, leaving `balance = 300` and losing `500` in funds.

#### Interaction

```mermaid
sequenceDiagram
    autonumber
    actor A as User A
    actor B as User B
    participant DB as PostgreSQL (Account #1: Balance = 1000)

    A->>DB: SELECT balance FROM accounts WHERE id = 1
    DB-->>A: balance = 1000
    B->>DB: SELECT balance FROM accounts WHERE id = 1
    DB-->>B: balance = 1000

    Note over A: Calculates 1000 - 500 = 500
    Note over B: Calculates 1000 - 700 = 300

    A->>DB: UPDATE accounts SET balance = 500 WHERE id = 1
    Note over DB: Balance set to 500

    B->>DB: UPDATE accounts SET balance = 300 WHERE id = 1
    Note over DB: Balance set to 300 (Overwrites User A)

    Note over DB: Final Balance = 300 (User A's 500 deduction is LOST)
```

---

### 2. Optimistic Locking: Version Checks Without Read Locks (Low Contention)

Optimistic locking assumes conflicts are rare: transactions read without acquiring locks, track a `version` counter (or `updated_at` timestamp), and reject stale writes at `UPDATE` time so the application can reload and retry.

- **Execution Flow**:
  1. **Read**: Fetch the row and its current `version` (e.g., `version = 1`) with no database lock.
  2. **Compute**: Run business logic in application memory.
  3. **Validate & Update**: Execute an `UPDATE` gated by `WHERE id = 1 AND version = 1`, incrementing `version = version + 1`.
  4. **Check Affected Rows**: `rows_affected == 1` means the update succeeded; `rows_affected == 0` means a concurrent update won—roll back, refetch the latest version, and retry.
- **Trade-Offs**:
  - **Pros**: High throughput and scalability (no locks held during processing or external I/O); avoids read-phase lock waits and deadlocks across think time; ideal for distributed, stateless systems and multi-minute user think time (e.g., web forms).
  - **Cons**: High abort/retry churn under heavy write contention wastes CPU and database bandwidth; requires application retry handlers with exponential backoff and jitter. (Multi-row `UPDATE` transactions still acquire row locks during write execution and need consistent row ordering.)

```sql
-- Step 1: Read data and version (no lock held)
SELECT id, balance, version
FROM accounts
WHERE id = 1;
-- Output: id = 1, balance = 1000, version = 1

-- Step 2: Application computes new_balance = 1000 - 500 = 500

-- Step 3: Conditional update
UPDATE accounts
SET balance = 500,
    version = version + 1
WHERE id = 1
  AND version = 1;

-- Step 4: Inspect rows_affected in the application driver
-- rows_affected == 1 -> Success
-- rows_affected == 0 -> Raise OptimisticLockException -> Refetch & Retry
```

> [!TIP]
> **Prefer an explicit version column over internal `xmin`**: Using `version INT NOT NULL DEFAULT 1` (or `updated_at TIMESTAMPTZ`) is strongly preferred over `WHERE id = 1 AND xmin = :read_xmin`. Although PostgreSQL 9.4+ freezes tuples via `HEAP_XMIN_FROZEN` hint bits without overwriting `xmin`, `VACUUM FULL` or `CLUSTER` rewrites tuples with a new `xmin`, `xmin` is a non-indexable 32-bit wrapping transaction ID, and any background or trigger update changes it—risking false conflict rejections.

#### Interaction

```mermaid
sequenceDiagram
    autonumber
    actor A as User A
    actor B as User B
    participant DB as PostgreSQL (Balance = 1000, Version = 1)

    A->>DB: SELECT balance, version FROM accounts WHERE id = 1
    DB-->>A: balance = 1000, version = 1
    B->>DB: SELECT balance, version FROM accounts WHERE id = 1
    DB-->>B: balance = 1000, version = 1

    Note over A: Deduct 500 -> 500 (Version 1 -> 2)
    A->>DB: UPDATE accounts SET balance = 500, version = 2 WHERE id = 1 AND version = 1
    DB-->>A: Rows affected: 1 (Success)
    Note over DB: Balance = 500, Version = 2

    Note over B: Deduct 700 -> 300 (Version 1 -> 2)
    B->>DB: UPDATE accounts SET balance = 300, version = 2 WHERE id = 1 AND version = 1
    DB-->>B: Rows affected: 0 (Version mismatch)

    Note over B: Conflict detected -> Rollback & Retry
    B->>DB: SELECT balance, version FROM accounts WHERE id = 1
    DB-->>B: balance = 500, version = 2
    Note over B: Re-evaluate: Balance (500) < Withdrawal (700)<br/>Reject with "Insufficient Funds"
```

---

### 3. Pessimistic Locking: Upfront Row Locks (High Contention)

Pessimistic locking assumes conflicts are likely: a transaction explicitly locks target rows upfront with `SELECT ... FOR UPDATE`, forcing competing writers to queue until the lock holder finishes (`COMMIT` or `ROLLBACK`).

- **Execution Flow**:
  1. **Begin Transaction**: Open an explicit transaction (`BEGIN`).
  2. **Acquire Lock**: Fetch rows with `SELECT ... FOR UPDATE` to place an exclusive row-level lock on each matched tuple.
  3. **Queue Contenders**: Concurrent transactions attempting `SELECT ... FOR UPDATE`, `UPDATE`, or `DELETE` on the same row block until the lock is released.
  4. **Mutate & Release**: Update the row and `COMMIT` (or `ROLLBACK`), automatically releasing the lock to the next queued waiter.
- **Isolation Interaction**: Under `Read Committed`, a blocked `SELECT ... FOR UPDATE` unblocks after the holder commits and re-reads the newly committed row version. Under `Repeatable Read` or `Serializable`, it aborts with `SQLSTATE 40001` (`could not serialize access due to concurrent update`; see [mvcc.md](./mvcc.md)).
- **Trade-Offs**:
  - **Pros**: Guarantees serial same-row consistency without lost updates; avoids wasted rollback/retry computation under heavy contention; simpler application logic with no version-retry loop.
  - **Cons**: Serializes concurrent requests (higher latency, lower throughput); long waits pin pooled database connections and risk pool exhaustion (see [connection_pool.md](./connection_pool.md)); introduces deadlock risk across multi-row transactions.

```sql
-- Session A
BEGIN;

-- Acquires an exclusive row-level lock on id = 1
SELECT balance
FROM accounts
WHERE id = 1
FOR UPDATE;
-- Output: balance = 1000

UPDATE accounts
SET balance = balance - 500
WHERE id = 1;

COMMIT; -- Releases lock on id = 1
```

```sql
-- Session B (running concurrently)
BEGIN;

-- Blocks until Session A commits or rolls back
SELECT balance
FROM accounts
WHERE id = 1
FOR UPDATE;
-- After Session A commits, unblocks and returns: balance = 500

-- Application checks balance (500) < withdrawal (700) and rejects overdraft
ROLLBACK; -- Releases lock without modifying the row
```

#### Interaction

```mermaid
sequenceDiagram
    autonumber
    actor A as User A
    actor B as User B
    participant DB as PostgreSQL (Account #1: Balance = 1000)

    A->>DB: BEGIN
    A->>DB: SELECT balance FROM accounts WHERE id = 1 FOR UPDATE
    Note over DB: Row #1 locked by User A
    DB-->>A: balance = 1000

    B->>DB: BEGIN
    B->>DB: SELECT balance FROM accounts WHERE id = 1 FOR UPDATE
    Note over DB: Row #1 already locked — User B blocks and waits

    Note over A: Deducts 500 (1000 - 500 = 500)
    A->>DB: UPDATE accounts SET balance = 500 WHERE id = 1
    A->>DB: COMMIT
    Note over DB: Balance = 500 — lock released

    Note over DB: User B unblocks and acquires lock
    DB-->>B: balance = 500 (latest committed value)

    Note over B: Evaluates 500 < 700 (Insufficient funds)
    B->>DB: ROLLBACK
    Note over DB: Lock released — Final Balance = 500
```

#### a. Non-Blocking Modifiers (`NOWAIT`, `SKIP LOCKED`) & `lock_timeout`

Waiting indefinitely for row locks can starve application connection pools. PostgreSQL provides two locking-clause modifiers plus a wait-time ceiling:

- **`NOWAIT`**: Fails immediately if any target row is locked instead of waiting (`SQLSTATE 55P03`).
- **`SKIP LOCKED`**: Silently skips already-locked rows and locks only unlocked rows—the standard pattern for non-blocking job queues, background worker pools, and transactional outbox relays (see [outbox.md](../../distributed-systems/outbox.md) and [dbos.md](../../../lib/go/dbos.md)).
- **`lock_timeout`**: Caps how long a transaction waits to acquire a lock (e.g., `SET LOCAL lock_timeout = '2s'`) before aborting with `SQLSTATE 55P03`, useful when brief waits are acceptable but unbounded queuing is not.

```sql
-- 1. Fail immediately if the row is locked
SELECT *
FROM accounts
WHERE id = 1
FOR UPDATE NOWAIT;
-- ERROR: could not obtain lock on row in relation "accounts" (SQLSTATE 55P03)

-- 2. Claim the next available job without blocking concurrent workers
SELECT *
FROM task_queue
WHERE status = 'PENDING'
ORDER BY id
LIMIT 1
FOR UPDATE SKIP LOCKED;

-- 3. Bound wait time inside a transaction
BEGIN;
SET LOCAL lock_timeout = '2s';
SELECT * FROM accounts WHERE id = 1 FOR UPDATE;
COMMIT;
```

#### b. Deadlock Risk & Deterministic Lock Ordering

Holding locks across multiple statements can create circular wait dependencies (**deadlocks**) when Transaction 1 locks Row A and waits for Row B while Transaction 2 locks Row B and waits for Row A.

- **Detection & Abort**: PostgreSQL checks for wait cycles after `deadlock_timeout` (default **1 second**) and aborts one transaction with `SQLSTATE 40P01` so the other can proceed:

```text
ERROR: deadlock detected
DETAIL: Process 12345 waits for ExclusiveLock on tuple...
```

> [!IMPORTANT]
> **Deadlock Prevention Rule**: Acquire locks in a **consistent, deterministic order** across all transactions (e.g., sort target IDs ascending before locking: `SELECT * FROM accounts WHERE id IN (1, 2) ORDER BY id FOR UPDATE`).

- **Sequential Locking (`LockRows`)**: PostgreSQL acquires row locks **one by one**, not all at once atomically. In the query plan, the `LockRows` executor node sits above `Sort` (or `Index Scan`) and pulls tuples one at a time in `ORDER BY id` order:

```text
LockRows
  -> Index Scan / Sort (ORDER BY id)
       -> Filter: id IN (1, 2)
```

1. Fetches row `id = 1` and acquires its row lock (blocking if another transaction holds it).
2. Fetches row `id = 2` and acquires its row lock (while still holding the lock on `id = 1`).
3. Holds both locks until `COMMIT` or `ROLLBACK`.

- **Immutable Sort Key**: Always `ORDER BY` an immutable column (such as primary key `id`). Because `Sort` runs before `LockRows`, sorting by a mutable column (e.g., `balance`) can still race if another transaction updates it before `LockRows` reaches that row.

![postgres_deadlock_and_ordering.svg](./attachments/postgres_deadlock_and_ordering.svg)

---

### 4. PostgreSQL Row-Level Lock Modes & Conflict Matrix

PostgreSQL provides four row-level lock strengths so non-conflicting operations (such as foreign-key checks and non-key column updates) do not block each other. None of these modes block plain `SELECT` queries.

![postgres_row_lock_matrix.svg](./attachments/postgres_row_lock_matrix.svg)

| Lock Mode               | SQL Clause                     | Blocks Concurrent Writes (`UPDATE`/`DELETE`)                      | Conflicts With Row Lock Modes                                                  | Self-Compatible | Allows Plain `SELECT` | Common Use Case                                                                   |
| :---------------------- | :----------------------------- | :---------------------------------------------------------------- | :----------------------------------------------------------------------------- | :-------------: | :-------------------: | :-------------------------------------------------------------------------------- |
| **`FOR UPDATE`**        | `SELECT ... FOR UPDATE`        | All `UPDATE` and `DELETE`                                         | `FOR UPDATE`, `FOR NO KEY UPDATE`, `FOR SHARE`, `FOR KEY SHARE`                |       No        |          Yes          | Strict mutual exclusion before updating key columns or deleting rows.             |
| **`FOR NO KEY UPDATE`** | `SELECT ... FOR NO KEY UPDATE` | All `UPDATE` and `DELETE`                                         | `FOR UPDATE`, `FOR NO KEY UPDATE`, `FOR SHARE` _(allows `FOR KEY SHARE`)_      |       No        |          Yes          | Updating non-key columns without blocking foreign-key checks on child inserts.    |
| **`FOR SHARE`**         | `SELECT ... FOR SHARE`         | All `UPDATE` and `DELETE`                                         | `FOR UPDATE`, `FOR NO KEY UPDATE`                                              |       Yes       |          Yes          | Ensuring rows are not modified or deleted while multiple readers share-lock them. |
| **`FOR KEY SHARE`**     | `SELECT ... FOR KEY SHARE`     | `DELETE` and key-column `UPDATE` only _(allows non-key `UPDATE`)_ | `FOR UPDATE` only _(allows `FOR NO KEY UPDATE`, `FOR SHARE`, `FOR KEY SHARE`)_ |       Yes       |          Yes          | Foreign-key enforcement (acquired automatically on referenced parent rows).       |

---

### 5. Choosing a Concurrency Strategy

Match the locking strategy to write contention, transaction duration, and workload shape:

| Scenario                                                                  | Optimistic Locking          | Pessimistic Locking        | Recommended Approach                                                                       |
| :------------------------------------------------------------------------ | :-------------------------- | :------------------------- | :----------------------------------------------------------------------------------------- |
| **Low Contention** _(rare concurrent updates)_                            | Better performance          | Unnecessary overhead       | **Optimistic**: Avoids lock management and queue overhead.                                 |
| **High Contention** _(frequent updates to same row, e.g., flash sales)_   | High conflict & retry churn | Better consistency         | **Pessimistic**: Serializes contenders cleanly without wasted rollbacks.                   |
| **Long Transactions / Human Think Time** _(e.g., multi-step web forms)_   | Recommended                 | Never hold locks open      | **Optimistic**: Prevents holding DB connections hostage and starving the pool.             |
| **Short, High-Speed Transactions** _(e.g., financial ledgers, transfers)_ | Viable with retries         | Recommended                | **Pessimistic**: Guarantees serial execution without retry-loop complexity.                |
| **Task / Job Queue Worker Pools**                                         | Inefficient (retry storms)  | Optimal with `SKIP LOCKED` | **Pessimistic (`SKIP LOCKED`)**: Non-blocking worker scaling without duplicate processing. |

> [!IMPORTANT]
>
> - **Never hold pessimistic locks across network I/O or user think time**: Keep transactions as short as possible to avoid connection pool starvation.
> - **Use `FOR UPDATE SKIP LOCKED` for queue consumers**: Enables non-blocking consumer scaling without lock contention or duplicate task processing.
> - **Enforce deterministic lock order & wait bounds**: Sort multi-row lock targets consistently (`ORDER BY id`) and pair pessimistic waits with `NOWAIT` or `lock_timeout`.

#### Interaction

```mermaid
flowchart TD
    Start["Choose Concurrency Strategy"] --> IO{"Spans user think time or external I/O?"}

    IO -->|"Yes"| Opt["Optimistic Locking<br/>(version / updated_at column)"]
    IO -->|"No (Short DB transaction)"| Queue{"Job queue / worker pool?"}

    Queue -->|"Yes"| SkipLocked["Pessimistic: FOR UPDATE SKIP LOCKED"]
    Queue -->|"No"| Contention{"High write contention on same row?"}

    Contention -->|"No (Low)"| Opt
    Contention -->|"Yes (High)"| Pess["Pessimistic: SELECT ... FOR UPDATE<br/>(ORDER BY id + lock_timeout / NOWAIT)"]
```

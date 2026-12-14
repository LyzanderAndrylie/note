# Distributed Locks with Redis

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Sep 24, 2026               |
| Last Updated  | Dec 14, 2026               |

## References

- [Redis Official Documentation: Distributed Locks with Redis](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/): Atomic `SET ... NX PX` acquisition, safe Lua release, and the Redlock algorithm
- [Redis Official Documentation: `SET` Command](https://redis.io/docs/latest/commands/set/): Atomic `NX`, `EX`, and `PX` options
- [Martin Kleppmann: How to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html): GC pauses, fencing tokens, and Redlock safety analysis
- [thundering_herd.md](./thundering_herd.md): Using Redis distributed locks (mutex / singleflight) to prevent cache stampedes
- [lock.md](../postgres/lock.md): Database-level optimistic and pessimistic locking in PostgreSQL
- [outbox.md](../../distributed-systems/outbox.md): Coordinating state updates and external side effects across distributed services

## Description

A **distributed lock** synchronizes multiple servers, worker processes, or microservice instances so only one node accesses a shared resource or critical section at a time. Because local in-process locks (mutexes, semaphores) only work within a single process, distributed systems rely on an external lock store—commonly **Redis**—to arbitrate access across nodes.

## Concepts

### 1. Why Distributed Locks Are Needed Across Replicas

Stateless replicas behind load balancers, cron workers, or queue consumers can race to run the same task simultaneously—causing duplicate work, corrupted records, double charges, duplicate emails, and wasted cloud/API costs.

- **Scheduled Background Jobs (Cron)**: Ensure only one replica runs a scheduled job (e.g., midnight billing report).
- **Duplicate External Mutations**: Prevent duplicate third-party API calls (e.g., charging a credit card twice during network retries).
- **Inventory & Reservations**: Protect finite stock (concert seats, flight tickets, flash-sale inventory) against overselling.
- **Cache Stampede (Thundering Herd) Protection**: Allow only one worker to rebuild an expired hot cache key while peers wait (see [thundering_herd.md](./thundering_herd.md)).

![redis_lock_coordination.svg](./attachments/redis_lock_coordination.svg)

---

### 2. Atomic Lock Acquisition (`SET ... NX EX`)

Redis works well as a lock store due to sub-millisecond in-memory latency, single-threaded command execution, and atomic conditional writes.

```text
SET lock:resource_name <unique_id> NX EX <ttl_seconds>
```

| Parameter              | Purpose                                                                      | Why It Matters                                                                         |
| :--------------------- | :--------------------------------------------------------------------------- | :------------------------------------------------------------------------------------- |
| `key`                  | Resource identifier (e.g., `lock:report:2026-09`)                            | Scopes mutual exclusion to a specific entity or task.                                  |
| `<unique_id>`          | Cryptographically random token (e.g., UUID or `node_id:thread_id:timestamp`) | Identifies the lock owner so a node cannot delete another node's lock.                 |
| `NX`                   | **Set if Not eXists**                                                        | Writes the key only if absent; returns `nil` when another node already holds the lock. |
| `EX <sec>` / `PX <ms>` | **Expiration Time (TTL)**                                                    | Automatically purges the lock if the owner crashes, preventing permanent deadlocks.    |

> [!IMPORTANT]
> Always acquire locks with a single atomic `SET ... NX EX` (or `PX`) command. Legacy `SETNX` followed by a separate `EXPIRE` can deadlock permanently if the client crashes between the two commands.

#### Interaction

```mermaid
sequenceDiagram
    autonumber
    actor A as Server A
    actor B as Server B
    participant R as Redis (Lock Store)
    participant Res as Shared Resource (DB / API)

    Note over A,B: Both servers attempt to process the same task
    A->>R: SET lock:order:101 uuid_A NX EX 10
    R-->>A: OK (Lock Granted)

    B->>R: SET lock:order:101 uuid_B NX EX 10
    R-->>B: nil (Lock Denied — Fail or Retry)

    critical Critical Section
        A->>Res: Perform work (Read, Process, Write)
    end

    Note over A,R: Safe release via atomic Lua script (verify owner)
    A->>R: EVAL (if GET(key) == uuid_A then DEL(key))
    R-->>A: 1 (Lock Released)

    Note over B,R: Server B retries and acquires the lock
    B->>R: SET lock:order:101 uuid_B NX EX 10
    R-->>B: OK (Lock Granted)
```

---

### 3. Lock Expiry (TTL): Liveness & Crash Recovery

A distributed lock must guarantee **liveness**: if the lock holder crashes, hits OOM, or loses network connectivity, waiting nodes must eventually recover.

- **Without Expiry**: A crashed owner leaves the key in Redis forever, permanently hanging standby workers in an unrecoverable deadlock.
- **With Expiry (TTL)**: The TTL acts as a fail-safe deadline (`t0` Server A acquires with `EX 10` → `t1` Server A crashes/OOM → `t2` Redis auto-expires key after 10s → `t3` Server B acquires cleanly).

![redis_lock_expiry_comparison.svg](./attachments/redis_lock_expiry_comparison.svg)

---

### 4. Safe Lock Release: Atomic Check-and-Delete via Lua

Releasing a lock with a naive `DEL lock:key` causes a split-brain race condition when a slow holder finishes after its TTL has already expired and another server has acquired the lock.

- **Split-Brain Failure**: Server A acquires a 5s lock, stalls for 7s (GC pause or slow query), and the lock expires at 5s. Server B legitimately acquires the lock and starts working. Server A resumes and runs naive `DEL lock:key`, deleting **Server B's** lock—allowing Server C to enter concurrently with Server B.
- **Atomic Lua Fix**: Verify `GET(key) == unique_id` and `DEL(key)` inside a single Lua script. Redis executes Lua atomically, so no command can interleave between the check and delete; if another node owns the key, the script returns `0` and leaves the foreign lock intact.

```lua
-- Atomic Lock Release Script
-- KEYS[1]: lock key
-- ARGV[1]: client's unique identifier (e.g., UUID)

if redis.call("get", KEYS[1]) == ARGV[1] then
    return redis.call("del", KEYS[1])
else
    return 0
end
```

#### Interaction

```mermaid
sequenceDiagram
    autonumber
    actor A as Server A
    actor B as Server B
    actor C as Server C
    participant R as Redis
    participant Res as Shared Resource

    A->>R: SET lock:key uuid_A NX EX 5
    R-->>A: OK

    Note over A: Long GC pause or slow DB query (7s)
    Note over R: 5s elapse — Lock expires automatically

    B->>R: SET lock:key uuid_B NX EX 5
    R-->>B: OK (Server B acquires lock)
    B->>Res: Server B enters critical section

    Note over A: Server A resumes after 7s and runs naive DEL
    A->>R: DEL lock:key
    Note over R: Server A deleted Server B's lock

    C->>R: SET lock:key uuid_C NX EX 5
    R-->>C: OK (Server C enters while Server B is still running)
    Note over Res: Split-brain — Server B and Server C execute concurrently
```

---

### 5. Long-Running Tasks: Watchdog (Heartbeat) Renewal

Fixed TTLs create a trade-off: an overly long TTL delays crash recovery, while a short TTL risks premature expiry during legitimate long-running work.

- **Watchdog Pattern** _(popularized by Java's **Redisson**)_: Acquire a short TTL (e.g., 10s) and run a background heartbeat timer that renews the TTL every `TTL / 3` (e.g., every 3s) while the worker is alive.
- **Crash Safety**: If the worker process crashes, its watchdog thread dies with it, so the lock stops renewing and expires within one TTL window.
- **Ownership-Checked Renewal**: Renewal must also be atomic via Lua (`GET == unique_id` before `PEXPIRE` in **milliseconds**); a raw `EXPIRE`/`PEXPIRE` without checking ownership could accidentally extend another server's lock after a pause.

```lua
-- Atomic Lock Renewal Script (Watchdog Heartbeat)
-- KEYS[1]: lock key
-- ARGV[1]: client's unique identifier (e.g., UUID)
-- ARGV[2]: new TTL in milliseconds (e.g., 10000 for 10s)

if redis.call("get", KEYS[1]) == ARGV[1] then
    return redis.call("pexpire", KEYS[1], ARGV[2])
else
    return 0
end
```

#### Interaction

```mermaid
sequenceDiagram
    autonumber
    participant Worker as Worker Thread
    participant Watchdog as Background Watchdog
    participant R as Redis

    Worker->>R: SET lock:key uuid_A NX EX 10
    Worker->>Watchdog: Start heartbeat (interval = TTL / 3 = 3s)
    Worker->>Worker: Executing critical section

    Note over Watchdog,R: Periodic ownership-checked renewal
    Watchdog->>R: EVAL Lua (if GET == uuid_A then PEXPIRE 10000)
    R-->>Watchdog: 1 (Renewed to 10s)

    Watchdog->>R: EVAL Lua (if GET == uuid_A then PEXPIRE 10000)
    R-->>Watchdog: 1 (Renewed to 10s)

    Worker->>Worker: Work finished
    Worker->>Watchdog: Stop heartbeat
    Worker->>R: EVAL Lua (if GET == uuid_A then DEL)
    R-->>Worker: 1 (Lock released cleanly)
```

---

### 6. Fencing Tokens: Guarding Against Zombie Processes

Even with TTLs, watchdogs, and atomic Lua release, a process can suffer a long **stop-the-world GC pause**, **VM live migration**, or **network partition** that outlasts its TTL. When it resumes, it still believes it holds the lock and can corrupt state written by the new lock holder.

- **Monotonically Increasing Token**: Each lock acquisition receives a strictly increasing integer (the **fencing token**).
- **Token on Every Write**: The lock holder attaches its fencing token to every write sent to the protected resource (database, storage, API).
- **Resource-Side Enforcement**: The resource stores the highest token seen (`last_fencing_token`) and rejects any write with `token <= last_fencing_token`.

```sql
-- Resource-side fencing check in PostgreSQL
UPDATE accounts
SET balance = 500,
    fencing_token = 34
WHERE id = 1
  AND fencing_token < 34;
-- Output: 0 rows updated if Token 35 was already committed -> Reject stale zombie write
```

> [!IMPORTANT]
> **Resource Cooperation & Monotonicity Caveat**: Fencing tokens require the protected resource to validate tokens on every write (straightforward in databases, often unsupported by third-party APIs). Additionally, a standalone Redis `INCR` counter can regress across asynchronous master-replica failover; for strict crash-safe monotonic tokens, generate them from a consensus-backed store (ZooKeeper `zxid`/sequential znodes, etcd `revision`) or a transactional database sequence.

#### Interaction

```mermaid
sequenceDiagram
    autonumber
    actor A as Server A (Zombie)
    actor B as Server B
    participant R as Lock Manager
    participant Res as Shared Resource (DB)

    A->>R: Acquire lock
    R-->>A: OK (TTL = 10s, Fencing Token = 34)
    A->>A: Long GC pause / network partition (15s)

    Note over R: Lock expires after 10s

    B->>R: Acquire lock
    R-->>B: OK (TTL = 10s, Fencing Token = 35)
    B->>Res: WRITE (Token = 35)
    Res-->>B: Accepted (last_seen_token = 35)

    Note over A: Pause ends — Server A resumes thinking it still holds the lock
    A->>Res: WRITE (Token = 34)
    Res-->>A: Rejected (34 <= 35 — stale zombie token)
```

---

### 7. Redis vs. Redlock vs. Consensus Stores (ZooKeeper / etcd / Consul)

Choose the lock backend based on whether the lock is for **efficiency** (avoiding duplicate work) or **strict correctness** (preventing data corruption under partitions/failovers).

| Characteristic           | Single Redis Instance / Sentinel                                       | Redlock Algorithm (Multi-Master)                                       | Apache ZooKeeper / etcd / Consul                                                         |
| :----------------------- | :--------------------------------------------------------------------- | :--------------------------------------------------------------------- | :--------------------------------------------------------------------------------------- |
| **Primary Mechanism**    | `SET key uuid NX EX` + Lua `DEL`                                       | Quorum voting ($N/2 + 1$) across independent Redis masters             | Ephemeral nodes / leases + Raft or ZAB consensus                                         |
| **Throughput & Latency** | Sub-millisecond, very high throughput                                  | High throughput, multiple network roundtrips                           | Moderate throughput, higher write latency (quorum consensus)                             |
| **Consistency Level**    | Eventual consistency (async replication)                               | Tolerates minority master outages, but relies on wall-clock TTL timing | **Strong Linearizability** (CP system)                                                   |
| **Failover Behavior**    | Async failover can drop unreplicated locks                             | Survives minority master loss; still lacks consensus fencing tokens    | Leader election preserves lock state and monotonic revisions                             |
| **Recommended Use Case** | **~95% of apps**: cron dedup, cache stampede protection, rate limiting | High-availability locks in Redis-only infrastructure                   | **High-stakes financial / correctness-critical locks** where split-brain is unacceptable |

> [!NOTE]
> **Single Redis Replication Risk**: Standard Redis master-replica replication is **asynchronous**. If the master grants a lock and crashes before replicating the key, the promoted replica has no record of the lock and grants it to a second client. For efficiency locks, single Redis is usually ideal; for zero-tolerance correctness, use **etcd/ZooKeeper** and/or **fencing tokens**.

---

### 8. Production Best Practices

- **Safety**:
  - Always set an expiry (`EX` / `PX`); never create a lock without a TTL.
  - Use a cryptographically unique owner value (`UUID`, `nanoid`, or `node_id:thread_id:timestamp`) per acquisition attempt.
  - Always verify ownership atomically via Lua on both release (`DEL`) and watchdog renewal (`PEXPIRE`).
- **Performance & Cleanup**:
  - Keep critical sections minimal—move heavy computation, unrelated queries, and external network I/O outside the lock whenever possible.
  - Release locks in scoped cleanup blocks (`finally` in Java/TypeScript, `defer` in Go, `with` in Python) so exceptions never leak locks until TTL expiry.
- **Resilience**:
  - Skip execution on lock failure for idempotent periodic tasks (e.g., cron jobs).
  - For contention retries, use **exponential backoff with randomized jitter** and a bounded max retry count to avoid retry storms against Redis.
  - Use a watchdog renewal loop for variable-duration tasks, and fencing tokens when protecting critical state against zombie writes.
- **Observability**:
  - Track lock acquisition latency/wait time, hold duration, contention and failure rates, and alert on lock timeouts.

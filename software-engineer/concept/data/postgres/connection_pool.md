# PostgreSQL Connection Architecture & Connection Pooling

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Sep 12, 2026               |
| Last Updated  | Dec 25, 2026               |

## References

- [PostgreSQL Official Documentation: Connections and Authentication](https://www.postgresql.org/docs/current/runtime-config-connection.html): `max_connections`, `superuser_reserved_connections`, TCP keepalives, and connection limits
- [PgBouncer Documentation: Features & Pooling Modes](https://www.pgbouncer.org/features.html): Session, transaction, and statement pooling semantics, `epoll` multiplexing, and protocol caveats
- [HikariCP Wiki: About Pool Sizing](https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing): Connection sizing formula, context-switching mechanics, and queuing outside the database
- [lock.md](./lock.md): Row-level lock waits and how long-held transactions cause connection pool starvation
- [mvcc.md](./mvcc.md): `ProcArrayLock`, MVCC snapshots, and why high active connection counts trigger contention
- [backpressure.md](../../distributed-systems/backpressure.md): Bounded queues and load shedding to prevent retry storms from exhausting database connection pools
- [outbox.md](../../distributed-systems/outbox.md): Polling publisher connection pool pressure and keeping transactions short across broker I/O

## Description

PostgreSQL uses a dedicated **process-per-connection** architecture where every client socket spawns an OS backend process with private memory and shared-memory lock coordination. **Connection pooling** and external **connection multiplexing** (such as PgBouncer or AWS RDS Proxy) solve the resulting memory exhaustion, CPU context-switching thrashing, and slot limits in modern distributed microservice architectures.

## Concepts

### 1. Process-Per-Connection Bottlenecks: Why PostgreSQL Chokes at High Connection Counts

Unlike thread-based databases such as MySQL (lightweight OS threads per connection), PostgreSQL's `postmaster` calls `fork()` to spawn a full Linux process for every incoming TCP connection—creating three compounding bottlenecks:

#### Interaction

```mermaid
flowchart TD
    Client["Incoming Client TCP Socket"] --> PM["Postgres Postmaster (Master Process)"]
    PM -->|"Calls OS fork()"| Backend["Dedicated OS Backend Process<br/>'postgres: app_user db [client_ip]'"]
```

- **Heavy RAM Consumption (Even While Idle)**: Every backend allocates private memory:
  - **Process Stack & State**: ~2–5 MB per process.
  - **Catalog & Schema Cache**: Table definitions, column types, and user permissions.
  - **Dynamic Query Memory**: Per-execution buffers (`work_mem`, `temp_buffers`) for sorting and hashing.
  - **Idle Memory Math**: Each idle connection in an app pool consumes **5–20 MB+ RAM** (100 connections ≈ 1–2 GB; 1,000 connections ≈ 10–20 GB solely for open idle sockets).
- **CPU Context-Switching Thrashing**: Hundreds or thousands of active OS processes force the Linux scheduler to constantly swap process state and registers—invalidating CPU L1/L2/L3 caches and flushing the **Translation Lookaside Buffer (TLB)** (the CPU MMU's fast hardware cache of Virtual-to-Physical memory address translations).
- **Internal Lock Contention (The "Connection Cliff")**:
  - Backends coordinate access to **shared memory** (`shared_buffers`, transaction status logs) via lightweight **latches and spinlocks**, including **`ProcArrayLock`** (guards the array of active transactions read frequently to build MVCC snapshots; see [mvcc.md](./mvcc.md)).
  - Past **~100–300 active connections**, throughput hits a ceiling and drops sharply as CPUs spin on lock queues instead of executing SQL.

---

### 2. The Microservice Connection Explosion

In containerized microservice fleets, per-instance application pools multiply rapidly and exhaust PostgreSQL's `max_connections` ceiling:

```text
[ 10 Microservices ]
       × [ 10 Kubernetes Pods each ] = 100 Pods
       × [ Pool Size of 20 (HikariCP / pgxpool / Prisma) ]
       = 2,000 Active TCP Connections to PostgreSQL!
```

Once connection slots fill up, PostgreSQL rejects new clients with fatal errors:

```text
FATAL: remaining connection slots are reserved for non-replication superuser connections
FATAL: sorry, too many clients already
```

---

### 3. Connection Pooling Fundamentals: Reusing Pre-Warmed Sockets

Opening a fresh database connection per request repeats TCP handshakes, TLS negotiation, authentication, OS `fork()`, and catalog cache warm-up. A connection pool keeps pre-warmed sockets alive and reuses them across requests.

![connection_pool_lifecycle.svg](./attachments/connection_pool_lifecycle.svg)

#### Interaction

```mermaid
flowchart LR
    Client["Clients / App Servers"]

    subgraph Pool ["Connection Pool (Reuse Connections)"]
        Slots["Warm Open Sockets<br/>(e.g., Max Pool Size = 10)"]
    end

    DB[("PostgreSQL Database")]

    Client -->|"1. Request: Get Connection"| Pool
    Pool -->|"2. Use Existing Connection"| DB
    DB -->|"3. Results"| Pool
    Pool -->|"4. Response: Return Connection"| Client
```

- **Request Lifecycle**:
  1. **Get Connection**: Application thread borrows an existing idle socket from the pool instead of opening a raw socket.
  2. **Use Existing Connection**: Pool forwards the query over the pre-warmed PostgreSQL backend.
  3. **Stream Results**: PostgreSQL executes the SQL and streams rows back.
  4. **Return Connection**: On query/transaction completion, the socket returns to the pool for immediate reuse.
- **Core Benefits**:
  - **Lower Latency**: Eliminates per-request TCP/TLS handshakes, auth, `fork()`, and catalog cache initialization.
  - **High Concurrency**: Queues surplus requests gracefully instead of triggering connection stampedes.
  - **Reduced DB Load**: Shields PostgreSQL from process exhaustion, lock contention, and OOM crashes.
  - **Stable Resource Utilization**: Caps RAM footprint and eliminates idle backend process bloat.
  - **Higher Throughput & Scalability**: Keeps PostgreSQL backends inside their peak CPU execution zone.

---

### 4. Connection Multiplexing: PgBouncer & AWS RDS Proxy

Application-side pools alone cannot stop the microservice explosion; deploying an external **connection multiplexer** (PgBouncer or AWS RDS Proxy) decouples thousands of client sockets from a small fixed pool of real PostgreSQL backends.

![connection_pool_multiplexing.svg](./attachments/connection_pool_multiplexing.svg)

- **Lightweight Event Loop**: PgBouncer uses an asynchronous `epoll` loop (similar to Nginx), holding **10,000+ open TCP client sockets** at only a few KB of RAM each.
- **Small Backend Pool**: Maintains a fixed pool of **50–100 persistent connections** to PostgreSQL.
- **Queue & Dispatch**: Assigns a real PostgreSQL backend when a pod starts work and immediately returns it to the pool upon completion (`COMMIT` / `ROLLBACK`).

#### a. Pooling Modes Comparison

![pgbouncer_pooling_modes.svg](./attachments/pgbouncer_pooling_modes.svg)

| Mode                                    | Backend Assignment Lifetime                            | Best Use Case & Caveats                                                                                                                                                                                          |
| :-------------------------------------- | :----------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Transaction Pooling** _(Recommended)_ | Assigned only for a transaction (`BEGIN ... COMMIT`).  | Best concurrency/performance balance. _Caveat_: Session-scoped state (`SET timezone`, `LISTEN/NOTIFY`, temp tables) resets between transactions; named prepared statements require PgBouncer 1.21+ or disabling. |
| **Session Pooling**                     | Pinned to the client for the entire TCP connection.    | Safe for legacy apps relying on session state, but caps concurrency at the server pool size.                                                                                                                     |
| **Statement Pooling**                   | Returned immediately after every single SQL statement. | Disallows multi-statement transactions (`BEGIN ... COMMIT`); rarely used in application backends.                                                                                                                |

#### b. PostgreSQL Pool Sizing Rule of Thumb

Popularized by PostgreSQL benchmarks and HikariCP research, the optimal number of **total active backend connections hitting the PostgreSQL DB server** (calculated from the **DB server's** CPUs and storage, not client pods or poolers) is far smaller than most teams expect:

$$\text{Connections} = (\text{CPU Cores} \times 2) + \text{Effective Spindle Count}$$

- **$\text{CPU Cores} \times 2$**: Runs ~2 backends per **DB CPU core** so when one query pauses for memory, disk, or network I/O, another can use the core immediately—maximizing throughput without context-switching overhead.
- **$\text{Effective Spindle Count}$**: Accounts for disk seek I/O waits on mechanical HDDs. On modern **SSDs / NVMe / cloud block storage (e.g., AWS EBS)**, seek time is zero and internal parallelism is high—treat as a small constant (**1–4**) or near **0** when the working set fits in `shared_buffers` / OS page cache.
- **Core Intuition**: Queuing requests _outside_ PostgreSQL (in PgBouncer or an app pool) and feeding a small, fully utilized set of backends delivers much higher throughput and lower latency than letting hundreds of queries fight over locks and CPU inside PostgreSQL.
- **Applying the Budget Across Layers (Worked Example: 16-Core SSD DB)**:
  - **Step 1 — Formula Baseline**: `(16 DB cores × 2) + 4 (SSD effective spindles) = 36` active backends → use **40** as the working app budget (benchmark in the **36–50** range depending on I/O wait ratio).
  - **Step 2 — DB `max_connections`**: `40 (app budget) + ~20 (migrations, monitoring, cron, replication) + superuser reserve → set max_connections = 100`.
  - **Step 3 — Pooler Backend Cap**: Divide the **40** backend budget across PgBouncer instances (e.g., `2 PgBouncer instances × default_pool_size 20 = 40` real Postgres backends; note `default_pool_size` is per `(database, user)` pair on each instance). Keep `max_client_conn` high **per instance** (e.g., `5,000` each, bounded by `ulimit -n`—the OS open file-descriptor limit, since each TCP socket consumes 1 FD) so a surviving instance can absorb all client sockets if one restarts.
  - **Step 4 — Client Pods**:
    - _Direct to DB (no pooler)_: Divide by **max autoscaled pods** (e.g., `40 / 10 pods = 4 conns/pod`; at `20` pods only `2 conns/pod`).
    - _Behind PgBouncer (transaction pooling)_: Pod pools only hold lightweight TCP sockets to PgBouncer (not Postgres processes), so size each pod for its own concurrent DB requests while keeping `max_pods × pod_pool_size < max_client_conn` (e.g., `100 pods × 20 conns/pod = 2,000` cheap sockets, lent one of the **40** real Postgres backends only for the duration of each transaction).

---

### 5. Operational Hygiene & Production Best Practices

| Practice                      | Concrete Action                                                                                                                                        | Problem Prevented                                                            |
| :---------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------- |
| **Cap Max Pool Size**         | Align total connections across all pods/poolers to $(\text{Cores} \times 2) + \text{Spindles}$; never size pools arbitrarily high per replica.         | Connection cliff, CPU thrashing, and `max_connections` exhaustion.           |
| **Enforce Timeouts**          | Set a finite **acquisition/checkout timeout** (e.g., 3–5s) and database **`statement_timeout`** (and `lock_timeout`; see [lock.md](./lock.md)).        | Cascading application thread lockups and runaway queries monopolizing slots. |
| **Validate Connections**      | Enable lightweight validation (TCP keepalive or periodic ping) before checkout.                                                                        | Queries failing against half-open, severed, or firewall-reaped sockets.      |
| **Reap Idle Connections**     | Configure an **idle timeout** (e.g., 10–30 minutes) paired with a **minimum idle count**.                                                              | Excess RAM held during low traffic while keeping a warm baseline ready.      |
| **Monitor Pool Telemetry**    | Track **active connections**, **idle connections**, **wait/queued threads**, and **connection acquisition latency**.                                   | Silent pool saturation before user-facing outages occur.                     |
| **Always Return Connections** | Always close/release connections on every error path (`try-with-resources` Java, `defer conn.Close()` Go, `with` Python, or managed ORM/driver hooks). | **Connection leaks** that permanently drain the pool until downtime.         |

> [!IMPORTANT]
>
> - **DB connections are limited and expensive**: Opening new sockets incurs heavy per-request CPU and RAM overhead.
> - **Pooling reuses warm connections**: Keeps pre-established sockets open to cut latency and eliminate `fork()` churn.
> - **Right pool size = peak throughput**: Oversized pools degrade performance; small, CPU-aligned pools maximize efficiency.
> - **Always return borrowed connections**: Any unreturned connection causes leaks that quickly starve the entire pool.

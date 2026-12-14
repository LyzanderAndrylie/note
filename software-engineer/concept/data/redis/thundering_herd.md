# Thundering Herd Problem (Cache Stampede)

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Sep 24, 2026               |
| Last Updated  | Dec 14, 2026               |

## References

- [A. Vattani, F. Chierichetti, K. Lowenstein: Optimal Probabilistic Cache Stampede Prevention (VLDB 2015)](https://www.vldb.org/pvldb/vol8/p886-vattani.pdf): Formal analysis and XFetch probabilistic early expiration algorithm
- [Go Package Documentation: `golang.org/x/sync/singleflight`](https://pkg.go.dev/golang.org/x/sync/singleflight): In-process request coalescing to suppress duplicate concurrent backend calls
- [Redis Official Documentation: Distributed Locks with Redis](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/): Cross-instance mutex pattern for cache rebuild coordination
- [lock.md](./lock.md): Implementing safe Redis distributed locks (`SET ... NX EX`, Lua release, watchdog renewal)
- [connection_pool.md](../postgres/connection_pool.md): How cache stampede query spikes exhaust PostgreSQL connection pools

## Description

The **Thundering Herd Problem** (also called a **Cache Stampede** or **Dog-piling**) occurs when many concurrent requests miss on an expired or absent cache key simultaneously and fall through to the primary database at once. Because caching layers like Redis normally absorb 99%+ of read traffic, a sudden synchronized miss wave can exhaust database connections, spike CPU to 100%, and trigger cascading service outages.

## Concepts

### 1. How a Cache Stampede Happens & Failure Cascade

Consider a high-traffic e-commerce flash-sale item (`product:123`) served from Redis:

![cache_stampede_cascade.svg](./attachments/cache_stampede_cascade.svg)

- **Hot Key Expiration**: A heavily accessed key's TTL hits zero and is evicted.
- **Synchronized Cache Misses**: Thousands of requests (e.g., 10,000 clients) arrive within the same 50–100 ms window and receive `nil` from Redis.
- **Redundant Expensive Queries**: All 10,000 application threads execute identical SQL queries against the primary database simultaneously instead of one rebuild query.
- **Backend Saturation**: Database connection slots run out (see [connection_pool.md](../postgres/connection_pool.md)), CPU spikes to 100%, and query latency degrades from ~5 ms to several seconds.
- **Cascading Failure**: Upstream API gateways and worker threads hit timeouts (`HTTP 504`), backing up request queues and causing widespread outages until the cache is repopulated.

| Timestamp | Cache Status                | Database State                         | User Experience                                                 |
| :-------- | :-------------------------- | :------------------------------------- | :-------------------------------------------------------------- |
| **$t_0$** | **Warm** (Cache Hit)        | Normal baseline load                   | Instant sub-millisecond responses (`<1ms`).                     |
| **$t_1$** | **Expired** (TTL = 0)       | Calm before the storm                  | Traffic continues arriving at peak rate.                        |
| **$t_2$** | **Massive Misses**          | **Overloaded** (10,000 queries hit DB) | Multi-second latency, pool timeouts, `HTTP 504` / `500` errors. |
| **$t_3$** | **Re-warmed** (Repopulated) | Load normalizes                        | System recovers as reads return to Redis.                       |

#### Interaction

```mermaid
sequenceDiagram
    autonumber
    participant Users as 10,000 Concurrent Clients
    participant App as Application Servers
    participant Redis as Redis Cache
    participant DB as Primary Database

    Note over Users,DB: t0: Normal State (Cache Warm)
    Users->>App: GET /products/123
    App->>Redis: GET product:123
    Redis-->>App: Cached JSON (<1ms)
    App-->>Users: 200 OK

    Note over Redis: t1: Key TTL expires (evicted)

    Note over Users,DB: t1 -> t2: The Thundering Herd
    Users->>App: 10,000 concurrent GET /products/123
    App->>Redis: 10,000 x GET product:123
    Redis-->>App: 10,000 x nil (Cache Miss)

    Note over App,DB: All 10,000 app threads fall back to DB
    App->>DB: 10,000 x SELECT * FROM products WHERE id = 123
    Note over DB: t2: Connection pool exhausted — CPU 100%
    DB-->>App: Timeouts / slow responses / 500 errors
    App-->>Users: Multi-second latency or HTTP 504 Timeouts

    Note over Users,DB: t3: Recovery & Repopulation
    App->>Redis: SET product:123 json_data EX 300
    Note over Users,DB: Cache warm again — traffic stabilizes
```

---

### 2. Mitigation Strategies

Production systems prevent cache stampedes using four complementary patterns that target hot keys, cold-key concurrency, and bulk expiration waves.

#### a. Cache Warming (Proactive Refresh)

A background scheduler regenerates predictable hot keys **before** their TTL expires so user traffic never hits a cold cache.

- **Mechanism**: Identify finite hot keys (homepage banners, top 50–100 products, exchange rates) and run a scheduled worker (e.g., Celery, Temporal, or cron) every $N$ minutes to query the DB and refresh Redis ahead of expiry.
- **Benefits**: Zero user-facing cache misses or latency spikes on critical resources.
- **Trade-Offs**: Only feasible for a small, predictable set of hot keys; cannot proactively warm millions of unique long-tail keys.

![cache_warming_flow.svg](./attachments/cache_warming_flow.svg)

#### b. Stale-While-Revalidate (SWR) & Probabilistic Early Expiration (XFetch)

Serve slightly stale data immediately (`<1ms`) while refreshing the cache asynchronously in the background, or probabilistically trigger an early refresh before hard expiry.

- **Stale-While-Revalidate (SWR)**: Store a **logical (soft) expiry** inside the cached payload alongside a longer physical Redis TTL. When a request observes soft expiry, it returns the stale payload immediately and dispatches a single asynchronous background refresh (guarded by a lightweight mutex/singleflight so concurrent readers do not spawn duplicate background DB queries).
- **Probabilistic Early Expiration (XFetch)**: Instead of a hard cutoff, each read recomputes and refreshes the cache early whenever the following condition holds (Vattani et al., VLDB 2015):

$$-\beta \cdot \delta \cdot \ln(\text{rand}(0, 1)) \ge \text{Remaining TTL}$$

- **Variables**:
  - $\delta$: Time required to recompute/fetch the value from the database.
  - $\beta$: Aggressiveness multiplier ($> 0$, typically `1.0`).
  - $\text{rand}(0, 1)$: Uniform random value in $(0, 1]$.
- **Behavior**: As remaining TTL shrinks and read frequency rises, the likelihood that one reader triggers an early refresh approaches 100% before physical TTL reaches zero.

##### Interaction

```mermaid
sequenceDiagram
    autonumber
    actor User as Incoming Request
    participant App as Application Server
    participant Redis as Redis Cache
    participant Worker as Background Task
    participant DB as Primary Database

    User->>App: GET /products/123
    App->>Redis: GET product:123
    Redis-->>App: Stale payload + soft_expired = true
    App-->>User: Return stale data immediately (<1ms)

    Note over App,Worker: Trigger single async background refresh (guarded by lock)
    App->>Worker: Dispatch revalidate job (async)
    Worker->>DB: 1 x SELECT * FROM products WHERE id = 123
    DB-->>Worker: Fresh data
    Worker->>Redis: SET product:123 fresh_data EX 300
```

#### c. Request Coalescing (Singleflight / Mutex / Distributed Lock)

On a cache miss, allow **only one** in-flight request to query the database while concurrent peers wait and share the freshly fetched result.

- **In-Memory Coalescing (Per Instance)**: Deduplicates concurrent misses inside one process—caps DB load to **1 query per application replica**:
  - **Go**: `golang.org/x/sync/singleflight`
  - **Node.js**: Memoizing in-flight `Promise` instances keyed by cache key
  - **Java**: `ConcurrentHashMap` holding in-flight `CompletableFuture` instances
- **Cross-Instance Coalescing (Redis Distributed Lock)**: Coordinates multiple replicas behind a load balancer—caps DB load to **1 query cluster-wide**:
  - Replicas attempt `SET lock:product:123 <uuid> NX EX 5` (see [lock.md](./lock.md)).
  - The winner queries the DB, writes the cache, and releases the lock via Lua.
  - Followers that fail to acquire the lock sleep briefly (e.g., 50 ms) and retry reading the newly warmed cache.

##### Interaction

```mermaid
sequenceDiagram
    autonumber
    actor C1 as Client 1 (Leader)
    actor C2 as Client 2 (Follower)
    actor C3 as Client 3 (Follower)
    participant App as App / Singleflight Group
    participant Redis as Redis Cache
    participant DB as Primary Database

    C1->>App: GET product:123
    C2->>App: GET product:123
    C3->>App: GET product:123

    App->>Redis: GET product:123
    Redis-->>App: nil (Cache Miss)

    Note over App: Singleflight / Mutex — Only Client 1 queries DB<br/>Clients 2 & 3 await Client 1's shared result

    App->>DB: 1 x SELECT * FROM products WHERE id = 123
    DB-->>App: Product record
    App->>Redis: SET product:123 data EX 300

    App-->>C1: Return data
    App-->>C2: Return shared data
    App-->>C3: Return shared data
```

#### d. TTL Jitter (Randomized Expiration)

When bulk-loading or caching many records together (daily catalogs, batch warming jobs, bulk exports), assigning an identical static TTL (e.g., `300s`) causes all keys to expire simultaneously and create a synthetic stampede.

- **Formula**: Add random entropy (typically **10%–20%** of base TTL) to stagger expirations:

$$\text{Actual TTL} = \text{Base TTL} + \text{Random}(0, \text{Jitter})$$

- **Scope Limit**: TTL jitter eliminates **multi-key synchronized expiration waves**, but does **not** protect a **single ultra-hot key** when its jittered TTL eventually expires—combine with Singleflight, SWR, or Cache Warming for hot keys.

```python
import random

BASE_TTL = 300   # 5 minutes
MAX_JITTER = 60  # up to 20% extra entropy (0..60s)

actual_ttl = BASE_TTL + random.randint(0, MAX_JITTER)
redis_client.set("product:123", serialized_data, ex=actual_ttl)
```

![ttl_jitter_expiration_wave.svg](./attachments/ttl_jitter_expiration_wave.svg)

---

### 3. Strategy Comparison & Layered Defense

No single technique covers every access pattern; production caches layer multiple strategies together.

| Strategy                   | Where Implemented        | Complexity  | User Latency on Expiry          | Best Used For                                             |
| :------------------------- | :----------------------- | :---------- | :------------------------------ | :-------------------------------------------------------- |
| **Cache Warming**          | Background Scheduler     | Low         | Zero (cache stays warm)         | Predictable hot keys (top 50–100 products, homepage data) |
| **Stale-While-Revalidate** | App / Cache Layer        | Medium      | Zero (serves stale immediately) | Read-heavy endpoints tolerating slight staleness (1–2s)   |
| **Request Coalescing**     | App Layer / Redis Lock   | Medium–High | Minimal (single DB query time)  | High-concurrency reads requiring strictly fresh data      |
| **TTL Jitter**             | App Layer (Cache Writes) | Very Low    | Normal cache miss latency       | Bulk/batch cached items and universal baseline defense    |

- **Key Management**:
  - Apply **10%–20% TTL jitter** as a universal baseline across all cache writes, and never assign identical static TTLs to bulk inserts.
  - Separate TTL tiers by data volatility (short TTLs for fast-changing inventory, longer TTLs for static metadata).
- **Concurrency & Serving**:
  - Layer **Request Coalescing (Singleflight)**—plus a Redis distributed lock when needed—to protect cold keys from unexpected traffic spikes.
  - Use **Cache Warming** and **Stale-While-Revalidate** for top-tier hot keys where zero user-facing miss latency matters.
- **Observability**:
  - Monitor **cache hit/miss ratio** (alert on sudden drops), **DB connection pool saturation**, **database CPU thresholds**, and **p95 / p99 query latency**.

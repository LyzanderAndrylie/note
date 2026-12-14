# Backpressure in Distributed Systems

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Sep 24, 2026               |
| Last Updated  | Dec 14, 2026               |

## References

- [Fred Hebert: Queues Don't Fix Overload](https://ferd.ca/queues-don-t-fix-overload.html): Why unbounded queues amplify latency and trigger cascading failures under overload
- [RFC 9293: Transmission Control Protocol (TCP) Flow Control](https://datatracker.ietf.org/doc/html/rfc9293): Receive window (`rwnd`) advertisement and zero-window backpressure
- [RFC 9113: HTTP/2 Flow Control](https://datatracker.ietf.org/doc/html/rfc9113#section-5.2): Per-stream and per-connection `WINDOW_UPDATE` flow control frames
- [Reactive Streams Specification](https://www.reactive-streams.org/): Asynchronous stream processing with non-blocking, demand-driven pull backpressure
- [AWS Builders' Library: Using Load Shedding to Avoid Overload](https://aws.amazon.com/builders-library/using-load-shedding-to-avoid-overload/): Priority-based load shedding and latency-driven overload protection
- [dlq.md](./dlq.md): Isolating poison-pill messages so stalled consumers do not cause artificial backpressure
- [outbox.md](./outbox.md): Applying bounded queues and rate limiting to outbox event publishers
- [kafka.md](./kafka.md): Pull-based consumer `poll()` loops and partition lag monitoring
- [nats.md](./nats.md): Slow-consumer protection and JetStream pull consumers
- [grpc.md](./grpc.md): HTTP/2 per-stream flow control and streaming backpressure across RPCs
- [connection_pool.md](../data/postgres/connection_pool.md): Preventing database connection pool exhaustion during retry storms

## Description

**Backpressure** is a flow-control pattern that prevents system overload when upstream **producers generate work faster than downstream consumers can process it** ($\lambda_{\text{in}} > \mu_{\text{out}}$). Instead of accumulating unbounded requests in memory until latency explodes and processes crash, backpressure sends **reverse feedback signals** that force producers to slow down, pause, or shed excess load to match downstream capacity.

> [!IMPORTANT]
> **Guiding Principle**: _"A slower, stable system is infinitely better than a faster, crashed one."_ Rejecting or throttling 15% of requests so 85% succeed with low latency is vastly better than accepting 100% and crashing the entire platform.

## Concepts

### 1. Producer-Consumer Rate Mismatch & Cascading Outages

When arrival rate ($\lambda$) consistently exceeds service rate ($\mu$) without a feedback loop, queues grow unbounded at rate $\lambda - \mu$ (e.g., $\lambda = 10,000\text{ req/s}$ and $\mu = 2,000\text{ req/s}$ accumulates $+8,000\text{ req/s}$), triggering a four-stage failure cascade:

- **Queue Accumulation & Buffer Bloat**: Unbounded (or oversized) in-memory queues rapidly stockpile waiting work—at $+8,000\text{ req/s}$, **80,000 requests** accumulate in RAM within 10 seconds.
- **Latency Explosion**: In steady state, Little's Law links concurrency, arrival rate, and latency ($L = \lambda W$). Under saturation ($\lambda > \mu$), a newly arrived item behind $L$ queued items experiences queueing delay:
  $$W \approx \frac{L}{\mu}$$
  A request needing only **10 ms** of CPU work ends up waiting **40+ seconds** in line.
- **Memory Exhaustion & OOM Crashes**: Every buffered request holds headers, payloads, and context objects in RAM until GC thrashing pauses all execution threads or the OS **Out-Of-Memory (OOM) Killer** terminates the process.
- **Client Retry Storm (Death Spiral)**: Upstream clients hit HTTP timeouts (e.g., 5s), drop connections, and fire **2–3×** automated retries—multiplying $\lambda_{\text{in}}$ while downstream workers waste CPU on disconnected callers and exhaust database connection pools (see [connection_pool.md](../data/postgres/connection_pool.md)).

![backpressure_rate_mismatch.svg](./attachments/backpressure_rate_mismatch.svg)

---

### 2. Closed-Loop Flow Control & Watermark Signaling

Backpressure converts an open-loop firehose into a **closed-loop control system** where consumers continuously signal available capacity back to upstream producers.

- **Buffering Cannot Fix Sustained Deficits**: Queues smooth short, temporary traffic bursts—they never resolve sustained throughput deficits ($\lambda > \mu$).
- **High-Watermark / Low-Watermark Hysteresis**: Rather than oscillating on every single item, bounded buffers trigger `PAUSE / SLOW DOWN` at a **High Watermark** (e.g., 80% full) and only emit `RESUME` once depth drains below a **Low Watermark** (e.g., 30% full).
- **System Guarantees**: Bounded memory footprint, predictable p99 latency for accepted requests, zero queue explosion, and high availability under load spikes.

#### Interaction

```mermaid
sequenceDiagram
    autonumber
    participant Producer as Upstream Producer (API Gateway)
    participant Queue as Bounded Queue (Cap = 10,000)
    participant Worker as Downstream Worker Pool

    Note over Producer,Worker: Phase 1 - Normal Ingress (Within Capacity)
    Producer->>Queue: Push Tasks 1..2000
    Worker->>Queue: Pull & Process Tasks
    Queue-->>Producer: Depth = 2,000 (Healthy / Low Watermark)

    Note over Producer,Worker: Phase 2 - Ingress Spike (10,000 req/s)
    Producer->>Queue: Burst of 8,000 incoming tasks
    Note over Queue: Depth reaches 8,000 (HIGH WATERMARK BREACHED)
    Queue-->>Producer: Backpressure Signal: PAUSE / SLOW DOWN

    Note over Producer: Phase 3 - Upstream Throttling & Load Shedding
    Producer->>Producer: Throttle ingress and reject non-critical traffic (HTTP 429 / 503)
    Note over Worker: Workers keep processing stably at 2,000 req/s

    Note over Producer,Worker: Phase 4 - Drainage & Recovery
    Worker->>Queue: Drain tasks 2,000..8,000
    Note over Queue: Depth drops below 3,000 (LOW WATERMARK REACHED)
    Queue-->>Producer: Backpressure Signal: RESUME / INCREASE RATE
    Producer->>Queue: Resume standard ingress rate
```

---

### 3. Core Backpressure Implementation Mechanisms

Resilient systems layer backpressure across the **application buffer**, **transport/stream protocol**, and **edge ingress** boundaries.

![backpressure_strategies_pipeline.svg](./attachments/backpressure_strategies_pipeline.svg)

#### a. Bounded Queues & Overflow Policies

The single most important rule: **never use unbounded in-memory queues in production.** Every bounded queue enforces a hard capacity $N$ and an explicit overflow policy when full:

| Overflow Policy              | Behavior When Queue Is Full                                        | Primary Use Case                                                                       | Key Trade-off                                                 |
| :--------------------------- | :----------------------------------------------------------------- | :------------------------------------------------------------------------------------- | :------------------------------------------------------------ |
| **Block / Synchronous Wait** | Suspends enqueueing thread until a downstream worker frees a slot  | Internal thread pools (Go channels without `default`, Java `ArrayBlockingQueue.put()`) | Blocked upstream threads can propagate thread exhaustion      |
| **Drop-Newest / Fail-Fast**  | Immediately rejects incoming items (`HTTP 429` or `503`)           | Public REST APIs and microservice gateways                                             | Upstream callers must handle rejection and retry with backoff |
| **Drop-Oldest (Head-Drop)**  | Evicts the oldest unprocessed item at the head to store fresh data | Real-time telemetry, stock tickers, sensor metrics, live video streaming               | Discards stale work in favor of latest state                  |

```go
package workpool

import "errors"

var ErrQueueFull = errors.New("queue full")

type Task struct {
	ID string
}

type WorkPool struct {
	tasks chan Task
}

func NewWorkPool(capacity int) *WorkPool {
	return &WorkPool{
		tasks: make(chan Task, capacity), // Hard bounded capacity
	}
}

// Submit enqueues work or applies immediate fail-fast backpressure.
func (p *WorkPool) Submit(t Task) error {
	select {
	case p.tasks <- t:
		return nil
	default:
		// Queue is full: reject immediately so caller returns HTTP 429
		return ErrQueueFull
	}
}
```

#### b. Transport & RPC Flow Control (TCP, HTTP/2 & gRPC)

Instead of dropping payloads, transport protocols negotiate throughput dynamically between endpoints:

- **TCP Sliding Window (L4)**: Every TCP packet carries a **Receive Window (`rwnd`)** advertising free OS socket buffer bytes. When a slow app lets its kernel buffer fill, TCP advertises `rwnd = 0` (**Zero Window**), halting the sender's OS stack (which periodically sends 1-byte Window Probes) until a non-zero Window Update arrives.
- **HTTP/2 & gRPC Stream Windowing**: Applies flow control at both **per-stream** and **per-connection** granularity via `WINDOW_UPDATE` frames—preventing one heavy multiplexed RPC stream from starving unrelated streams sharing the same TCP socket (see [grpc.md](./grpc.md)).

##### Interaction

```mermaid
sequenceDiagram
    autonumber
    participant Sender as Sender (Client)
    participant Receiver as Receiver (Server OS Buffer)

    Sender->>Receiver: Data Segment (Seq 1..1000)
    Receiver-->>Sender: ACK (Next 1001, rwnd = 4096 bytes)
    Sender->>Receiver: Data Segment (Seq 1001..5096)
    Note over Receiver: App slow to read - OS socket buffer full
    Receiver-->>Sender: ACK (Next 5097, rwnd = 0 bytes - Zero Window)
    Note over Sender: Sender pauses transmission and sends 1-byte Window Probes
    Note over Receiver: App reads 2048 bytes from socket
    Receiver-->>Sender: Window Update (rwnd = 2048 bytes)
    Sender->>Receiver: Resume data transmission
```

#### c. Reactive Streams (Demand-Driven Pull Model)

Reactive Streams (**Project Reactor**, **RxJava**, **Akka Streams**) invert traditional push pipelines into a **subscriber-controlled pull model**:

- The subscriber establishes a subscription via `subscribe()` / `onSubscribe(Subscription s)`.
- The publisher is forbidden from emitting more items than explicitly demanded by `s.request(N)`, pacing streams end-to-end without dropping records.

##### Interaction

```mermaid
sequenceDiagram
    autonumber
    participant Consumer as Subscriber (Consumer)
    participant Producer as Publisher (Producer)

    Consumer->>Producer: subscribe()
    Producer-->>Consumer: onSubscribe(Subscription s)
    Note over Consumer: Consumer explicitly controls demand
    Consumer->>Producer: s.request(2)
    Producer-->>Consumer: onNext(Item 1)
    Producer-->>Consumer: onNext(Item 2)
    Note over Producer: Producer pauses until next demand signal
    Note over Consumer: Consumer finishes processing batch
    Consumer->>Producer: s.request(5)
    Producer-->>Consumer: onNext(Item 3..7)
```

#### d. Upstream Rate Limiting & Adaptive Load Shedding

Edge defenses stop traffic floods before they ever reach internal queues or application threads:

- **Token Bucket / Leaky Bucket**: Refills tokens at a steady rate (e.g., in Redis or Envoy); permits short bursts up to bucket capacity and immediately rejects sustained traffic exceeding the refill rate with `HTTP 429 Too Many Requests` and a `Retry-After` header.
- **Adaptive Load Shedding (CoDel / Latency-Based)**: Monitors live internal health signals—CPU utilization, event-loop lag, or queueing delay—instead of static RPS caps. For example, if p90 processing delay exceeds **200 ms**, the ingress proxy preemptively drops lower-priority traffic so critical requests stay fast.

---

### 4. End-to-End Architecture Example: High-Throughput Launch Spike

Consider a mobile app launch where **100,000 active users** open and refresh the app simultaneously:

- **1. Traffic Surge**: Clients generate a sustained burst of **10,000 req/s**, while the worker fleet can sustainably process **2,000 req/s** due to third-party API rate limits and database write throughput.
- **2. Buffer Utilization**: The bounded queue (**capacity 10,000**, e.g., Kafka, SQS, or Redis Streams) absorbs the $+8,000\text{ req/s}$ surplus and breaches its **High Watermark (8,500 items)** in just over 1 second.
- **3. Backpressure Triggered**: The queue signals the API Gateway, which throttles ingress—returning immediate `HTTP 429 Too Many Requests` with `Retry-After: 5` (or brief client backoff). Mobile clients render a graceful _"High demand—please wait a moment"_ banner rather than hanging on an infinite spinner.
- **4. Stable Outcome**: Downstream databases and workers remain **100% stable at 2,000 req/s** with bounded RAM, zero CPU thrashing, and zero crashes.

#### Interaction

```mermaid
flowchart LR
    Users["100,000 Mobile Users"] -->|"10,000 req/s"| Gateway["API Servers / Gateway"]
    Gateway -->|"Enqueue"| MQ["Bounded Queue (Cap: 10,000)"]
    MQ -->|"Pull (2,000 req/s)"| Workers["Worker Fleet (DB / 3rd-Party API)"]
    MQ -.->|"High Watermark (> 8,500)"| Gateway
    Gateway -.->|"HTTP 429 + Retry-After: 5"| Users
```

---

### 5. Comparison of Backpressure Mechanisms

| Mechanism                      | Operating Layer             | Action When Saturated                              | Latency Impact                              | Key Advantage                                       | Typical Trade-off                                              |
| :----------------------------- | :-------------------------- | :------------------------------------------------- | :------------------------------------------ | :-------------------------------------------------- | :------------------------------------------------------------- |
| **Bounded Queue (Fail-Fast)**  | Application / In-Memory     | Rejects incoming task immediately (`HTTP 429/503`) | Zero wait time added                        | Prevents OOM crashes completely                     | Requires upstream callers to handle errors and retries         |
| **Bounded Queue (Block/Wait)** | Application / Thread Pool   | Suspends producer thread until space frees up      | Latency increases proportionally            | Simple to implement inside a single process         | Upstream caller threads can become exhausted                   |
| **TCP Sliding Window**         | Transport Layer (L4)        | Shrinks `rwnd` to `0`; pauses sender OS socket     | Transmission pauses                         | Fully automated by the OS kernel                    | Operates per socket; lacks business-logic granularity          |
| **Reactive Streams (Pull)**    | Application / Microservices | Subscriber demands $N$ items via `request(N)`      | Controlled, predictable latency             | Fine-grained, zero dropped items                    | Requires end-to-end reactive framework adoption                |
| **Token Bucket Rate Limiting** | API Gateway / Edge          | Drops or queues requests exceeding quota           | Predictable for allowed traffic             | Smooths bursts before internal services see them    | Requires distributed state (e.g., Redis) for cluster-wide caps |
| **Adaptive Load Shedding**     | Reverse Proxy / Ingress     | Drops non-critical requests by latency or CPU      | Keeps p99 latency flat for accepted traffic | Protects systems from unexpected catastrophic loads | Sacrifices low-priority transactions during overload crises    |

---

### 6. Production Best Practices

- **Buffer Design**:
  - Bound every in-memory queue, Go channel, executor service, and message buffer with a hard maximum capacity.
  - Configure an explicit overflow policy (`Block`, `Drop-Newest`, or `Drop-Oldest`) and High/Low Watermark thresholds on every queue.
- **Transport & Consumption Models**:
  - Leverage native TCP and HTTP/2 flow control across network hops, and adopt Reactive Streams for high-volume streaming I/O.
  - Prefer **pull-based consumers** (Kafka `poll()`, AWS SQS `ReceiveMessage`, NATS JetStream pull) over unconstrained push webhooks for asynchronous background work.
- **Ingress Protection & Client Resilience**:
  - Combine edge rate limiting (Token/Leaky Bucket) with adaptive load shedding based on CPU and p99 latency.
  - Fail fast at ingress with `HTTP 429 Too Many Requests` or `503 Service Unavailable` plus `Retry-After` headers.
  - Enforce **client-side exponential backoff with randomized jitter** on `429`/`503` responses to prevent synchronized retry storms, and propagate **end-to-end deadlines/timeouts** so cancelled work is aborted instead of processed.
- **Observability & Alerting**:
  - Track queue fill percentages, producer-consumer rate delta ($\lambda - \mu$), consumer lag, and `429`/rejection rates in Prometheus/Grafana, and alert before saturation breaches SLA.

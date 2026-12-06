# Go Concurrency: Goroutines, Channels, Sync Primitives, and Context

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Dec 6, 2026                |
| Last Updated  | Dec 6, 2026                |

## References

- [Effective Go — Concurrency](https://go.dev/doc/effective_go#concurrency): Sharing memory by communicating, goroutines, and channels
- [Go sync Package Documentation](https://pkg.go.dev/sync): `WaitGroup` (including `Go`), `Mutex`, and no-copy rules
- [Go context Package Documentation](https://pkg.go.dev/context): Deadlines, cancellation signals, `Cause()`, and `WithValue` key guidelines
- [errors_and_control.md](./errors_and_control.md): Goroutine panic boundaries and `defer`/`recover`
- [types_interfaces_and_generics.md](./types_interfaces_and_generics.md): Zero-byte `struct{}` channel signals
- [networking_cli_and_system.md](./networking_cli_and_system.md): Concurrent TCP servers and `signal.NotifyContext`

## Description

Go's concurrency model pairs lightweight runtime-scheduled goroutines with typed channels, `select` multiplexing, `sync` primitives, and `context.Context` cancellation trees. This guide covers channel buffering and directionality, timers/tickers and rate limiters, worker pools, `WaitGroup`s, atomic/mutex vs. stateful-goroutine patterns, and context key pitfalls.

## Concepts

### 1. Goroutines and Channels

Goroutines (`go fn(...)`) run functions concurrently on the Go scheduler, while channels (`make(chan T)`) provide typed communication and synchronization pipes between them.

- **Unbuffered vs. Buffered Channels**:
  - **Unbuffered (`make(chan T)`)**: Both send (`ch <- v`) and receive (`<-ch`) block until the counterpart is ready, acting as a synchronization barrier.
  - **Buffered (`make(chan T, n)`)**: Sends succeed without blocking until the buffer holds `n` items.
- **Channel Directions**: Function parameters can restrict channels to send-only (`chan<- T`) or receive-only (`<-chan T`) at compile time.
- **Closing and Ranging**: `close(ch)` (always called by the sender, never the receiver) signals no more values will arrive; `v, more := <-ch` returns `more == false` once drained, and `for v := range ch` loops until closed.

```go
package main

import "fmt"

func ping(pings chan<- string, msg string) { pings <- msg }
func pong(pings <-chan string, pongs chan<- string) {
	pongs <- <-pings
}

func main() {
	pings := make(chan string, 1)
	pongs := make(chan string, 1)
	ping(pings, "passed message")
	pong(pings, pongs)
	close(pongs)

	for msg := range pongs {
		fmt.Println(msg)
	}
}

// Output:
// passed message
```

---

### 2. Multiplexing with `select`, Timeouts, and Non-Blocking Ops

`select` blocks until one of its channel cases is ready (choosing pseudo-randomly if multiple are ready), enabling timeouts and non-blocking operations via `default`.

- **Timeouts (`time.After`)**: Racing a work channel against `<-time.After(d)` prevents unbounded waits; buffer the work channel (`make(chan string, 1)`) so the worker goroutine does not leak if the timeout branch wins and nobody reads the result later.
- **Non-Blocking Ops (`default`)**: Adding a `default:` branch makes receives, sends, and multi-way selects return immediately if no channel is ready.

```go
package main

import (
	"fmt"
	"time"
)

func main() {
	c1 := make(chan string, 1)
	go func() {
		time.Sleep(200 * time.Millisecond)
		c1 <- "result"
	}()

	select {
	case res := <-c1:
		fmt.Println(res)
	case <-time.After(50 * time.Millisecond):
		fmt.Println("timeout")
	}

	messages := make(chan string)
	select {
	case msg := <-messages:
		fmt.Println("received:", msg)
	default:
		fmt.Println("no message available")
	}
}

// Output:
// timeout
// no message available
```

---

### 3. Timers, Tickers, and Rate Limiting

`time.Timer` fires once after a duration (and can be stopped early), while `time.Ticker` fires repeatedly and powers channel-based rate limiters.

- **Timers & Tickers**: `timer := time.NewTimer(d)` waits on `<-timer.C` and supports `timer.Stop()` before firing; `ticker := time.NewTicker(d)` emits periodic ticks until `ticker.Stop()`.
- **Basic vs. Bursty Rate Limiting**:
  - **Steady**: Block each request on `<-time.Tick(200 * time.Millisecond)` to cap throughput strictly at 1 request per interval.
  - **Bursty (Token Bucket)**: Pre-fill a buffered channel `make(chan time.Time, 3)` with initial tokens and refill it on a 200ms ticker so short bursts pass immediately while sustaining the long-term rate.

```go
package main

import (
	"fmt"
	"time"
)

func main() {
	burstyLimiter := make(chan time.Time, 3)
	for range 3 {
		burstyLimiter <- time.Now()
	}

	ticker := time.NewTicker(100 * time.Millisecond)
	defer ticker.Stop()
	go func() {
		for t := range ticker.C {
			select {
			case burstyLimiter <- t:
			default:
			}
		}
	}()

	for i := 1; i <= 4; i++ {
		<-burstyLimiter
		fmt.Println("request", i)
	}
}

// Output:
// request 1
// request 2
// request 3
// request 4
```

---

### 4. Worker Pools and `sync.WaitGroup`

Fixed-size worker pools fan out jobs over a shared `jobs` channel and collect outputs on `results`, while `sync.WaitGroup` coordinates completion across dynamic goroutines.

- **Worker Pool Pattern**: Spawn `N` worker goroutines ranging over `jobs <-chan int`, push jobs and `close(jobs)` from the producer, and read `numJobs` replies from `results`.
- **`sync.WaitGroup` & `wg.Go` (Go 1.25+)**:
  - `wg.Go(func() { ... })` automatically increments the counter, launches the goroutine, and calls `Done()` when the function returns.
  - Always pass a `WaitGroup` by pointer (`*sync.WaitGroup`), never by value.
  - `WaitGroup` has no built-in error return; use `golang.org/x/sync/errgroup` when worker errors must propagate.

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	var wg sync.WaitGroup
	for i := 1; i <= 3; i++ {
		wg.Go(func() {
			fmt.Println("worker done:", i)
		})
	}
	wg.Wait()
}

// Output (order varies):
// worker done: 3
// worker done: 1
// worker done: 2
```

---

### 5. Shared-Memory vs. Communicating-State Patterns

Go offers low-level atomic counters and mutexes for shared memory alongside the idiomatic "share memory by communicating" stateful-goroutine pattern.

| Approach           | Mechanism                         | Best Fit                                   | Key Rule / Gotcha                                 |
| :----------------- | :-------------------------------- | :----------------------------------------- | :------------------------------------------------ |
| `sync/atomic`      | `atomic.Uint64` (`Add`, `Load`)   | Simple counters and lock-free flags        | Zero-value usable; no locks needed                |
| `sync.Mutex`       | `mu.Lock()` / `defer mu.Unlock()` | Guarding shared structs or maps            | Zero-value usable; **never copy** after first use |
| Stateful Goroutine | Single owner goroutine + channels | Complex state owned by one loop (`select`) | Avoids explicit locks; higher channel overhead    |

```mermaid
flowchart LR
    Readers["Reader Goroutines"] -- "readOp{key, resp}" --> Owner["Owner Goroutine (select loop + private map)"]
    Writers["Writer Goroutines"] -- "writeOp{key, val, resp}" --> Owner
    Owner -- "resp <- val" --> Readers
    Owner -- "resp <- true" --> Writers
```

```go
package main

import (
	"fmt"
	"sync"
	"sync/atomic"
)

type Container struct {
	mu       sync.Mutex
	counters map[string]int
}

func (c *Container) inc(name string) {
	c.mu.Lock()
	defer c.mu.Unlock()
	c.counters[name]++
}

func main() {
	var ops atomic.Uint64
	c := Container{counters: map[string]int{"a": 0}}
	var wg sync.WaitGroup

	for range 10 {
		wg.Go(func() {
			ops.Add(1)
			c.inc("a")
		})
	}
	wg.Wait()
	fmt.Println("ops:", ops.Load(), "a:", c.counters["a"])
}

// Output:
// ops: 10 a: 10
```

---

### 6. `context.Context` Cancellation and Key-Collision Pitfall

`context.Context` carries deadlines, cancellation signals (`Done()`, `Err()`, `context.Cause`), and request-scoped values across API and goroutine boundaries.

- **Cancellation (`Done()` / `Err()`)**: HTTP servers expose `req.Context()`; handlers select on `<-ctx.Done()` to abort work immediately if a client disconnects or a deadline expires.
- **Empty-Struct Key Collision Trap**:
  - In Go, **all instances of a zero-sized type compare equal** (`type contextKey struct{}` -> `userIDKey == tenantIDKey` is **`true`**!).
  - Storing multiple keys of the same empty struct type (`userIDKey`, `tenantIDKey`) via `context.WithValue` causes later values to shadow earlier ones during `ctx.Value(...)` lookup.
  - **Fix**: Give each key its own distinct unexported type (e.g., `type userKey struct{}`, `type tenantKey struct{}`) or use non-zero values (such as distinct `int` constants on an unexported type).

```go
package main

import (
	"context"
	"fmt"
)

type sharedEmptyKey struct{}

var (
	userIDKey   = sharedEmptyKey{}
	tenantIDKey = sharedEmptyKey{}
)

type userKeyType struct{}
type tenantKeyType struct{}

func main() {
	// Trap: both variables have identical empty struct type -> equal!
	fmt.Println("same empty struct equal?:", userIDKey == tenantIDKey)

	ctx := context.WithValue(context.Background(), tenantIDKey, "tenant_999")
	ctx = context.WithValue(ctx, userIDKey, "user_123")
	fmt.Println("lookup tenantIDKey (collides!):", ctx.Value(tenantIDKey))

	// Safe: distinct unexported struct types never collide
	safeCtx := context.WithValue(context.Background(), tenantKeyType{}, "tenant_999")
	safeCtx = context.WithValue(safeCtx, userKeyType{}, "user_123")
	fmt.Println("safe lookup tenantKeyType:", safeCtx.Value(tenantKeyType{}))
}

// Output:
// same empty struct equal?: true
// lookup tenantIDKey (collides!): user_123
// safe lookup tenantKeyType: tenant_999
```

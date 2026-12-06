# Rust Async/Await: Lazy Futures, Pin/Unpin, and Streams

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Dec 6, 2026                |
| Last Updated  | Dec 6, 2026                |

## References

- [The Rust Programming Language — Chapter 17: Fundamentals of Asynchronous Programming](https://doc.rust-lang.org/book/ch17-00-async-await.html): `Future`, `async`/`await`, concurrency combinators, `Stream`, `Pin`, and `Unpin`
- [rust_book.md](./rust_book.md): Ordered reading map across all Rust Book chapters
- [concurrency.md](./concurrency.md): OS threads, `mpsc` channels, `Arc<Mutex<T>>`, and `Send`/`Sync`
- [smart_pointers.md](./smart_pointers.md): `Box<T>` heap pinning and `Drop`
- [async.md](../python/async.md): Contrasting Python `asyncio` coroutines and `Future` behavior with Rust
- [async.md](../javascript/async.md): Contrasting JavaScript eager `Promise` / microtask execution with Rust lazy futures

## Description

Rust's `async`/`await` compiles asynchronous functions into lazy, zero-allocation state machines implementing `Future`, driven cooperatively by external runtimes (like Tokio or `trpl`). This guide covers Chapter 17 of the Rust Book (Edition 2024), explaining pull-based `poll`, `Waker`, why `Pin`/`Unpin` exist for self-referential state machines, and `Stream`s.

## Concepts

### 1. Lazy Pull-Based Futures (vs. Go / Python / JavaScript)

Unlike JavaScript `Promise`s or Go goroutines, calling a Rust `async fn` does zero work until polled via `.await` or spawned on an executor.

| Language   | Model                  | Execution Start                      | Cancellation Semantics                                               |
| :--------- | :--------------------- | :----------------------------------- | :------------------------------------------------------------------- |
| Rust       | Pull-based `Future`    | **Lazy** (on `.await` / spawn)       | **Drop the `Future`** (stops at next `.await`, deterministic `Drop`) |
| Go         | Runtime goroutines     | **Eager** (`go fn()`)                | Cooperative via `context.Context`                                    |
| Python     | Coroutine + event loop | Lazy until `await`/`create_task`     | `task.cancel()` injects `CancelledError`                             |
| JavaScript | Push-based `Promise`   | **Eager** (sync prefix runs at call) | No built-in cancellation (uses `AbortController`)                    |

---

### 2. `Future::poll` and the `Waker` Cycle

Rust includes the `Future` trait in `std::future::Future`, while third-party runtimes provide the event-loop executor that polls futures to completion.

```rust
use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll};

struct ReadyValue(i32);

impl Future for ReadyValue {
    type Output = i32;

    fn poll(self: Pin<&mut Self>, _cx: &mut Context<'_>) -> Poll<Self::Output> {
        Poll::Ready(self.0)
    }
}

async fn double_ready() -> i32 {
    let v = ReadyValue(21).await;
    v * 2
}

// Requires an async runtime (e.g., `tokio::main` or `trpl::run`) to poll `double_ready()` to 42
```

- **How Polling Works**: The executor calls `poll(Pin<&mut Self>, cx)`:
  - If data is ready, it returns `Poll::Ready(output)`.
  - If blocked on I/O or a timer, it clones `cx.waker()`, arranges for the OS/timer to call `waker.wake()` when ready, and returns `Poll::Pending`—yielding the thread to other tasks without busy-looping.

```mermaid
stateDiagram-v2
    [*] --> Created: "Call async fn (zero work done)"
    Created --> Polling: "Executor calls Future::poll(Pin<&mut Self>, cx)"
    Polling --> Waiting: "Poll::Pending (register cx.waker())"
    Waiting --> Polling: "waker.wake() schedules re-poll"
    Polling --> [*]: "Poll::Ready(Output)"
```

---

### 3. Compiler State Machines and Why `Pin<P>` / `Unpin` Exist

Rust compiles an `async` block into an anonymous `enum` state machine—and `Pin` exists solely because holding references across `.await` makes that state machine self-referential.

- **The Self-Referential Hazard**:
  - Suppose an `async` block creates `let data = String::from("hi");` and holds `let slice = &data;` across `something().await;`.
  - In the compiler-generated state machine struct, field `slice` stores a raw memory address pointing to sibling field `data` inside the **same struct**.
  - If you later moved that `Future` struct to a new stack/heap address, `data` would move while `slice` still pointed at the old address—causing a **dangling pointer**.
- **How `Pin<P>` & `Unpin` Solve It**:
  - `Pin<P>` (created with `Box::pin(fut)` on the heap or `std::pin::pin!(fut)` on the stack) wraps a pointer `P` and forbids moving or getting `&mut T` to the inner `!Unpin` value once pinned.
  - Most normal types (without internal self-references) automatically implement the `Unpin` marker trait, opting out of pinning restrictions so `Pin<&mut MyType>` can still be moved freely.

```text
Async fn body:                    Compiled State Machine (State1):
  let s = String::from("hi");       struct AsyncFnState1 {
  let r = &s;  <──────────────────┐     s: String,
  some_io().await;                └──── r: *const str  // Points into `self.s`!
  println!("{r}");                  }
                                    // Moving this struct after polling would dangle `r`!
```

---

### 4. Async Combinators, `Stream`s, and Tasks vs. OS Threads

Concurrency within a single async task uses combinators (`join!`, `select!`/`race`) and `Stream`s, while heavy CPU work still belongs on OS threads.

- **Joining vs. Racing Futures**:
  - `join!` (e.g., `tokio::join!` / `trpl::join!`): Polls multiple futures concurrently on the same task until **all** complete.
  - Racing / `select!`: Polls multiple futures concurrently and cancels the remaining losers by **dropping** them as soon as the first future returns `Poll::Ready`.
- **`Stream` (Async `Iterator`)**: While `Future` yields one eventual value (`Output`), `Stream` (`poll_next` returning `Poll<Option<Self::Item>>`) yields an asynchronous sequence of values over time (processable with `while let Some(item) = stream.next().await`).
- **Async Tasks vs. OS Threads**:
  - **Async tasks**: Best for high-concurrency I/O-bound workloads (thousands of sockets/timers multiplexed on a few threads).
  - **OS threads (`spawn_blocking`)**: Required for CPU-intensive computation or blocking syscalls—calling `std::thread::sleep` or synchronous file/network I/O inside an `async fn` stalls the entire executor worker thread and starves sibling tasks.
- **Never Hold `std::sync::MutexGuard` Across `.await`**:
  - `std::sync::MutexGuard` is `!Send` (locks must unlock on the same OS thread that locked them). Holding one across `.await` fails multi-threaded `tokio::spawn` compilation (`future cannot be sent between threads safely`) and can deadlock an executor thread.
  - **Fix**: Limit the synchronous lock to an inner `{ ... }` block so the guard drops _before_ `.await`, or use a runtime's async mutex (`tokio::sync::Mutex`) only when a lock truly must span I/O.

```rust
use std::sync::{Arc, Mutex};

async fn update_and_send(state: Arc<Mutex<Vec<String>>>, msg: String) {
    // 1. Acquire sync Mutex inside a tight block so MutexGuard drops BEFORE .await
    let snapshot_len = {
        let mut guard = state.lock().expect("mutex not poisoned");
        guard.push(msg);
        guard.len()
    }; // `guard` dropped here -> Future remains `Send`

    // 2. Safe to `.await` now without holding the OS mutex
    println!("len before await={snapshot_len}");
}
```

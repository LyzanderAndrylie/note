# Rust Fearless Concurrency: Threads, Channels, Mutexes, and Send/Sync

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Dec 6, 2026                |
| Last Updated  | Dec 6, 2026                |

## References

- [The Rust Programming Language — Chapter 16: Fearless Concurrency](https://doc.rust-lang.org/book/ch16-00-concurrency.html): OS threads, `mpsc` channels, `Arc<Mutex<T>>`, and `Send`/`Sync`
- [rust_book.md](./rust_book.md): Ordered reading map across all Rust Book chapters
- [smart_pointers.md](./smart_pointers.md): `Rc<T>` vs. `Arc<T>`, `RefCell<T>` vs. `Mutex<T>`, and RAII `Drop`
- [async.md](./async.md): Cooperative async tasks vs. OS threads
- [unsafe_and_advanced.md](./unsafe_and_advanced.md): Implementing `unsafe trait` (`Send` / `Sync`)

## Description

Rust brings compile-time ownership and borrow rules to concurrent programming—eliminating data races before code ever runs via `move` closures, ownership-transferring `mpsc` channels, data-wrapping `Mutex<T>`, and the `Send`/`Sync` marker traits. This guide covers Chapter 16 of the Rust Book, including `std::thread::scope`.

## Concepts

### 1. OS Threads, `move` Closures, and `thread::scope`

Rust uses 1:1 OS threads via `std::thread::spawn`, requiring explicit `move` for detached threads or `thread::scope` for safely borrowing local stack variables.

- **`thread::spawn(move || ...)`**:
  - Detached spawned threads can outlive the spawning function, so closures must own captured values (`move`) and satisfy `'static`.
  - When `main()` exits, all non-joined spawned threads are terminated immediately—call `handle.join()` to wait for completion.
- **Scoped Threads (`std::thread::scope`)**: Guarantees all spawned threads finish before `scope(...)` returns, allowing threads to borrow non-`'static` local stack variables directly without `Arc` or cloning.

```rust
use std::thread;

fn main() {
    let data = vec![10, 20, 30];

    // Scoped threads can borrow `data` without Arc or `move` cloning
    thread::scope(|s| {
        s.spawn(|| println!("thread 1 sees len={}", data.len()));
        s.spawn(|| println!("thread 2 sees first={}", data[0]));
    }); // Automatically joins all scoped threads here

    println!("back on main: data={data:?}");
}

// Output (thread order varies):
// thread 1 sees len=3
// thread 2 sees first=10
// back on main: data=[10, 20, 30]
```

---

### 2. Message Passing with `mpsc` Channels

`std::sync::mpsc` (multiple producer, single consumer) transfers **ownership** of messages across threads, preventing post-send mutation races at compile time.

- **Ownership Transfer on `send`**: Calling `tx.send(val)` moves `val` into the channel—attempting to read or mutate `val` in the sender afterward fails to compile (`E0382`), unlike Go channels where sending a pointer leaves shared mutable access.
- **Multiple Producers & Iteration**: Clone transmitters with `let tx2 = tx.clone();`. Iterating `for msg in rx` blocks until **all** `tx` handles are dropped (if one `tx` stays alive in `main`, `for msg in rx` waits forever!).

```rust
use std::sync::mpsc;
use std::thread;

fn main() {
    let (tx, rx) = mpsc::channel();
    let tx2 = tx.clone();

    thread::spawn(move || {
        let msg = String::from("from worker 1");
        tx.send(msg).expect("receiver open");
        // println!("{msg}"); // E0382: `msg` moved into channel
    });

    thread::spawn(move || {
        tx2.send(String::from("from worker 2")).expect("receiver open");
    });

    for received in rx {
        println!("got: {received}");
    }
}

// Output (order varies):
// got: from worker 1
// got: from worker 2
```

---

### 3. Shared State with `Arc<Mutex<T>>`

In contrast to Go's standalone `sync.Mutex` (which relies on programmer discipline to lock before reading a variable), Rust's `Mutex<T>` **owns and wraps `T`** so the type system makes unlocked access impossible.

- **Locking & RAII Unlock**: `let mut guard = counter.lock().expect("not poisoned");` returns a `MutexGuard<T>` smart pointer (`Deref`/`DerefMut`) that automatically releases the lock on `Drop`.
- **Why `Arc<Mutex<T>>`?**: `Rc<T>` uses non-atomic reference counting (`!Send`) and fails to compile across threads; `Arc<T>` uses atomic reference counting safely.
- **Poisoning & Deadlocks**: If a thread panics while holding a lock, `.lock()` returns `Err(PoisonError)` to warn subsequent threads of potentially inconsistent state. Note: Rust guarantees **no data races**, but **cannot prevent logic deadlocks** (e.g., locking two mutexes in opposite orders).

```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let counter = Arc::new(Mutex::new(0));
    let mut handles = Vec::new();

    for _ in 0..4 {
        let counter_ref = Arc::clone(&counter);
        handles.push(thread::spawn(move || {
            let mut num = counter_ref.lock().expect("mutex not poisoned");
            *num += 1;
        })); // MutexGuard drops and unlocks automatically here
    }

    for h in handles {
        h.join().expect("thread finished");
    }

    println!("final={}", *counter.lock().expect("mutex not poisoned"));
}

// Output:
// final=4
```

---

### 4. `Send` and `Sync` Marker Traits

Concurrency safety in Rust is encoded in two compiler-enforced marker traits rather than baked into language keywords.

| Marker Trait | Exact Meaning                                  | Key Examples                                                         |
| :----------- | :--------------------------------------------- | :------------------------------------------------------------------- |
| `Send`       | Ownership of `T` can move to another thread    | Almost all types (`i32`, `String`, `Arc<T>`); **`Rc<T>` is `!Send`** |
| `Sync`       | Safe to share `&T` across threads (`&T: Send`) | `i32`, `Arc<T>`, **`Mutex<T>`**; **`RefCell<T>` is `!Sync`**         |

- **Automatic Composition**: Any struct whose fields are all `Send` / `Sync` automatically implements `Send` / `Sync`.
- **Why `Mutex<T>` Upgrades `T: Send` → `Sync`**: Even if `T` is not `Sync` (for example `RefCell` or an unsynchronized counter), `Mutex<T>` serializes access to one thread at a time, making `Mutex<T>: Sync` whenever `T: Send`.
- **Manual Implementation Is `unsafe`**: Implementing `Send` or `Sync` yourself (e.g., around raw pointers) requires `unsafe impl`, promising the compiler you upheld thread-safety invariants manually.

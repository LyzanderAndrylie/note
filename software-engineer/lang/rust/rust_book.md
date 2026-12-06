# The Rust Programming Language — Reading Order and Study Map

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Dec 6, 2026                |
| Last Updated  | Dec 6, 2026                |

## References

- [The Rust Programming Language](https://doc.rust-lang.org/book/): Official Rust Book (Edition 2024) covering Chapters 1–21
- [fundamentals.md](./fundamentals.md): Cargo, mutability, shadowing, types, overflow, and expressions (Ch 1–3)
- [ownership_and_borrowing.md](./ownership_and_borrowing.md): Stack vs. heap, move/`Copy`/`Drop`, NLL borrowing, and slices (Ch 4)
- [structs_enums_and_patterns.md](./structs_enums_and_patterns.md): Structs, partial moves, `Option<T>`, and pattern matching (Ch 5, 6, 19)
- [modules_and_cargo.md](./modules_and_cargo.md): Module tree, visibility, Cargo workspaces/profiles, and tests (Ch 7, 11, 14)
- [collections_and_errors.md](./collections_and_errors.md): `Vec`, UTF-8 `String`, `HashMap`, `panic!`, `Result`, `?`, and CLI/File I/O (Ch 8, 9, 12)
- [generics_traits_and_lifetimes.md](./generics_traits_and_lifetimes.md): Monomorphization, traits, orphan rule, `dyn`, and lifetimes (Ch 10, 18)
- [closures_and_iterators.md](./closures_and_iterators.md): Closure capture (`Fn`/`FnMut`/`FnOnce`) and lazy `Iterator`s (Ch 13)
- [smart_pointers.md](./smart_pointers.md): `Box`, `Deref`/`Drop`, `Rc`, `RefCell`, and `Weak` cycle breaking (Ch 15)
- [concurrency.md](./concurrency.md): OS threads, `thread::scope`, `mpsc`, `Arc<Mutex<T>>`, `Send`/`Sync`, and TCP `ThreadPool` (Ch 16, 21)
- [async.md](./async.md): Lazy `Future`s, `poll`/`Waker`, `Pin`/`Unpin`, combinators, and `Stream`s (Ch 17)
- [unsafe_and_advanced.md](./unsafe_and_advanced.md): Five `unsafe` superpowers, advanced traits/types (`!`, `?Sized`), and macros (Ch 20)

## Description

This index maps the recommended reading order across the 11 Rust language notes aligned with _The Rust Programming Language_ (Edition 2024). It is organized sequentially so each note builds directly on the ownership, type-system, and concurrency invariants established in earlier files.

## Concepts

### 1. Recommended Reading Order (Chapters 1–21)

Read the notes in order from Step 1 to Step 11. The book's three project chapters are integrated directly where their patterns apply (Ch 2 Guessing Game in Steps 1–2, Ch 12 CLI/File I/O in Step 5, and Ch 21 Multithreaded Web Server/ThreadPool in Step 9).

| Step | Document                                                               | Book Chapters | Core Mental Shift to Master                                                            |
| :--- | :--------------------------------------------------------------------- | :------------ | :------------------------------------------------------------------------------------- |
| 1    | [fundamentals.md](./fundamentals.md)                                   | Ch 1–3        | Immutable defaults, shadowing, debug vs. release overflow, expression `;` rule         |
| 2    | [ownership_and_borrowing.md](./ownership_and_borrowing.md)             | Ch 4          | Stack vs. heap allocator, single-owner moves, `&` XOR `&mut`, NLL, slices              |
| 3    | [structs_enums_and_patterns.md](./structs_enums_and_patterns.md)       | Ch 5, 6, 19   | Partial moves (`..user1`), tagged unions + `Option<T>`, match ergonomics, patterns     |
| 4    | [modules_and_cargo.md](./modules_and_cargo.md)                         | Ch 7, 11, 14  | Explicit `mod` tree, private-by-default rules, workspaces, features, 3 test tiers      |
| 5    | [collections_and_errors.md](./collections_and_errors.md)               | Ch 8, 9, 12   | Reallocation safety, UTF-8 non-indexing, `Result` + `?`, turbofish, CLI & buffered I/O |
| 6    | [generics_traits_and_lifetimes.md](./generics_traits_and_lifetimes.md) | Ch 10, 18     | Monomorphization, derivable/conversion traits, static vs. `dyn`, `'a` lifetimes        |
| 7    | [closures_and_iterators.md](./closures_and_iterators.md)               | Ch 13         | Capture escalation (`Fn`/`FnMut`/`FnOnce`), `iter()` vs. `into_iter()`                 |
| 8    | [smart_pointers.md](./smart_pointers.md)                               | Ch 15         | `Box<T>`, `Deref`/`Drop`, runtime `RefCell<T>`, `Rc`, breaking cycles (`Weak`)         |
| 9    | [concurrency.md](./concurrency.md)                                     | Ch 16, 21     | `thread::scope`, `mpsc`, `Arc<Mutex<T>>`, `Send`/`Sync`, `LazyLock`, TCP `ThreadPool`  |
| 10   | [async.md](./async.md)                                                 | Ch 17         | Lazy `Future::poll`, self-referential `Pin`/`Unpin`, `Stream`s, `!Send` `MutexGuard`   |
| 11   | [unsafe_and_advanced.md](./unsafe_and_advanced.md)                     | Ch 20         | Five `unsafe` superpowers, associated types, `!` & `?Sized`, `fn`, macros              |

---

### 2. Concept Dependency Flow

Each stage unlocks the invariants needed by the next layer of the language.

```mermaid
flowchart TD
    S1["1. fundamentals.md (Ch 1-3)"] --> S2["2. ownership_and_borrowing.md (Ch 4)"]
    S2 --> S3["3. structs_enums_and_patterns.md (Ch 5, 6, 19)"]
    S3 --> S4["4. modules_and_cargo.md (Ch 7, 11, 14)"]
    S3 --> S5["5. collections_and_errors.md (Ch 8, 9, 12)"]
    S5 --> S6["6. generics_traits_and_lifetimes.md (Ch 10, 18)"]
    S6 --> S7["7. closures_and_iterators.md (Ch 13)"]
    S6 --> S8["8. smart_pointers.md (Ch 15)"]
    S7 --> S9["9. concurrency.md (Ch 16, 21)"]
    S8 --> S9
    S9 --> S10["10. async.md (Ch 17)"]
    S6 --> S11["11. unsafe_and_advanced.md (Ch 20)"]
    S9 --> S11
```

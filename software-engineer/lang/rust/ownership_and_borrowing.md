# Rust Ownership, Stack vs. Heap Memory, Borrowing, and Slices

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Dec 6, 2026                |
| Last Updated  | Dec 6, 2026                |

## References

- [The Rust Programming Language — Chapter 4: Understanding Ownership](https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html): Stack vs. heap, move semantics, borrowing, NLL, and slices
- [rust_book.md](./rust_book.md): Ordered reading map across all Rust Book chapters
- [fundamentals.md](./fundamentals.md): Cargo, mutability, shadowing, scalar types, and expressions
- [structs_enums_and_patterns.md](./structs_enums_and_patterns.md): Partial moves in structs and enum pattern matching
- [smart_pointers.md](./smart_pointers.md): Escaping single ownership with `Box`, `Rc`, and `RefCell`

## Description

Chapter 4 is the core of Rust: instead of a garbage collector or manual `free()`, the compiler enforces single ownership, move/`Copy` semantics, and exclusive-XOR-shared borrowing over stack and heap memory. Understanding how the stack, heap allocator, Non-Lexical Lifetimes (NLL), and slices interact explains almost every borrow-checker error.

## Concepts

### 1. Stack vs. Heap and the Memory Allocator

Knowing how the stack and heap behave in hardware explains why fixed-size primitives copy trivially while growable heap buffers must move or explicitly clone.

- **The Stack (LIFO, Compile-Time Known Size)**:
  - Stores function call frames and local variables in strict Last-In, First-Out order.
  - Pushing and popping is just moving the stack pointer—no searching, no metadata bookkeeping—and stays hot in CPU L1/L2 cache.
  - Constraint: every type placed directly on the stack **must have a known, fixed size at compile time**.
- **The Heap (Allocator-Managed, Runtime/Growable Size)**:
  - Stores data whose size is unknown at compile time or that grows (like `String` or `Vec<T>`).
  - Allocating calls the **memory allocator**, which searches free memory blocks for a large enough chunk, marks it in-use, and returns a pointer—that pointer itself sits on the stack.
  - Accessing heap data requires pointer indirection (following the pointer into main memory), making allocation and access slower than stack frames.
- **`String` Memory Layout & Double-Free Prevention**:
  - A `String` has a 3-word stack header `(ptr, len, capacity)` pointing to a heap byte buffer.
  - If `let s2 = s1` merely copied the 3-word stack header, both `s1` and `s2` would try to free the same heap buffer on scope exit (**double-free corruption**). Rust prevents this by **moving** ownership to `s2` and marking `s1` uninitialized at compile time (`E0382`); `.clone()` allocates a fresh heap copy when you genuinely want two independent buffers.

```mermaid
flowchart LR
    subgraph Move ["Move: let s2 = s1 (s1 invalidated)"]
        S1["s1 Stack Header (INVALIDATED)"]
        S2["s2 Stack Header: ptr, len, cap"] --> HeapA["Heap Buffer: 'hello'"]
    end

    subgraph Clone ["Deep Copy: let s2 = s1.clone()"]
        C1["s1 Stack Header"] --> HeapB["Heap Buffer 1: 'hello'"]
        C2["s2 Stack Header"] --> HeapC["Heap Buffer 2: 'hello'"]
    end
```

---

### 2. Ownership Rules, Move, `Copy`, and `Drop`

Every value has one owner; assigning or passing a non-`Copy` value transfers ownership, and `Drop` frees backing resources deterministically at scope exit.

- **Three Ownership Rules**: (1) Every value has an owner; (2) only one owner exists at a time; (3) when the owner leaves scope, `drop` runs automatically.
- **Reassignment Drops Immediately**: Overwriting a `mut` `String` (`s = String::from("ahoy")`) drops `"hello"`'s heap buffer right away before binding `"ahoy"`.
- **`Copy` vs. `Drop`**:
  - Stack-only fixed types (`i32`, `bool`, `char`, `f64`, `&T`, tuples of `Copy` types) implement `Copy`: assignment copies bits on the stack and leaves both variables valid.
  - Any type with a custom `Drop` implementation (or containing a heap-owning field like `String`) **cannot** be `Copy`.
- **Function Calls Move Too**: Passing `s` into `takes_ownership(s)` moves ownership just like `let s2 = s`—requiring you to either return ownership back or borrow via `&`.

```rust
fn main() {
    // 1. Move invalidates s1 (What fails: println!("{s1}") -> E0382 borrow of moved value)
    let s1 = String::from("hello");
    let s2 = s1;

    // 2. Explicit deep clone keeps both owners independent
    let s3 = s2.clone();
    println!("s2={s2}, s3={s3}");

    // 3. Reassignment drops the old heap allocation immediately
    let mut s = String::from("hello");
    s = String::from("ahoy");
    println!("reassigned={s}");

    // 4. Copy types duplicate on the stack without invalidating the source
    let x = 5;
    makes_copy(x);
    println!("x still valid={x}");

    takes_ownership(s3);
    // s3 is dropped at the end of takes_ownership
}

fn takes_ownership(some_string: String) {
    println!("consumed={some_string}");
}

fn makes_copy(some_integer: i32) {
    println!("copied={some_integer}");
}

// Output:
// s2=hello, s3=hello
// reassigned=ahoy
// copied=5
// x still valid=5
// consumed=hello
```

---

### 3. References, Aliasing Rules, and Non-Lexical Lifetimes (NLL)

Borrowing passes access (`&T` or `&mut T`) without transferring ownership, enforcing compile-time aliasing rules that prevent data races and iterator invalidation.

- **Exclusive XOR Shared Rule**: At any instant, a value may have **either** one `&mut T` **or** any number of `&T`, never both simultaneously.
- **Non-Lexical Lifetimes (NLL)**: A reference's active borrow ends at its **last point of use**, not the closing `}` of its scope—allowing a `&mut` borrow right after the last read of prior `&` borrows.
- **Dangling References Are Impossible**: Returning `&s` to a local `String` that drops on function exit fails to compile (`E0106: missing lifetime specifier`); return the owned `String` instead.

| Borrow Pattern                 | Valid? | Error / Reason                                      |
| :----------------------------- | :----- | :-------------------------------------------------- |
| Multiple `&T`                  | Yes    | Shared read-only access is alias-safe               |
| Two `&mut T` overlapping       | No     | `E0499` (prevents unsynchronized concurrent writes) |
| `&T` and `&mut T` overlapping  | No     | `E0502` (prevents reading torn/reallocated memory)  |
| `&T` last used before `&mut T` | Yes    | NLL ends `&T` borrow at its last usage              |
| Returning `&local_var`         | No     | `E0106` (would dangle after local stack frame pops) |

```rust
fn main() {
    let mut s = String::from("hello");

    // Multiple shared borrows are valid together
    let r1 = &s;
    let r2 = &s;
    println!("{r1} and {r2}");
    // NLL: r1 and r2 are never used below, so their immutable borrows end here

    // Exclusive mutable borrow succeeds immediately afterward
    let r3 = &mut s;
    r3.push_str(", world");
    println!("{r3}");
}

// What fails -> Fix:
// fn dangle() -> &String { let s = String::from("hi"); &s } // E0106: `s` dropped at end of fn
fn no_dangle() -> String {
    String::from("hi") // Moves ownership out to caller safely
}

// Output:
// hello and hello
// hello, world
```

---

### 4. Slices (`&str` and `&[T]`)

A slice is a two-word fat pointer `(ptr, len)` borrowing a contiguous subrange of a `String` or array/vector without allocating.

- **Why Slices Beat Indices**: Storing an integer word-end index (`let word = first_word_idx(&s)`) goes stale if `s.clear()` empties `s`. Returning `&str` ties the slice's lifetime to `s`, so the compiler **rejects `s.clear()`** (`E0502`) while `word` is still in use.
- **Idiomatic Parameter Choice (`&str` vs. `&String`, `&[T]` vs. `&Vec<T>`)**: Writing `fn first_word(s: &str) -> &str` accepts `&String` (via deref coercion), partial slices (`&s[0..5]`), and string literals (`&'static str`).

```rust
fn first_word(s: &str) -> &str {
    let bytes = s.as_bytes();

    for (i, &item) in bytes.iter().enumerate() {
        if item == b' ' {
            return &s[0..i];
        }
    }

    &s[..]
}

fn main() {
    let mut s = String::from("hello world");
    let word = first_word(&s);

    // s.clear(); // E0502: cannot borrow `s` as mutable because `word` borrows it immutably
    println!("first word: {word}");

    // NLL: `word` is no longer used, so mutating `s` is now allowed
    s.clear();
    println!("after clear: '{s}'");

    // String literals and array slices work identically
    println!("literal word: {}", first_word("rust guide"));
    let a = [1, 2, 3, 4, 5];
    println!("array slice: {:?}", &a[1..3]);
}

// Output:
// first word: hello
// after clear: ''
// literal word: rust
// array slice: [2, 3]
```

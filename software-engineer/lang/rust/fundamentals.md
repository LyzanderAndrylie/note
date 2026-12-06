# Rust Fundamentals: Cargo, Mutability, Shadowing, Types, and Expressions

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Dec 6, 2026                |
| Last Updated  | Dec 6, 2026                |

## References

- [The Rust Programming Language — Chapters 1–3](https://doc.rust-lang.org/book/ch03-00-common-programming-concepts.html): Getting started with Cargo, variables, data types, functions, and control flow
- [rust_book.md](./rust_book.md): Ordered reading map across all Rust Book chapters
- [ownership_and_borrowing.md](./ownership_and_borrowing.md): Stack vs. heap memory, move semantics, borrowing, and slices
- [structs_enums_and_patterns.md](./structs_enums_and_patterns.md): Structs, enums, `Option<T>`, and pattern matching

## Description

Rust combines zero-GC compile-time memory safety with immutable-by-default bindings, strict static typing, and expression-oriented control flow. This guide highlights the core language deltas from Go, Python, and TypeScript across Chapters 1–3 of the Rust Book (Edition 2024).

## Concepts

### 1. Mental Model Delta (Go / Python / TypeScript vs. Rust)

Coming from garbage-collected languages, five foundational shifts shape how you read and write Rust code.

| Concept        | Go / Python / TypeScript              | Rust (Edition 2024)                                |
| :------------- | :------------------------------------ | :------------------------------------------------- |
| Memory cleanup | Tracing GC / refcounting + GC         | Deterministic RAII (`Drop`) + single ownership     |
| Mutability     | Mutable by default (`let`/`var`)      | Immutable by default (`let` vs. `let mut`)         |
| Nullability    | `nil` / `None` / `null` & `undefined` | No null; explicit `Option<T>` (`Some(T)` / `None`) |
| Polymorphism   | Interfaces / duck typing / structural | Monomorphized generics (`<T>`) + traits (`dyn`)    |
| Error handling | Multiple returns (`err`) / Exceptions | Explicit `Result<T, E>` + `?` / `panic!`           |

---

### 2. Cargo Workflow and Edition 2024

Cargo unifies package management, builds, test execution, and compiler diagnostics (`cargo check`) in one toolchain.

- **`Cargo.toml` & `Cargo.lock`**: `Cargo.toml` declares metadata, `edition = "2024"`, and `[dependencies]`. Commit `Cargo.lock` for binary applications (reproducible builds) and omit it for libraries (let downstream binaries resolve compatible versions).
- **Essential Commands**:
  - `cargo check`: Runs type and borrow checking without emitting machine code (much faster than `build` during iteration).
  - `cargo run`: Compiles (debug profile, unoptimized + overflow checks) and runs the binary.
  - `cargo build --release`: Compiles with `opt-level = 3` into `target/release/`.

```toml
# Cargo.toml
[package]
name = "guessing_game"
version = "0.1.0"
edition = "2024"

[dependencies]
rand = "0.9"
```

---

### 3. Immutability, `const`, and Shadowing

Bindings cannot be mutated unless explicitly marked `mut`, while shadowing rebinds the same identifier with a potentially different type.

- **`let` vs. `let mut`**: Immutable `let` communicates that a value will not change; mutating it without `mut` is a compile error (`E0384`).
- **`const`**: Must carry an explicit type annotation (e.g., `const MAX_POINTS: u32 = 100_000;`), must evaluate to a compile-time constant expression, and can never be `mut`.
- **Shadowing (`let x = ...; let x = ...;`)**: Creates a brand-new variable rather than mutating in place—letting you transform and re-type a binding (such as parsing `&str` input into `u32`) while keeping the final binding immutable.

```rust
fn main() {
    let raw = " 42 ";

    // Shadowing changes type from &str -> u32 while staying immutable afterward
    let guess: u32 = raw.trim().parse().expect("valid unsigned integer");

    // Mutating `guess` now would fail at compile time (not declared `mut`)
    println!("Parsed guess: {guess}");
}

// Output:
// Parsed guess: 42
```

---

### 4. Scalar Types, Overflow Semantics, and Compound Types

Rust enforces explicit numeric conversions (no implicit `i32` → `i64` coercion) and treats integer overflow differently in debug vs. release builds.

- **Integers & Architecture Sizing**: `i8`..`i128`, `u8`..`u128`, plus pointer-sized `isize` / `usize` (used for collection lengths and indices).
- **Integer Overflow Pitfall**:
  - In **debug** builds, overflow (`255u8 + 1`) panics immediately.
  - In **`--release`** builds, Rust **does not panic**—it performs two's-complement wrapping (`255u8 + 1 == 0`)!
  - Use explicit intent methods when overflow is possible: `checked_add` (`Option`), `wrapping_add`, `overflowing_add`, or `saturating_add`.
- **Unicode `char` (4 Bytes)**: Single-quoted `'🦀'` is a 4-byte Unicode Scalar Value (unlike Go's `byte`/`rune` confusion or JS UTF-16 code units).
- **Tuples & Fixed Stack Arrays (`[T; N]`)**: Tuples group mixed types (`(i32, f64, bool)`); arrays have compile-time fixed length (`[i32; 5]`, `[0; 5]`) and **panic at runtime** on out-of-bounds access (never silent memory corruption).

```rust
fn main() {
    let max_byte: u8 = 255;

    // Explicit overflow handling independent of debug vs. --release mode
    println!("checked: {:?}", max_byte.checked_add(1));
    println!("wrapping: {}", max_byte.wrapping_add(1));
    println!("saturating: {}", max_byte.saturating_add(1));

    let pair = (10, '🦀');
    let fixed: [i32; 3] = [1, 2, 3];
    println!("pair=({}, {}), fixed={fixed:?}", pair.0, pair.1);
}

// Output:
// checked: None
// wrapping: 0
// saturating: 255
// pair=(10, 🦀), fixed=[1, 2, 3]
```

---

### 5. Expressions vs. Statements and Control Flow

Rust is expression-oriented: blocks, `if`, `match`, and `loop` all return values when their final expression omits a trailing semicolon.

- **Trailing Semicolon Rule**: Adding `;` turns an expression into a statement evaluating to `()` (unit). Functions with `-> i32` fail to compile if you put `;` on the final return expression (`mismatched types: expected i32, found ()`).
- **`if` & `loop` as Expressions**: `let status = if ok { 200 } else { 500 };` requires matching branch types; `loop { ... break val; }` returns `val` upon breaking.
- **Loop Labels**: Break or continue outer loops cleanly with `'outer: loop { ... break 'outer; }`.

```rust
fn add_one(x: i32) -> i32 {
    x + 1 // No semicolon -> expression returned from function
}

fn main() {
    let mut count = 0;

    let result = 'outer: loop {
        for step in 1..=3 {
            count += step;
            if count >= 5 {
                break 'outer add_one(count);
            }
        }
    };

    println!("result={result}");
}

// Output:
// result=6
```

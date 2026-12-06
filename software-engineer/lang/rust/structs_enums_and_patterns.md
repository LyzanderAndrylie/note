# Rust Structs, Enums, and Pattern Matching

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Dec 6, 2026                |
| Last Updated  | Dec 6, 2026                |

## References

- [The Rust Programming Language — Chapters 5, 6, 19](https://doc.rust-lang.org/book/ch05-00-structs.html): Structs, methods, enums, `Option`, `match`, and pattern refutability
- [rust_book.md](./rust_book.md): Ordered reading map across all Rust Book chapters
- [ownership_and_borrowing.md](./ownership_and_borrowing.md): Ownership, partial moves, borrowing, and slices
- [collections_and_errors.md](./collections_and_errors.md): `Vec<T>`, `String`, `HashMap<K, V>`, and `Result<T, E>`
- [generics_traits_and_lifetimes.md](./generics_traits_and_lifetimes.md): Lifetimes on structs (`'a`) and generic enums

## Description

Rust pairs structs (with per-field move tracking and `impl` blocks) with algebraic tagged-union enums (`Option<T>` instead of `null`) and exhaustive pattern matching. This guide covers Chapters 5, 6, and 19 of the Rust Book, including partial moves, `if let` / `let ... else`, and refutable vs. irrefutable patterns.

## Concepts

### 1. Structs, Partial Moves, and `impl` Methods

Structs support field-level ownership moves, nominal tuple/unit types, and `impl` blocks with automatic receiver referencing.

- **Three Struct Forms**:
  - **Named struct**: `struct User { active: bool, username: String, email: String }`. Mutability is on the binding (`let mut user1`), not individual fields.
  - **Tuple struct**: `struct Color(i32, i32, i32)` and `struct Point(i32, i32, i32)` are distinct nominal types—you cannot pass `Color` where `Point` is expected.
  - **Unit-like struct**: `struct AlwaysEqual;` takes zero bytes and exists solely to implement traits.
- **Struct Update Syntax (`..user1`) & Partial Moves**:
  - `User { username: String::from("bob"), ..user1 }` **moves** non-`Copy` fields taken from `user1` (`user1.email`), invalidating `user1.email` and preventing whole-struct `user1` use.
  - Fields explicitly overridden (`user1.username`) or `Copy` (`user1.active`) remain individually accessible on `user1`!
- **Borrowed Struct Fields Need Lifetimes**: Writing `username: &str` on `struct User` fails (`E0106`) unless annotated with a lifetime (`'a`).
- **`impl` Methods & `Debug`**:
  - Methods take `&self` (read), `&mut self` (mutate), or `self` (consume/transform); functions without `self` (e.g., `Rectangle::square(3) -> Self`) are associated constructors.
  - Rust automatically inserts `&`, `&mut`, or `*` when calling `rect.area()`.
  - `#[derive(Debug)]` enables `{:?}` / `{:#?}`; `dbg!(&rect)` prints file, line, and value to `stderr` while returning ownership.

```rust
#[derive(Debug)]
struct User {
    active: bool,
    username: String,
    email: String,
}

#[derive(Debug)]
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    fn square(size: u32) -> Self {
        Self { width: size, height: size }
    }

    fn area(&self) -> u32 {
        self.width * self.height
    }
}

fn main() {
    let user1 = User {
        active: true,
        username: String::from("alice"),
        email: String::from("alice@example.com"),
    };

    // Partial move: `email` moves into `user2`; `username` and `active` stay valid on `user1`
    let user2 = User {
        username: String::from("bob"),
        ..user1
    };

    // println!("{:?}", user1); // Error: `user1.email` was partially moved
    println!("user1.username={}, user1.active={}", user1.username, user1.active);
    println!("user2={user2:?}");

    let sq = Rectangle::square(5);
    println!("square={sq:?}, area={}", sq.area());
}

// Output:
// user1.username=alice, user1.active=true
// user2=User { active: true, username: "bob", email: "alice@example.com" }
// square=Rectangle { width: 5, height: 5 }, area=25
```

---

### 2. Enums (Algebraic Sum Types) and `Option<T>`

Unlike C/Go integer enums, Rust enums are tagged unions where each variant holds distinct payload types, eliminating `null` through `Option<T>`.

- **Heterogeneous Variants & `impl`**: `enum Message { Quit, Move { x: i32, y: i32 }, Write(String), ChangeColor(i32, i32, i32) }` replaces class hierarchies with one closed sum type and shared `impl Message` methods.
- **Why `Option<T>` Replaces `null`**: `enum Option<T> { None, Some(T) }` is a distinct type from `T`—the compiler forces you to unwrap or match `None` before treating it as `T`.

---

### 3. Exhaustive `match`, `if let`, `let ... else`, and `while let`

`match` forces compile-time exhaustiveness across every variant, while `if let` and `let ... else` handle single-pattern branches concisely.

- **`match`**: Evaluates top-to-bottom; forgetting any variant (or `None`) is a compile error. Use `_` or a catch-all variable to ignore remaining cases.
- **`if let`**: Concise sugar when you care about one variant and want to skip boilerplate `_ => ()`.
- **`let ... else`**: Binds variables in the current scope on match, or **must diverge** (`return`, `continue`, `break`, `panic!`) in the `else` block—ideal for early-return guards.
- **`while let`**: Loops as long as a pattern keeps matching (e.g., popping from a stack: `while let Some(top) = stack.pop()`).
- **Match Ergonomics & `.as_ref()`**: Matching a value by value (`match opt { Some(s) => ... }`) **moves** `s: String` out of `opt`, invalidating `opt`. Matching a reference (`match &opt { Some(s) => ... }`) automatically borrows `s: &String` without moving—and `opt.as_ref()` converts `&Option<T>` into `Option<&T>` for chaining combinators without taking ownership.

```rust
fn describe_even(opt: Option<i32>) {
    // Happy path stays unindented via let ... else
    let Some(n) = opt else {
        println!("got None");
        return;
    };

    match n {
        x if x % 2 == 0 => println!("{x} is even"),
        x => println!("{x} is odd"),
    }
}

fn main() {
    describe_even(Some(4));
    describe_even(None);

    // Match ergonomics: matching `&name` borrows `&String` instead of moving out
    let name = Some(String::from("Alice"));
    if let Some(n) = &name {
        println!("borrowed name={n}");
    }
    println!("name still usable: {name:?}");

    let mut stack = vec![1, 2];
    while let Some(top) = stack.pop() {
        print!("{top} ");
    }
    println!();
}

// Output:
// 4 is even
// got None
// borrowed name=Alice
// name still usable: Some("Alice")
// 2 1
```

---

### 4. Refutability and Pattern Syntax

Rust classifies patterns by whether they can fail to match, preventing partial matches in unconditional bindings like `let` and function parameters.

- **Irrefutable vs. Refutable**:
  - **Irrefutable** (always matches, e.g., `let (x, y) = (1, 2);`): Required by `let`, `for`, and function parameters. Passing `let Some(x) = opt;` fails to compile (`E0005`).
  - **Refutable** (can fail, e.g., `Some(x)`): Allowed in `if let`, `while let`, `let ... else`, and `match` arms.
- **Key Pattern Forms**:
  - `|` or-patterns (`1 | 2 => ...`), inclusive ranges (`1..=5 => ...`),
  - Struct/tuple destructuring (`Point { x, y: 0 }` or `Point { x, .. }` ignoring other fields),
  - Match guards (`Some(x) if x > 10`), and `@` bindings (`id @ 3..=7 => println!("in range: {id}")`) to test and bind simultaneously.

```rust
struct Point {
    x: i32,
    y: i32,
    z: i32,
}

enum Event {
    Click { id: i32 },
}

fn main() {
    let p = Point { x: 1, y: 0, z: 99 };
    match p {
        Point { x, y: 0, .. } => println!("on x-axis at x={x}"),
        Point { x, y, z } => println!("3D point ({x}, {y}, {z})"),
    }

    let ev = Event::Click { id: 5 };
    match ev {
        Event::Click { id: matched @ 1..=10 } => println!("low id={matched}"),
        Event::Click { id } => println!("other id={id}"),
    }
}

// Output:
// on x-axis at x=1
// low id=5
```

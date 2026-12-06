# Rust Generics, Traits, Dispatch, and Lifetimes

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Dec 6, 2026                |
| Last Updated  | Dec 6, 2026                |

## References

- [The Rust Programming Language — Chapters 10 & 18](https://doc.rust-lang.org/book/ch10-00-generics.html): Generics, traits, lifetimes, and `dyn Trait` trait objects
- [rust_book.md](./rust_book.md): Ordered reading map across all Rust Book chapters
- [ownership_and_borrowing.md](./ownership_and_borrowing.md): Borrowing, NLL, and slices
- [closures_and_iterators.md](./closures_and_iterators.md): `Fn*` traits and `Iterator`
- [unsafe_and_advanced.md](./unsafe_and_advanced.md): Associated types, supertraits, newtypes, and `?Sized`

## Description

Rust pairs monomorphized generics and compile-time trait bounds with optional runtime `dyn Trait` dispatch and lifetime parameters (`'a`) that link output borrows to input borrows. This guide covers Chapters 10 and 18 of the Rust Book, including the orphan rule, static vs. dynamic dispatch, and the three lifetime elision rules.

## Concepts

### 1. Generics and Zero-Cost Monomorphization

Generics (`struct Point<T>`, `enum Option<T>`, `fn largest<T: PartialOrd>(list: &[T]) -> &T`) compile into specialized concrete functions with zero runtime overhead.

- **Monomorphization**: At compile time, Rust generates separate machine code for each concrete type actually used (`Option<i32>`, `Option<f64>`), enabling inlining without runtime boxing or vtable indirection (unlike Go interfaces).
- **Trade-off**: Peak runtime speed in exchange for longer compile times and larger binaries when specialized over many types.

---

### 2. Traits, Bounds, Blanket Impls, and the Orphan Rule

Traits define shared interfaces with optional default method bodies, compile-time bounds (`impl Trait` / `where`), and coherence rules preventing conflicting implementations.

- **Bounds Syntax**:
  - `fn notify(item: &(impl Summary + Display))` (concise) vs. `fn notify<T: Summary + Display>(a: &T, b: &T)` (forces `a` and `b` to share the _same_ concrete type `T`).
  - `where` clauses keep complex signatures readable.
  - Returning `-> impl Summary` works **only** when every branch returns the exact same concrete type.
- **Conditional & Blanket Implementations**:
  - `impl<T: Display + PartialOrd> Pair<T> { fn cmp_display(&self) { ... } }` adds methods only when `T` satisfies bounds.
  - Blanket impls (`impl<T: Display> ToString for T`) implement a trait for every type satisfying another trait.
- **Orphan Rule (Coherence)**: You can write `impl Trait for Type` **only if either `Trait` or `Type` is defined in your crate**—preventing two dependencies from writing conflicting implementations for the same `(Trait, Type)` pair. (Bypass via the Newtype pattern in [unsafe_and_advanced.md](./unsafe_and_advanced.md).)

#### a. Standard Derivable and Conversion Traits

Structs do not automatically support equality, hashing, cloning, or default values—opt in via `#[derive(...)]` or explicit `impl` blocks.

| Trait                         | Purpose / Key Subtlety                                                                              |
| :---------------------------- | :-------------------------------------------------------------------------------------------------- |
| `Debug` vs. `Display`         | `Debug` (`{:?}`) is derivable for devs; `Display` (`{}`) is manual for user-facing text             |
| `Clone` vs. `Copy`            | `Clone` = explicit `.clone()`; `Copy` = implicit stack bitwise copy (requires `Clone`)              |
| `PartialEq` vs. `Eq` & `Hash` | `f64` implements `PartialEq` but **not** `Eq`/`Hash` because `NaN != NaN` (cannot be `HashMap` key) |
| `Default`                     | Provides `T::default()` zero/initial values (usable with `..Default::default()`)                    |
| `From<T>` / `Into<U>`         | Implement `From<T>` and get `Into<U>` for free via stdlib blanket impl; powers `?`                  |
| `AsRef<str>` / `AsRef<Path>`  | Accepts both owned (`String`, `PathBuf`) and borrowed (`&str`, `&Path`) inputs cleanly              |

---

### 3. Static Dispatch vs. Dynamic Dispatch (`dyn Trait`)

Choose between static monomorphized generics (fast, homogeneous) and `dyn Trait` fat pointers (flexible, heterogeneous collections).

| Dispatch Mode | Syntax                        | Memory & Call Cost                   | Collection Support                   |
| :------------ | :---------------------------- | :----------------------------------- | :----------------------------------- |
| Static        | `<T: Draw>` / `impl Draw`     | Zero (monomorphized & inlined)       | Homogeneous (`Vec<T>`)               |
| Dynamic       | `Box<dyn Draw>` / `&dyn Draw` | Fat pointer `(data_ptr, vtable_ptr)` | Heterogeneous (`Vec<Box<dyn Draw>>`) |

- **Dyn-Compatibility Rules**: A trait can be used as `dyn Trait` only if its methods do not return `Self` and do not introduce generic type parameters (because a vtable needs fixed, known method signatures).

```mermaid
flowchart LR
    Static["Static: draw_all<T: Draw>(T)"] --> Mono["Monomorphized: draw_all_Button & draw_all_SelectBox (inlined)"]
    Dyn["Dynamic: Box<dyn Draw>"] --> Fat["Fat Pointer: (data_ptr, vtable_ptr)"]
    Fat --> Data["Concrete Heap Struct"]
    Fat --> VTable["VTable: draw() fn pointer"]
```

```rust
trait Draw {
    fn draw(&self) -> &'static str;
}

struct Button;
impl Draw for Button {
    fn draw(&self) -> &'static str { "Button" }
}

struct SelectBox;
impl Draw for SelectBox {
    fn draw(&self) -> &'static str { "SelectBox" }
}

fn main() {
    let screen: Vec<Box<dyn Draw>> = vec![Box::new(Button), Box::new(SelectBox)];
    for item in &screen {
        println!("{}", item.draw());
    }
}

// Output:
// Button
// SelectBox
```

---

### 4. Lifetimes (`'a`), Failing vs. Passing Scopes, and Elision Rules

Lifetime annotations never extend or shorten how long values live at runtime—they tell the borrow checker how output reference lifetimes relate to input reference lifetimes.

- **Why `'a` Is Needed**: `fn longest<'a>(x: &'a str, y: &'a str) -> &'a str` specifies that the returned `&str` lives **at most as long as the shorter** of `x` and `y`.
- **Structs Holding References**: `struct Excerpt<'a> { part: &'a str }` enforces that `Excerpt` cannot outlive the string it borrows.
- **Three Lifetime Elision Rules** (when `'a` can be omitted):
  1. Each elided reference parameter gets its own lifetime (`'a`, `'b`, ...).
  2. If there is **one** input lifetime parameter, it is assigned to all output lifetimes.
  3. If one input parameter is `&self` or `&mut self`, `self`'s lifetime is assigned to all output lifetimes.
- **`'static`**: Reference valid for the entire program binary (e.g., string literals). Usually the wrong fix for local borrow errors—return owned data (`String`) instead.

```rust
struct Excerpt<'a> {
    part: &'a str,
}

fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() >= y.len() { x } else { y }
}

fn main() {
    // 1. Passing: both strings outlive `result`
    let s1 = String::from("long string is long");
    {
        let s2 = String::from("xyz");
        let result = longest(s1.as_str(), s2.as_str());
        println!("longest in inner scope: {result}");
    }

    // 2. What fails:
    // let result;
    // {
    //     let s2 = String::from("xyz");
    //     result = longest(s1.as_str(), s2.as_str()); // `'a` shrinks to inner block
    // }
    // println!("{result}"); // E0597: `s2` does not live long enough

    let novel = String::from("Call me Ishmael. Some years ago...");
    let excerpt = Excerpt { part: novel.split('.').next().expect("dot") };
    println!("excerpt={}", excerpt.part);
}

// Output:
// longest in inner scope: long string is long
// excerpt=Call me Ishmael
```

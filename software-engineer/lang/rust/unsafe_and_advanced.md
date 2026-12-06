# Rust Unsafe Superpowers, Advanced Traits/Types, and Macros

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Dec 6, 2026                |
| Last Updated  | Dec 6, 2026                |

## References

- [The Rust Programming Language — Chapter 20: Advanced Features](https://doc.rust-lang.org/book/ch20-01-unsafe-rust.html): Unsafe Rust, advanced traits, advanced types, function pointers, and macros
- [rust_book.md](./rust_book.md): Ordered reading map across all Rust Book chapters
- [ownership_and_borrowing.md](./ownership_and_borrowing.md): Borrow checker rules (still enforced inside `unsafe` blocks)
- [generics_traits_and_lifetimes.md](./generics_traits_and_lifetimes.md): Orphan rule, static/dynamic dispatch, and trait bounds
- [smart_pointers.md](./smart_pointers.md): Heap pointers and RAII invariants
- [concurrency.md](./concurrency.md): `Send` and `Sync` unsafe marker traits

## Description

Chapter 20 of the Rust Book covers the escape hatches and type-system power tools used in systems code, FFI, and libraries: the five `unsafe` superpowers (updated for Rust 2024), associated types and supertraits, dynamically sized types (`?Sized`) and `!`, `fn` pointers, and macros.

## Concepts

### 1. Unsafe Rust and the Five Superpowers (Rust 2024)

`unsafe` does **not** turn off the borrow checker or type checks—it unlocks exactly five operations where you take manual responsibility for upholding memory-safety invariants.

- **Best Practice (Safe Wrapper Over `unsafe`)**: Keep `unsafe` blocks small and wrap them inside safe functions—for example, `split_at_mut` uses `slice::from_raw_parts_mut` because the borrow checker cannot prove two sub-slices `&mut values[..mid]` and `&mut values[mid..]` are disjoint.
- **Raw Pointers (`*const T`, `*mut T`)**:
  - May ignore borrowing rules (multiple `*mut T` or mixed `*const`/`*mut` aliases), may be null or dangling, and have no automatic `Drop`.
  - **Creating** raw pointers is safe (in Rust 2024 use `&raw const x` / `&raw mut x` without constructing intermediate references); **dereferencing** them requires `unsafe`.
- **FFI (`unsafe extern` in Rust 2024)**: External ABI blocks must be marked `unsafe extern "C" { ... }`; individual functions known to be safe regardless of inputs can be marked `safe fn`, while others require `unsafe` at call sites.

| #   | Unsafe Superpower           | Rust 2024 Syntax / Example                  | Key Invariant You Uphold                  |
| :-- | :-------------------------- | :------------------------------------------ | :---------------------------------------- |
| 1   | Dereference raw pointers    | `unsafe { *r1 }` (`*const T`, `*mut T`)     | Pointer is non-null, aligned, valid `T`   |
| 2   | Call `unsafe fn` / FFI      | `unsafe { abs(-3) }` in `unsafe extern "C"` | Caller satisfies documented preconditions |
| 3   | Access/modify `static mut`  | `unsafe { COUNTER += 1; }`                  | No concurrent data races across threads   |
| 4   | Implement an `unsafe trait` | `unsafe impl Send for MyWrapper {}`         | Type genuinely upholds trait invariants   |
| 5   | Access fields of a `union`  | `unsafe { u.int_val }`                      | Active union variant matches field type   |

```rust
use std::slice;

// Safe abstraction wrapping `unsafe`: borrow checker can't prove disjoint sub-slices
fn split_at_mut(values: &mut [i32], mid: usize) -> (&mut [i32], &mut [i32]) {
    let len = values.len();
    let ptr = values.as_mut_ptr();
    if mid > len {
        panic!("mid index {mid} out of bounds for len {len}");
    }

    unsafe {
        (
            slice::from_raw_parts_mut(ptr, mid),
            slice::from_raw_parts_mut(ptr.add(mid), len - mid),
        )
    }
}

unsafe extern "C" {
    safe fn abs(input: i32) -> i32; // Rust 2024: explicitly marked safe to call
}

fn main() {
    let mut num = 5;
    let r1 = &raw const num;
    let r2 = &raw mut num;
    unsafe {
        *r2 += 10;
        println!("raw pointers: r1={}, r2={}", *r1, *r2);
    }

    let mut data = [1, 2, 3, 4];
    let (left, right) = split_at_mut(&mut data, 2);
    left[0] = 10;
    println!("split: left={left:?}, right={right:?}, abs(-3)={}", abs(-3));
}

// Output:
// raw pointers: r1=15, r2=15
// split: left=[10, 2], right=[3, 4], abs(-3)=3
```

---

### 2. Advanced Traits

Associated types, method disambiguation, supertraits, and newtypes give fine-grained control over trait ergonomics and coherence.

- **Associated Types (`type Item;`) vs. Generic Traits (`Trait<T>`)**:
  - Use **associated types** (`trait Iterator { type Item; }`) when each implementing type should have **only one** implementation (avoids type-parameter noise at call sites).
  - Use **generic parameters** (`trait Add<Rhs = Self>`) when one type needs multiple implementations (e.g., `Add<Meters>` and `Add<Millimeters>`).
- **Disambiguation**:
  - Overlapping methods with `self`: `Pilot::fly(&person);` vs. `Wizard::fly(&person);`.
  - Associated functions without `self`: fully qualified syntax `<Dog as Animal>::baby_name()`.
- **Supertraits (`trait OutlinePrint: fmt::Display`)**: Requires implementors of `OutlinePrint` to also implement `Display`.
- **Newtype Pattern**: Wrap an external type in a tuple struct (`struct Wrapper(Vec<String>)`) to implement an external trait (`Display`) without violating the orphan rule—zero runtime overhead.

```rust
use std::fmt;

struct Wrapper(Vec<String>);

impl fmt::Display for Wrapper {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "[{}]", self.0.join(", "))
    }
}

trait Animal {
    fn baby_name() -> &'static str;
}

struct Dog;
impl Dog {
    fn baby_name() -> &'static str { "Spot" }
}
impl Animal for Dog {
    fn baby_name() -> &'static str { "puppy" }
}

fn main() {
    let w = Wrapper(vec![String::from("hello"), String::from("world")]);
    println!("wrapper={w}");
    println!("inherent={}, trait={}", Dog::baby_name(), <Dog as Animal>::baby_name());
}

// Output:
// wrapper=[hello, world]
// inherent=Spot, trait=puppy
```

---

### 3. Advanced Types: Aliases, `!` (Never Type), and DSTs / `?Sized`

Rust's type system distinguishes transparent synonyms from newtypes, models non-returning branches with `!`, and handles unsized types via `?Sized`.

- **Type Aliases (`type Kilometers = i32;`)**: A transparent synonym (unlike a newtype, `Kilometers` and `i32` are the exact same type)—used mainly to shorten long types like `type Thunk = Box<dyn Fn() + Send + 'static>;`.
- **Never Type (`!`)**: Expressions that never produce a value (`continue`, `return`, `panic!`, infinite `loop`) have type `!` and **coerce into any type**—which is why `Err(_) => continue` type-checks inside `let guess: u32 = match ...`.
- **Dynamically Sized Types (DSTs) & `?Sized`**:
  - `str` and `dyn Trait` have unknown size at compile time and can only exist behind a pointer (`&str`, `Box<dyn Trait>`, `Rc<str>`).
  - Every generic `<T>` carries an implicit `T: Sized` bound; relax it with `<T: ?Sized>` ("`T` may or may not be `Sized`"), which forces parameters to take a pointer (`t: &T`).

```rust
use std::fmt::Debug;

// `?Sized` allows T to be either a sized type (i32) or a DST (str) behind `&T`
fn print_debug<T: Debug + ?Sized>(val: &T) {
    println!("val={val:?}");
}

fn main() {
    print_debug(&42);
    print_debug("unsized str slice");

    // `!` coercion: panic!() has type `!`, coercing to i32 in the Err arm
    let parsed: i32 = match "10".parse::<i32>() {
        Ok(n) => n,
        Err(_) => panic!("never produces a value"),
    };
    println!("parsed={parsed}");
}

// Output:
// val=42
// val="unsized str slice"
// parsed=10
```

---

### 4. Function Pointers and Returning Closures

Function pointers (`fn`) are concrete values usable anywhere closures are expected, while returning closures requires `impl Fn` or trait objects.

- **Function Pointers (`fn(i32) -> i32`)**: Unlike closures (unique anonymous types), `fn` is a concrete pointer type that implements **all three** closure traits (`Fn`, `FnMut`, `FnOnce`). You can pass named functions or enum tuple constructors (e.g., `.map(Status::Value)`) directly into `.map(...)` or FFI callbacks.
- **Returning Closures**: Because closures are unsized/unnameable, return `impl Fn(i32) -> i32` for a single concrete closure, or `Box<dyn Fn(i32) -> i32>` when returning different closures conditionally.

```rust
fn add_one(x: i32) -> i32 { x + 1 }

fn do_twice(f: fn(i32) -> i32, arg: i32) -> i32 {
    f(arg) + f(arg)
}

fn returns_closure(flag: bool) -> Box<dyn Fn(i32) -> i32> {
    if flag {
        Box::new(|x| x + 1)
    } else {
        Box::new(|x| x - 1)
    }
}

fn main() {
    let ans = do_twice(add_one, 5);
    let f = returns_closure(true);
    println!("do_twice={ans}, boxed_closure={}", f(10));
}

// Output:
// do_twice=12, boxed_closure=11
```

---

### 5. Declarative and Procedural Macros

Macros generate Rust code at compile time (expanding before type checking), enabling variadic APIs and compile-time trait derivation.

- **Declarative Macros (`macro_rules!`)**: Match AST fragments (`$x:expr`, `$($x:expr),*`) and expand hygienically—used for variadic syntax like `vec![1, 2, 3]`.
- **Procedural Macros** (must reside in a dedicated crate with `proc-macro = true` in `Cargo.toml`):
  - **Custom `#[derive(MyTrait)]`**: Generates trait implementations from struct/enum ASTs.
  - **Attribute-like (`#[route(GET, "/")]`)**: Transforms arbitrary items (`fn`, `struct`).
  - **Function-like (`sql!(SELECT * FROM ...)`)**: Validates or transforms arbitrary `TokenStream` input.

```rust
macro_rules! my_vec {
    ( $( $x:expr ),* $(,)? ) => {
        {
            let mut temp_vec = Vec::new();
            $(
                temp_vec.push($x);
            )*
            temp_vec
        }
    };
}

fn main() {
    let v = my_vec![1, 2, 3];
    println!("v={v:?}");
}

// Output:
// v=[1, 2, 3]
```

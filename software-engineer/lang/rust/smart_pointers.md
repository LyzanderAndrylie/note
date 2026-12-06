# Rust Smart Pointers, Deref/Drop, and Interior Mutability

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Dec 6, 2026                |
| Last Updated  | Dec 6, 2026                |

## References

- [The Rust Programming Language — Chapter 15: Smart Pointers](https://doc.rust-lang.org/book/ch15-00-smart-pointers.html): `Box<T>`, `Deref`, `Drop`, `Rc<T>`, `RefCell<T>`, and `Weak<T>`
- [rust_book.md](./rust_book.md): Ordered reading map across all Rust Book chapters
- [ownership_and_borrowing.md](./ownership_and_borrowing.md): Stack vs. heap allocator mechanics, move semantics, and compile-time borrowing
- [generics_traits_and_lifetimes.md](./generics_traits_and_lifetimes.md): `Box<dyn Trait>` dynamic dispatch
- [concurrency.md](./concurrency.md): Multi-threaded `Arc<T>`, `Mutex<T>`, and `Send`/`Sync`

## Description

Smart pointers own heap-allocated data beyond ordinary references, implementing `Deref` and `Drop` to provide recursive indirection (`Box<T>`), shared ownership (`Rc<T>`), runtime-checked interior mutability (`RefCell<T>`), and cycle-breaking `Weak<T>` links. This guide covers Chapter 15 of the Rust Book.

## Concepts

### 1. `Box<T>` and Recursive Types

`Box<T>` allocates a value on the heap while keeping a single fixed-size pointer on the stack—essential for recursive types and trait objects.

- **Why Recursive Types Fail Without `Box<T>`**: `enum List { Cons(i32, List), Nil }` has infinite compile-time size (`E0072: recursive type List has infinite size`) because the compiler cannot compute a stack frame size for unbounded nesting.
- **Fixing with Indirection**: `Cons(i32, Box<List>)` puts only a fixed `usize`-sized pointer inside `Cons`, giving `List` a known compile-time size.

```rust
enum List {
    Cons(i32, Box<List>),
    Nil,
}

fn main() {
    let list = List::Cons(1, Box::new(List::Cons(2, Box::new(List::Nil))));
    if let List::Cons(head, _) = list {
        println!("head={head}");
    }
}

// Output:
// head=1
```

---

### 2. `Deref` Coercion and Deterministic `Drop` (RAII)

Implementing `Deref` lets smart pointers behave ergonomically like references, while `Drop` guarantees deterministic cleanup without a garbage collector.

- **Three `Deref` Coercion Rules**:
  1. `&T` → `&U` when `T: Deref<Target = U>`
  2. `&mut T` → `&mut U` when `T: DerefMut<Target = U>`
  3. `&mut T` → `&U` when `T: Deref<Target = U>` (mut downgrades to immut; `&T` **never** coerces to `&mut U`).
- **Why `&MyBox<String>` Passes as `&str`**: `MyBox<String>` derefs to `&String`, which `Deref`s again to `&str` automatically at function boundaries.
- **Deterministic `Drop` & Early Release**: Values drop in **reverse declaration order** when leaving scope. Calling `val.drop()` directly is forbidden (would cause double-free at scope exit); pass ownership to `std::mem::drop(val)` to release a lock or file early.

```rust
use std::ops::Deref;

struct MyBox<T>(T);

impl<T> MyBox<T> {
    fn new(x: T) -> Self { MyBox(x) }
}

impl<T> Deref for MyBox<T> {
    type Target = T;
    fn deref(&self) -> &Self::Target { &self.0 }
}

impl<T> Drop for MyBox<T> {
    fn drop(&mut self) {
        println!("Dropping MyBox");
    }
}

fn greet(name: &str) {
    println!("Hello, {name}!");
}

fn main() {
    let boxed = MyBox::new(String::from("Rust"));
    greet(&boxed); // &MyBox<String> -> &String -> &str via Deref coercion

    drop(boxed);   // Early deterministic cleanup
    println!("After explicit drop");
}

// Output:
// Hello, Rust!
// Dropping MyBox
// After explicit drop
```

---

### 3. Smart Pointer and Interior Mutability Decision Matrix

Select smart pointers based on ownership count, single- vs. multi-thread safety, and compile-time vs. runtime borrow enforcement.

| Type         | Ownership   | Thread-Safe? | Borrow Checking | Primary Use Case                                                  |
| :----------- | :---------- | :----------- | :-------------- | :---------------------------------------------------------------- |
| `Box<T>`     | Single      | If `T` is    | Compile-time    | Recursive types, `dyn Trait`, heap pinning                        |
| `Rc<T>`      | Shared      | No (`!Send`) | Compile-time    | Single-threaded shared read-only DAGs                             |
| `Arc<T>`     | Shared      | Yes (`Send`) | Compile-time    | Multi-threaded shared read-only ownership                         |
| `RefCell<T>` | Single      | No (`!Sync`) | **Runtime**     | Mutate behind `&` (`borrow()`/`borrow_mut()`); panics on conflict |
| `Mutex<T>`   | Exclusive   | Yes (`Sync`) | Blocking lock   | Multi-threaded interior mutability (`Arc<Mutex<T>>`)              |
| `RwLock<T>`  | Shared/Excl | Yes (`Sync`) | Blocking lock   | Multi-threaded many-readers / single-writer access                |
| `Weak<T>`    | Non-owning  | `rc`/`sync`  | `.upgrade()`    | Breaking `Rc`/`Arc` reference cycles (parent links)               |

---

### 4. Shared Ownership (`Rc<T>`) and Interior Mutability (`RefCell<T>`)

`Rc<T>` enables multiple owners on one thread via reference counting, while `RefCell<T>` shifts Rust's XOR borrow checks from compile time to runtime.

- **`Rc::clone(&a)`**: Does **not** deep-copy `T`—it only increments the strong reference count (`O(1)`). Drops `T` only when `Rc::strong_count` hits `0`.
- **Interior Mutability (`RefCell<T>`)**: Allows mutating data inside an immutable `&RefCell<T>` (common in mock objects or shared graphs). Enforces "multiple `borrow()` OR one `borrow_mut()`" at **runtime**, panicking immediately if violated.
- **Combined `Rc<RefCell<T>>`**: Multiple owners can both share and mutate the same inner value on a single thread.

---

### 5. Preventing Reference-Cycle Leaks with `Weak<T>`

Combining `Rc<T>` and `RefCell<T>` can create reference cycles whose strong counts never drop to `0`, leaking memory unless back-links use `Weak<T>`.

- **How `Weak<T>` Breaks Cycles**:
  - `Rc::downgrade(&rc)` creates a non-owning `Weak<T>` (increments `weak_count`, does **not** prevent deallocation when `strong_count == 0`).
  - Access via `.upgrade()`, which returns `Option<Rc<T>>` (`None` if the target was already dropped).

```rust
use std::cell::RefCell;
use std::rc::{Rc, Weak};

struct Node {
    value: i32,
    parent: RefCell<Weak<Node>>,
    children: RefCell<Vec<Rc<Node>>>,
}

fn main() {
    let leaf = Rc::new(Node {
        value: 3,
        parent: RefCell::new(Weak::new()),
        children: RefCell::new(vec![]),
    });

    {
        let branch = Rc::new(Node {
            value: 5,
            parent: RefCell::new(Weak::new()),
            children: RefCell::new(vec![Rc::clone(&leaf)]),
        });

        *leaf.parent.borrow_mut() = Rc::downgrade(&branch);
        println!("inside scope: branch_strong={}, leaf_parent={:?}",
            Rc::strong_count(&branch),
            leaf.parent.borrow().upgrade().map(|p| p.value));
    } // `branch` drops here because `leaf.parent` holds Weak, not Rc

    println!("after scope: leaf_parent={:?}",
        leaf.parent.borrow().upgrade().map(|p| p.value));
}

// Output:
// inside scope: branch_strong=1, leaf_parent=Some(5)
// after scope: leaf_parent=None
```

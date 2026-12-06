# Rust Closures and Zero-Cost Iterators

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Dec 6, 2026                |
| Last Updated  | Dec 6, 2026                |

## References

- [The Rust Programming Language — Chapter 13: Functional Language Features](https://doc.rust-lang.org/book/ch13-00-functional-features.html): Closures (`Fn`, `FnMut`, `FnOnce`), `move`, and lazy `Iterator` pipelines
- [rust_book.md](./rust_book.md): Ordered reading map across all Rust Book chapters
- [generics_traits_and_lifetimes.md](./generics_traits_and_lifetimes.md): Trait bounds and monomorphization
- [concurrency.md](./concurrency.md): Requiring `move` closures in `thread::spawn`
- [unsafe_and_advanced.md](./unsafe_and_advanced.md): Function pointers (`fn`) vs. returning boxed/impl closures

## Description

Rust closures infer the minimal capture mode from their body (`&T`, `&mut T`, or move) while lazy `Iterator` chains compile down to tight, unboxed loops with zero intermediate allocations. This guide covers Chapter 13 of the Rust Book: `Fn`/`FnMut`/`FnOnce`, `iter()` vs. `iter_mut()` vs. `into_iter()`, and custom iterators.

## Concepts

### 1. Closure Capture Inference and `move`

Closures automatically capture variables from the enclosing scope using the least-restrictive borrow possible—and bind those borrows until the closure's last call.

- **Capture Escalation Order**: Immutable borrow (`&T`) → mutable borrow (`&mut T`) → move (`T`).
- **Borrow-Checker Interaction**: If a closure captures `&mut list`, you cannot even immutably print `list` between defining the closure and its final call (`E0502`).
- **`move ||` Keyword**: Forces the closure to take ownership of captured values regardless of whether its body only reads them—mandatory when sending closures to `thread::spawn` or returning them from functions.

---

### 2. `Fn`, `FnMut`, and `FnOnce` Trait Hierarchy

Every closure gets a unique unnameable compiler type implementing one to all three `Fn*` traits depending on how it handles captured variables.

| Trait    | Environment Access        | Max Calls    | Requirement / Note                                            |
| :------- | :------------------------ | :----------- | :------------------------------------------------------------ |
| `FnOnce` | May consume/move captures | Once (`>=1`) | Implemented by **every** closure (`Option::unwrap_or_else`)   |
| `FnMut`  | Mutably borrows captures  | Multiple     | Requires `let mut closure = ...` at call site (`sort_by_key`) |
| `Fn`     | Immutably borrows / none  | Multiple     | Safe for concurrent or repeated immutable calls               |

```rust
fn main() {
    let label = String::from("item");

    // 1. Fn: reads `label` immutably
    let print_label = || println!("Fn read: {label}");
    print_label();
    print_label();

    // 2. FnMut: mutates `count` (binding itself must be `mut`)
    let mut count = 0;
    let mut inc = || {
        count += 1;
        println!("FnMut count={count}");
    };
    inc();
    inc();

    // 3. FnOnce: moves `label` out (callable only once)
    let consume = move || {
        drop(label);
        println!("FnOnce consumed label");
    };
    consume();
    // consume(); // E0382: use of moved value `consume`
}

// Output:
// Fn read: item
// Fn read: item
// FnMut count=1
// FnMut count=2
// FnOnce consumed label
```

---

### 3. `iter()` vs. `iter_mut()` vs. `into_iter()`

Choosing the right iteration method determines whether `for` loops borrow elements or consume the collection.

| Method         | Yielded Item | Ownership Effect on Collection             | `for` Loop Shorthand |
| :------------- | :----------- | :----------------------------------------- | :------------------- |
| `.iter()`      | `&T`         | Borrows immutably; collection stays intact | `for x in &vec`      |
| `.iter_mut()`  | `&mut T`     | Borrows mutably; modifies items in place   | `for x in &mut vec`  |
| `.into_iter()` | `T`          | **Moves/consumes** the collection          | `for x in vec`       |

- **Common Pitfall**: Writing `for x in vec { ... }` calls `vec.into_iter()`, moving `vec` so you cannot use `vec` afterward—use `for x in &vec` when you only need to read.

---

### 4. Lazy Adapters, Consumers, and Custom `Iterator`

Iterator adapters do zero work until driven by a consuming method, and LLVM optimizes chained adapters into single-pass machine code.

- **Lazy Adapters**: `.map()`, `.filter()`, `.enumerate()`, `.zip()`, `.take()` only wrap the upstream iterator; unused chains emit a compiler warning (`iterators are lazy and do nothing unless consumed`).
- **Consumers**: `.collect()`, `.sum()`, `.fold()`, `.any()`, `.find()`, and `for` loops call `.next()` repeatedly until `None`.
- **Custom `Iterator`**: Implement `type Item` and `fn next(&mut self) -> Option<Self::Item>` to unlock all standard library adapters automatically.

```rust
struct Counter {
    curr: u32,
    max: u32,
}

impl Iterator for Counter {
    type Item = u32;

    fn next(&mut self) -> Option<Self::Item> {
        if self.curr < self.max {
            self.curr += 1;
            Some(self.curr)
        } else {
            None
        }
    }
}

fn main() {
    let c = Counter { curr: 0, max: 5 };

    // Lazy filter + map chain driven by .sum() with zero heap allocations
    let even_doubled_sum: u32 = c.filter(|x| x % 2 == 0).map(|x| x * 2).sum();
    println!("even_doubled_sum={even_doubled_sum}");
}

// Output:
// even_doubled_sum=12
```

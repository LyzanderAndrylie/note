# Rust Collections, UTF-8 Strings, and Error Handling

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Dec 6, 2026                |
| Last Updated  | Dec 6, 2026                |

## References

- [The Rust Programming Language — Chapters 8–9](https://doc.rust-lang.org/book/ch08-00-common-collections.html): `Vec<T>`, UTF-8 `String`, `HashMap<K, V>`, `panic!`, and `Result<T, E>`
- [rust_book.md](./rust_book.md): Ordered reading map across all Rust Book chapters
- [ownership_and_borrowing.md](./ownership_and_borrowing.md): Borrowing rules, NLL, and slices (`&str`, `&[T]`)
- [structs_enums_and_patterns.md](./structs_enums_and_patterns.md): Tagged-union enums, `Option<T>`, and `match` / `let ... else`
- [generics_traits_and_lifetimes.md](./generics_traits_and_lifetimes.md): `From` trait bounds used by `?`

## Description

Rust's heap collections (`Vec<T>`, `String`, `HashMap<K, V>`) enforce borrow-checker reallocation safety and strict UTF-8 boundaries, while `Result<T, E>` and `?` replace exceptions with type-checked propagation. This guide covers Chapters 8–9 of the Rust Book, highlighting borrow pitfalls, no-indexing strings, `entry()`, combinators, and custom error conversion.

## Concepts

### 1. `Vec<T>` and Borrow-Checker Reallocation Safety

`Vec<T>` stores growable contiguous elements on the heap and refuses simultaneous element references and mutations that might reallocate its buffer.

- **Indexing vs. `.get()`**: `&v[100]` **panics** at runtime if out-of-bounds; `v.get(100)` returns `Option<&T>` (`None`) safely.
- **Why `&v[0]` Blocks `v.push(...)`**: Pushing past current capacity allocates a brand-new heap buffer and frees the old one—if `let first = &v[0];` stayed alive across `v.push(4);`, `first` would dangle. The borrow checker rejects this at compile time (`E0502`).
- **Storing Mixed Types**: Wrap heterogeneous variants in an `enum` (e.g., `Vec<SpreadsheetCell>`) so all elements share one statically known size.

```rust
fn main() {
    let mut v = vec![1, 2, 3];
    let first = &v[0];
    // v.push(4); // E0502: `v.push` takes `&mut v` while `first` borrows `v`
    println!("first={first}, missing={:?}", v.get(99));

    // Safe once `first` is no longer used (NLL)
    v.push(4);
    for elem in &mut v {
        *elem *= 10;
    }
    println!("scaled={v:?}");
}

// Output:
// first=1, missing=None
// scaled=[10, 20, 30, 40]
```

---

### 2. UTF-8 `String` vs. `&str` (Why Indexing Is Forbidden)

`String` is a growable `Vec<u8>` guaranteed to hold valid UTF-8, which makes byte-level `O(1)` indexing ambiguous and unsafe.

- **No `s[0]` Indexing**: A UTF-8 character spans 1–4 bytes (`"Здравствуйте"` is 24 bytes for 12 Cyrillic letters; `"नमस्ते"` has 18 bytes, 6 Unicode scalar `chars()`, and 4 visual grapheme clusters). Rust forbids `s[0]` at compile time rather than silently returning a raw byte or misleading scalar.
- **Slicing Pitfall**: `&s[0..4]` works on byte offsets, **panicking at runtime** if an index lands mid-character (prefer `.chars()` or `.bytes()`).
- **`+` vs. `format!`**: `s1 + &s2` calls `fn add(self, s: &str) -> String`, which **moves `s1`**; `format!("{s1}-{s2}")` borrows all inputs cleanly without moving ownership.

```rust
fn main() {
    let hello = String::from("नमस्ते");
    println!("bytes={}, chars={}", hello.len(), hello.chars().count());

    // Iterating explicit Unicode scalar values
    let first_two: String = hello.chars().take(2).collect();
    println!("first_two={first_two}");
}

// Output:
// bytes=18, chars=6
// first_two=नम
```

---

### 3. `HashMap<K, V>` and the `entry` API

`HashMap` owns non-`Copy` keys and values (while `Copy` types like `i32` copy in) and provides `.entry()` for single-lookup upserts.

- **Safe Reads**: `map.get(&key).copied().unwrap_or(0)` borrows without moving and returns a default on missing keys.
- **Single-Lookup Upsert (`.entry(k).or_insert(v)`)**: Returns a `&mut V` pointing to either the existing or newly inserted value—avoiding a separate lookup + insert.

```rust
use std::collections::HashMap;

fn main() {
    let mut counts = HashMap::new();
    for word in ["blue", "yellow", "blue"] {
        let count = counts.entry(word).or_insert(0);
        *count += 1;
    }

    println!("blue={}, green={}", counts.get("blue").copied().unwrap_or(0), counts.get("green").copied().unwrap_or(0));
}

// Output:
// blue=2, green=0
```

---

### 4. Recoverable `Result<T, E>` vs. Unrecoverable `panic!`

Rust reserves `panic!` for unrecoverable bugs or broken contracts and uses `Result<T, E>` (`Ok(T)` / `Err(E)`) for expected runtime failures.

- **Unwind vs. Abort**: By default `panic!` unwinds the stack running `Drop` handlers; set `panic = "abort"` in `[profile.release]` for minimal binary size.
- **`.unwrap()` vs. `.expect("why it holds")`**: Both panic on `Err`/`None`—use `.expect(...)` to document invariants the compiler cannot prove (e.g., hardcoded valid IP `"127.0.0.1".parse::<IpAddr>().expect("hardcoded IP")`).
- **Validation Newtypes**: Enforce domain constraints once at construction (`pub struct Guess(i32); impl Guess { pub fn new(v: i32) -> Result<Self, ...> }`) so downstream functions take `Guess` without re-validating.

---

### 5. `?` Propagation, `From` Conversion, and Combinators

The `?` operator replaces repetitive `match` error boilerplate and automatically converts error types via `From`.

- **How `?` Works**: On `Ok(v)` / `Some(v)`, unwraps `v`; on `Err(e)` / `None`, returns early from the enclosing function after calling `From::from(e)` to convert into the caller's error type (so `fn main() -> Result<(), Box<dyn Error>>` works seamlessly).
- **Turbofish Syntax (`::<T>`)**: When type inference cannot deduce a generic return type (such as `.parse()` or `.collect()`), supply the target type explicitly with `::<T>` (e.g., `"42".parse::<u32>()`, `iter.collect::<Vec<_>>()`).

| Combinator                   | Input (`Option`/`Result`) | Purpose                                               |
| :--------------------------- | :------------------------ | :---------------------------------------------------- |
| `.map(\|v\| ...)`            | `Ok(v)` / `Some(v)`       | Transform inner value, leaving `Err`/`None` untouched |
| `.map_err(\|e\| ...)`        | `Result<T, E>`            | Transform error type `E` into `E2` before `?`         |
| `.and_then(\|v\| ...)`       | `Ok(v)` / `Some(v)`       | Chain another `Option`/`Result`-returning call        |
| `.ok_or(err)`                | `Option<T>`               | Convert `None` into `Err(err)` so `?` can propagate   |
| `.unwrap_or_else(\|e\| ...)` | `Result<T, E>`            | Compute fallback value lazily on `Err`                |

```rust
use std::io;
use std::num::ParseIntError;

#[derive(Debug)]
enum AppError {
    Io(io::Error),
    Parse(ParseIntError),
}

impl From<io::Error> for AppError {
    fn from(err: io::Error) -> Self { AppError::Io(err) }
}

impl From<ParseIntError> for AppError {
    fn from(err: ParseIntError) -> Self { AppError::Parse(err) }
}

fn parse_port(raw: &str) -> Result<u16, AppError> {
    let port: u16 = raw.trim().parse()?; // ParseIntError converts into AppError via From
    Ok(port)
}

fn main() {
    println!("ok={:?}, err={:?}", parse_port(" 8080 "), parse_port("bad"));
}

// Output:
// ok=Ok(8080), err=Err(Parse(ParseIntError { kind: InvalidDigit }))
```

---

### 6. CLI Arguments, Environment, and Buffered File I/O (Chapter 12)

Chapter 12 (`minigrep`) establishes Rust's idiomatic CLI architecture: keep `main()` thin for argument parsing and exit codes, and move testable logic into `run(...) -> Result<(), Box<dyn Error>>`.

- **CLI Args & Env**: `std::env::args()` returns an iterator of `String`s (`args.next()` skips binary path at index 0; panics on invalid UTF-8—use `args_os()` for arbitrary OS bytes). `std::env::var("KEY").is_ok()` checks environment flags.
- **File I/O**: `std::fs::read_to_string(path)` reads an entire UTF-8 file in one call; for streaming large files or sockets, wrap `File` in `BufReader` (`std::io::BufRead` for `.lines()`) or `BufWriter` (`std::io::Write`).
- **Standard Streams & Exit Codes**: Write normal output to `println!` (`stdout`) and diagnostics/errors to `eprintln!` (`stderr`), exiting with `std::process::exit(1)` on error.

```rust
use std::env;
use std::error::Error;
use std::fs::File;
use std::io::{BufRead, BufReader};
use std::process;

fn count_matching_lines(path: &str, query: &str) -> Result<usize, Box<dyn Error>> {
    let file = File::open(path)?;
    let reader = BufReader::new(file);
    let ignore_case = env::var("IGNORE_CASE").is_ok();

    let mut matches = 0;
    for line in reader.lines() {
        let line = line?;
        let found = if ignore_case {
            line.to_lowercase().contains(&query.to_lowercase())
        } else {
            line.contains(query)
        };
        if found {
            matches += 1;
        }
    }

    Ok(matches)
}

fn main() {
    let args: Vec<String> = env::args().collect();
    if args.len() < 3 {
        eprintln!("Usage: {} <query> <file_path>", args[0]);
        process::exit(1);
    }

    if let Err(e) = count_matching_lines(&args[2], &args[1]).map(|n| println!("matches={n}")) {
        eprintln!("Application error: {e}");
        process::exit(1);
    }
}
```

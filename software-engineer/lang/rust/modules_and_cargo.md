# Rust Modules, Crates, Workspaces, and Automated Testing

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Dec 6, 2026                |
| Last Updated  | Dec 6, 2026                |

## References

- [The Rust Programming Language — Chapters 7, 11, 14](https://doc.rust-lang.org/book/ch07-00-managing-growing-projects-with-packages-crates-and-modules.html): Module tree, visibility, Cargo workspaces/profiles, and automated testing
- [rust_book.md](./rust_book.md): Ordered reading map across all Rust Book chapters
- [fundamentals.md](./fundamentals.md): Cargo workflow, Edition 2024, and `Cargo.lock` rules
- [collections_and_errors.md](./collections_and_errors.md): Collections, `Result<T, E>`, and test error handling

## Description

Unlike Go directories or Python/TypeScript file imports, Rust builds an explicit module tree rooted in `src/main.rs` or `src/lib.rs`—meaning creating a `.rs` file does nothing until declared with `mod`. This guide covers crate structure, privacy boundaries (`pub`, `pub(crate)`), Cargo workspaces/profiles, and Rust's three test tiers.

## Concepts

### 1. Packages, Crates, and Explicit Module Registration

A Cargo package contains binary crates (`src/main.rs`, `src/bin/*.rs`) and at most one library crate (`src/lib.rs`), where submodules must be explicitly attached via `mod`.

- **Why New `.rs` Files Are Not Auto-Included**: The compiler only scans the crate root (`src/main.rs` or `src/lib.rs`) and follows `mod name;` declarations recursively.
- **File Resolution**: Writing `mod garden;` inside `src/lib.rs` loads either `src/garden.rs` or `src/garden/mod.rs` (submodule `mod vegetables;` inside `garden` loads `src/garden/vegetables.rs`).

```text
my_crate/
├── Cargo.toml
├── src/
│   ├── lib.rs            # Crate root: declares `pub mod garden;`
│   ├── main.rs           # Binary crate: imports `use my_crate::garden;`
│   └── garden/
│       └── vegetables.rs # Declared by `pub mod vegetables;` in garden.rs
└── tests/
    └── integration_test.rs
```

```rust
// src/lib.rs
pub mod garden {
    pub mod vegetables {
        #[derive(Debug)]
        pub struct Asparagus {
            pub spears: u8,
        }
    }
}

// Re-export flattens the public API for callers: `use my_crate::Asparagus;`
pub use garden::vegetables::Asparagus;
```

---

### 2. Visibility and Paths

Everything in Rust is **private to its parent module** by default; child modules can see private items in ancestor modules, while parents cannot see private items inside children.

- **`pub` Rules**:
  - `pub struct User { pub name: String, age: u8 }`: Making a struct `pub` keeps its fields private unless marked `pub` individually.
  - `pub enum Status { Ok, Err }`: Making an enum `pub` exposes **all** of its variants automatically.
  - `pub(crate)`: Visible anywhere inside the current crate, hidden from external dependents.
- **Paths & `use` Idioms**:
  - Absolute from crate root (`crate::garden::...`) or relative (`self::...`, `super::...`).
  - Idiomatic `use`: import **functions** via their parent module (`use crate::garden::vegetables; vegetables::grow();`) so call sites stay clear, while importing **structs/enums/traits** directly (`use std::collections::HashMap;`).

---

### 3. Cargo Profiles and Workspaces

`Cargo.toml` customizes debug/release compilation profiles and lets multi-crate repositories share one `Cargo.lock` and `target/` directory via workspaces.

- **Release Profiles**: `[profile.dev]` defaults to `opt-level = 0` (fast compiles), while `[profile.release]` defaults to `opt-level = 3`. Setting `panic = "abort"` shrinks binary size by omitting stack-unwinding tables.
- **Dependencies & Feature Flags**: Add crates via `cargo add serde --features derive`. Declare optional compile-time flags under `[features]` in `Cargo.toml` and guard code with `#[cfg(feature = "metrics")]`.
- **Workspaces**: A root `Cargo.toml` with `[workspace] members = ["adder", "add_one"]` shares a single `Cargo.lock` and compiled dependency cache across sibling crates.

```toml
# Workspace root Cargo.toml
[workspace]
resolver = "3"
members = ["app", "core_lib"]

[profile.release]
lto = true
panic = "abort"
```

---

### 4. Automated Testing (Unit, Integration, and Doc Tests)

`cargo test` compiles and runs three distinct test scopes in parallel (sharing stdout capture unless `-- --nocapture` or `-- --test-threads=1` is passed).

| Test Kind         | Location                           | Visibility Scope                      |
| :---------------- | :--------------------------------- | :------------------------------------ |
| Unit tests        | `#[cfg(test)] mod tests` in `src/` | Can access **private** items          |
| Integration tests | `tests/*.rs`                       | Public crate API only                 |
| Doc tests         | ` ``` ` blocks in `///` comments   | Public API + verifies docs stay valid |

- **Attributes & Signatures**: Mark tests with `#[test]`, expect panics with `#[should_panic(expected = "substring")]`, skip slow tests with `#[ignore]` (`cargo test -- --ignored`), or return `Result<(), String>` to use `?` inside tests.

```rust
fn internal_add(a: i32, b: i32) -> i32 {
    a + b
}

#[cfg(test)]
mod tests {
    use super::*; // Imports private `internal_add`

    #[test]
    fn adds_numbers() -> Result<(), String> {
        let got = internal_add(2, 2);
        if got != 4 {
            return Err(format!("expected 4, got {got}"));
        }
        Ok(())
    }

    #[test]
    #[should_panic(expected = "boom")]
    fn panics_as_expected() {
        panic!("boom: invalid state");
    }
}
```

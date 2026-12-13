# LaTeX Typography Conventions for Academic Writing

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Sep 26, 2026               |
| Last Updated  | Dec 13, 2026               |

## References

- [academic_register.md](./academic_register.md): Formal register, lexical precision, and label consistency in academic manuscripts

## Description

Clean typesetting in LaTeX manuscripts depends on using the exact markup for curly quotation marks (` ``…'' `) and the three distinct dash lengths — hyphen (`-`), en-dash (`--`), and em-dash (`---`) — while adhering to conference style macros.

## Concepts

### 1. Distinguish the three dash lengths: hyphen (`-`), en-dash (`--`), and em-dash (`---`)

- **Hyphen (`-`)** — compound words and modifiers:
  - `language-specific` → language-specific (never `language--specific`)
- **En-dash (`--`)** — numerical ranges and spans:
  - `layers 3--13` → layers 3–13 (never single `3-13` or mixed `0–-2`)
- **Em-dash (`---`)** — parenthetical breaks without surrounding spaces:
  - `model---unlike SAEs---has` → model—unlike SAEs—has (never `model - unlike SAEs - has`)

![LaTeX typography visual reference comparing source syntax and rendered output for curly quotes, hyphen, en-dash, and em-dash](./attachments/latex_dashes_and_quotes.svg)

### 2. Type curly quotation marks with ` `` ` and `''` instead of straight `"`

- Standard double quotes (`"Golden Gate"`) render as two **closing** quotes in LaTeX (`”Golden Gate”`).
- Always open with two backticks (` `` `) and close with two apostrophes (`''`):
  - ` ``Golden Gate'' ` → “Golden Gate”

### 3. Follow conference style sheets for macros and verify spelling

- **Author separators**: check the venue template (`\AND` vs. `\And`) rather than guessing macro casing.
- **Common manuscript typos**: watch frequently misspelled terms (e.g., `separate`, not `seperate`).

| Element              | Incorrect                     | Correct LaTeX               | Rule                                                   |
| :------------------- | :---------------------------- | :-------------------------- | :----------------------------------------------------- |
| **Quotation marks**  | `"Golden Gate"`               | ` ``Golden Gate'' `         | Two backticks open (`“`); two apostrophes close (`”`)  |
| **Compound word**    | `language--specific`          | `language-specific`         | Single hyphen (`-`) joins compound modifiers           |
| **Numerical range**  | `layers 3-13` / `layers 0–-2` | `layers 3--13`              | En-dash (`--`) marks spans; never mix `–` and `-`      |
| **Parenthetical**    | `model - unlike SAEs - has`   | `model---unlike SAEs---has` | Em-dash (`---`) with no surrounding spaces             |
| **Author separator** | Mixing `\AND` and `\And`      | Follow conference template  | Match the exact macro defined in the venue `.sty` file |

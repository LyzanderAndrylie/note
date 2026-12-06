# Typst Introduction: Syntax, Styling, Layout, and Templates

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Dec 6, 2026                |
| Last Updated  | Dec 6, 2026                |

## References

- [Typst Tutorial](https://typst.app/docs/tutorial/): Official walkthrough of markup, formatting, advanced styling, and template authoring
- [Typst Syntax Reference](https://typst.app/docs/reference/syntax/): Specification for markup, code, and math modes
- [Typst Styling Reference](https://typst.app/docs/reference/styling/): Rules and precedence for `set`, `show`, and `context` expressions

## Description

Typst is a programmable markup-based typesetting system that unifies lightweight prose syntax, mathematical formulas, and composable layout scripting in a single language. This guide introduces its three syntactic modes, figures and math equations, `set`/`show`/`context` styling rules, layout primitives, and modular templates.

## Concepts

### 1. Three Syntactic Modes and Basic Markup

Typst files start in **markup mode** for prose and seamlessly switch into **code mode** via `#` (or `{ ... }`) and **math mode** via `$ ... $`.

- **Markup Mode**: Default mode for headings (`=`, `==`), `_italic_`, `*bold*`, forced line breaks (`\`), `//` line comments, bullet lists (`-`), and numbered lists (`+`). Nested lists indent with two spaces.
- **Code Mode**: Prefixed with `#` inside markup (e.g., `#image(...)`, `#set ...`, `#let ...`); inside `{ ... }`, expressions execute directly without leading `#`, and `[...]` switches back into a content block.
- **Math Mode**: Enclosed in `$ ... $`; whitespace inside the delimiters controls inline vs. block display.

| Mode   | Entry Delimiter | Primary Use                                | Return to Markup |
| :----- | :-------------- | :----------------------------------------- | :--------------- |
| Markup | Default         | Prose, headings, lists, emphasis, labels   | N/A              |
| Code   | `#expr` / `{ }` | Variables, functions, `set`/`show`, layout | `[...]` content  |
| Math   | `$ ... $`       | Inline and display mathematical formulas   | `"..."` string   |

```typst
= Example Heading

This is an _example paragraph_ in *Typst*.

== Example Subheading

Here is a nested list:
+ Item 1
  - Subitem 1
  - Subitem 2
+ Item 2
+ Item 3
  + Item 3.1
  + Item 3.2
```

![typst_basic_markup.png](./attachments/typst_basic_markup.png)

---

### 2. Media, Figures, Labels, and Math Equations

Typst embeds images and figures as first-class elements, attaches `<label>` anchors for `@label` cross-references, and distinguishes inline from block math by spacing around `$`.

- **Images and Figures**: `#image("image.png", width: 50%)` renders a standalone graphic; wrapping it in `#figure(..., caption: [...]) <figure-1>` enables numbering and cross-referencing via `@figure-1`. Headings can also carry labels (`== Image <image-1>`).
- **Inline vs. Display Math**:
  - No inner padding (`$E = m c^2$`) renders inline within the paragraph.
  - Spaces or newlines immediately inside `$ ... $` (`$ alpha + beta $`) render as a centered block equation.
- **Math Syntax**:
  - Subscripts and superscripts use `_` and `^` with parentheses for multi-token expressions (`sum_(i=1)^n i`).
  - `/` builds vertical fractions (`(Q_i (a_i - epsilon)) / 2`).
  - Named symbols and math functions work without backslashes (`alpha`, `beta`, `nabla`, `arrow.squiggly`, `vec(x_1, x_2, x_3)`, `cal(T)`).

```typst
== Image <image-1>

#image("image.png", width: 50%)

#figure(
  image("image.png", width: 50%),
  caption: [
    Just a simple *Caption*.
  ],
) <figure-1>

Check out @figure-1 for more details.

== Equation

Inline equation: $E = m c^2$.

$
  7.32 beta +
  sum_(i=0)^nabla
  (Q_i (a_i - epsilon)) / 2
$

$ v := vec(x_1, x_2, x_3) $
$ a arrow.squiggly b $
$ cal(T) = {x_1, dots, x_n} $
```

![typst_media_and_math.png](./attachments/typst_media_and_math.png)

---

### 3. Styling with `set`, `show`, and `context`

Typst separates content from presentation using scoped element wrappers, `#set` rules for default arguments, `#show` rules for transformations, and `context` for reading document state.

- **Scoped Calls vs. `#set` Rules**: Calling `#text(font: "Times New Roman")[...]` styles only its content block, whereas `#set text(...)`, `#set page(...)`, `#set par(...)`, and `#set heading(numbering: "1.a")` apply downward from that point in the current scope.
- **`#show` Rules**:
  - **Literal or regex replacement**: `#show "ArtosFlow": name => box[...]` replaces matching text inline.
  - **Filtered `#set` rules**: `#show heading.where(level: 1): set text(size: 13pt, weight: "regular")` narrows styling to level-1 headings.
  - **Function / closure transforms**: `#show heading.where(level: 1): smallcaps` or `#show heading.where(level: 2): it => { it.body + [.] }` intercepts and rewrites the matched element.
- **Contextual Expressions (`context`)**: `context` grants read access to resolved settings such as `document.title` inside headers or footers (e.g., `header: align(right, context document.title)`).

```typst
#set document(title: [A Fluid Dynamic Model for Glacier Flow])
#set page(
  paper: "us-letter",
  header: align(right, context document.title),
  numbering: "1",
  columns: 2,
)
#set par(justify: true, leading: 0.52em)
#set text(font: "Libertinus Serif", size: 11pt)
#set heading(numbering: "1.a")

#show heading.where(level: 1): set align(center)
#show heading.where(level: 1): smallcaps
#show heading.where(level: 2): it => { it.body + [.] }

#show "ArtosFlow": name => box[
  #box(image("image.png", height: 0.7em))
  #name
]

= Introduction

This report is embedded in the ArtosFlow project. ArtosFlow is a project of the Artos Institute.

== Background

#lorem(65)
```

![typst_styling_rules.png](./attachments/typst_styling_rules.png)

---

### 4. Layout Primitives

Built-in layout functions arrange multi-column pages, full-width floating headers, grids, tables, and inline boxes without manual coordinate math.

- **Page Columns & Floating Placement**: `columns: 2` in `#set page(...)` splits body flow; `#place(top + center, float: true, scope: "parent", clearance: 2em)[...]` spans across all parent columns for titles, author grids, and abstracts.
- **Alignment & Boxes**: `#align(center + bottom)[...]` combines horizontal and vertical alignments; `#box[...]` keeps inline elements together on a line.
- **Grids & Tables**: `#grid(columns: (1fr, 1fr), ...)` arranges layout regions using fractional (`1fr`) tracks, while `#table(columns: (1fr, 1fr), ...)` draws structured data cells.
- **Helpers**: `#title()` pulls from `#set document(title: ...)`, `#link("mailto:...")` creates hyperlinks, and `#lorem(n)` generates `n` words of placeholder text.

```typst
#set page(columns: 2)
#set document(title: [A Fluid Dynamic Model for Glacier Flow])

#place(
  top + center,
  float: true,
  scope: "parent",
  clearance: 2em,
)[
  #title[A Fluid Dynamic Model for Glacier Flow]

  #grid(
    columns: (1fr, 1fr),
    align(center)[
      Therese Tungsten \
      Artos Institute \
      #link("mailto:tung@artos.edu")
    ],
    align(center)[
      Dr. John Doe \
      Artos Institute \
      #link("mailto:doe@artos.edu")
    ],
  )

  #set par(justify: true)
  *Abstract* \
  #lorem(40)
]

= Introduction
#lorem(40)
```

![typst_layout_primitives.png](./attachments/typst_layout_primitives.png)

---

### 5. Variables, Functions, and Reusable Templates

Typst templates are ordinary `#let` functions that accept metadata parameters plus the document body `doc`, applied across an entire file via `#show: template`.

- **Variables & Functions**: `#let ipa = text(style: "italic")[/taɪpst/]` binds reusable content; `#let amazed(term, color: blue) = { ... }` defines functions with positional and default named arguments.
- **Content vs. Code Blocks**: Passing `[...]` passes markup content, while `{...}` evaluates code. Inside `[...]` inside a function, variables and field accesses still need a leading `#` (e.g., `#author.name`); inside `{...}`, bare `author.name` evaluates directly, so putting `author.name` inside `[...]` without `#` renders literal `"author.name"` text.
- **Whole-Document Show Rules**: `#show: template` passes the rest of the file into `template(doc)`.
- **Modular Templates & Partial Application**: Define `conf(authors: (), abstract: [], doc)` in a separate file (e.g., `4_2_conf.typ`), import it with `#import "4_2_conf.typ": conf`, and apply it via `#show: conf.with(authors: (...), abstract: ...)` using `..authors.map(...)` argument spreading and `(1fr,) * ncols` array repetition for dynamic column counts.

```typst
// 4_2_conf.typ
#let conf(
  authors: (),
  abstract: [],
  doc,
) = {
  set page(
    paper: "us-letter",
    header: align(right, context document.title),
    numbering: "1",
    columns: 2,
  )
  set par(justify: true)
  set text(font: "Libertinus Serif", size: 11pt)

  place(
    top + center,
    float: true,
    scope: "parent",
    clearance: 2em,
    {
      title()
      let ncols = calc.min(authors.len(), 3)
      grid(
        columns: (1fr,) * ncols,
        row-gutter: 24pt,
        ..authors.map(author => [
          #author.name \
          #author.affiliation \
          #link("mailto:" + author.email)
        ]),
      )
      par(justify: false)[
        *Abstract* \
        #abstract
      ]
    },
  )

  doc
}
```

```typst
// main.typ
#import "4_2_conf.typ": conf

#set document(title: [A Fluid Dynamic Model for Glacier Flow])

#show: conf.with(
  authors: (
    (name: "Theresa Tungsten", affiliation: "Artos Institute", email: "tung@artos.edu"),
    (name: "Eugene Deklan", affiliation: "Honduras State", email: "e.deklan@hstate.hn"),
  ),
  abstract: lorem(80),
)

= Introduction
#lorem(90)
```

![typst_modular_template.png](./attachments/typst_modular_template.png)

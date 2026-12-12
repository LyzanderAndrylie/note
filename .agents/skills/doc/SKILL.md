---
name: doc
description: >-
  Create, update, check, simplify, and refresh documentation for software engineering
  (libraries, concepts, languages, products) and general concepts using standardized templates.
  Use when the user invokes /doc or asks to write, update, audit, condense, or refresh
  documentation in the repository.
---

# Documentation Skill (`/doc`)

Manage documentation across the repository using the canonical templates in [`templates`](./templates/).

## Command Reference

```text
/doc create <lib|concept|lang|product> <context>       - write a new doc
/doc update <doc path or topic> <what changed>         - refresh a doc
/doc check [doc path | type]                           - report incorrect facts, inconsistencies, stale claims, and broken links
/doc simplify <doc path>                               - the same facts in fewer words, bullets first
/doc refresh <doc paths | folder | type | topic | all> - update, check, and simplify each doc in turn
```

---

## Templates & Default Locations

Always read the template file before creating, restructuring, or simplifying a document of that type:

| Type                 | Template                                                 | Default Output Path                           | Example                                                  |
| :------------------- | :------------------------------------------------------- | :-------------------------------------------- | :------------------------------------------------------- |
| `lib`                | [`lib.md`](./templates/software-engineer/lib.md)         | `software-engineer/lib/<category>/<name>.md`  | `software-engineer/lib/go/retry.md`                      |
| `concept` (software) | [`concept.md`](./templates/software-engineer/concept.md) | `software-engineer/concept/<topic>/<name>.md` | `software-engineer/concept/data/postgres/lock.md`        |
| `concept` (general)  | [`concept.md`](./templates/interest/concept.md)          | `interest/<topic>/<name>.md`                  | `interest/english/concepts/ergative.md`                  |
| `lang`               | [`lang.md`](./templates/software-engineer/lang.md)       | `software-engineer/lang/<language>/<name>.md` | `software-engineer/lang/python/file_io.md`               |
| `product`            | [`product.md`](./templates/software-engineer/product.md) | `software-engineer/product/<name>/<name>.md`  | `software-engineer/product/phonenumbers/phonenumbers.md` |

> [!NOTE]
> For `concept`, use [`concept.md`](./templates/software-engineer/concept.md) for software engineering topics and [`concept.md`](./templates/interest/concept.md) for general (non-software-engineering) concepts. If the user provides an explicit file path in `<context>`, write to that exact path.

---

## Workflows

### 1. `/doc create <lib|concept|lang|product> <context>`

Write a new document from the matching template.

1. **Load Template**: Read the matching template in [`templates`](./templates/) (selecting [`software-engineer`](./templates/software-engineer/) or [`interest`](./templates/interest/) for `concept` docs) and follow its section structure and inline `<!-- ... -->` instructions.
2. **Gather Facts**:
   - **`lib`**: Inspect the target codebase or repository in `<context>`. Identify entry points, package/module paths, core abstractions, public APIs, configuration, error handling, git commit hash, and version. For large codebases, spawn parallel research subagents to analyze subsystems before synthesizing.
   - **`product`**: Inspect the target repository in `<context>` to explain how it works under the hood and how its ecosystem fits together — focus on architecture/subsystems, core end-to-end flows, data/state/key mechanisms, runtime/config/isolation, plugins/extensibility, distribution, monetization/licensing, and trade-offs without dumping file-by-file trees or exhaustive symbol lists. For large codebases, spawn parallel research subagents per area before synthesizing.
   - **`concept` / `lang`**: Check existing notes in the same topic or language folder (e.g., [`concept`](../../../software-engineer/concept/), [`lang`](../../../software-engineer/lang/), or [`interest`](../../../interest/)) so terminology and cross-links stay consistent.
3. **Draft & Finalize**:
   - Fill out all sections grounded in the actual codebase or reliable references (and generate/inspect inline visuals when applicable per [`concept.md`](./templates/interest/concept.md)).
   - Strip all template HTML comments (`<!-- ... -->`) and ensure zero `{placeholder}` tokens remain.

---

### 2. `/doc update <doc path or topic> <what changed>`

Refresh an existing document to reflect code changes, new scope, or updated knowledge.

1. **Resolve Target**: Locate the document by file path or by searching filenames and headings matching `<topic>`.
2. **Determine Type & Template**: Identify whether the doc is a `lib`, `concept` (software or general), `lang`, or `product` doc and read its matching template in [`templates`](./templates/).
3. **Analyze Changes**:
   - If `<what changed>` references code/commits, inspect the relevant source files, diffs, or git history.
   - If `<what changed>` describes new concepts, sections, or corrections, research the affected areas.
4. **Apply Updates**:
   - Update affected sections, tables, code examples, visuals/images, file references, and Mermaid diagrams.
   - If modified sections deviate from the current template conventions, bring them into alignment with the template.
   - Update metadata.

---

### 3. `/doc check [doc path | type]`

Audit documentation and report issues without modifying the files (unless explicitly asked to fix them).

1. **Resolve Scope**:
   - Specific file path → audit that file.
   - Type (`lib`, `concept`, `lang`, `product`) → audit all docs of that type.
   - Topic or folder → audit all `.md` files in that directory.
   - Omitted → audit all docs under `software-engineer/` and `interest/`.
2. **Run Checks**:
   1. **Incorrect Facts**:
      - Verify technical statements, formulas, complexity claims, protocol flows, SQL/code syntax, and commented `Output:` values.
   2. **Inconsistencies**:
      - Check internal consistency across metadata tables, prose, code snippets, embedded images, and Mermaid diagrams within the same document.
      - Check cross-document consistency across related notes in the same topic folder.
   3. **Stale Claims**:
      - For `lib` and `product` docs, check referenced source paths, package names, function/type signatures, CLI flags, config defaults, versions, and commit hashes against the codebase.
      - Flag deprecated APIs, renamed files, or outdated version numbers.
   4. **Broken Links**:
      - Verify every markdown link `[text](path)` and embedded image `![alt](path)` resolves to an existing file on disk relative to the document's directory.
      - Verify `#heading-anchor` fragments match actual headings in the target file.
      - Flag any file links that violate [`markdown.md`](../../rules/markdown.md).
   5. **Template/Formatting Issues**:
      - Check for leftover `{placeholder}` tokens, unremoved `<!-- ... -->` template comments, or any formatting/Mermaid/code-block violations of [`markdown.md`](../../rules/markdown.md).
3. **Report Findings**:
   - Output a concise report grouped by document and category: **Incorrect Facts**, **Inconsistencies**, **Stale Claims**, **Broken Links**, and **Template/Formatting Issues**.
   - Cite exact `file:line` locations and provide the concrete fix for each finding.

---

### 4. `/doc simplify <doc path>`

Rewrite the document to convey **the exact same facts in fewer words, bullets first**.

1. **Read & Classify**: Read `<doc path>` and its matching template in [`templates`](./templates/).
2. **Preserve Every Fact**:
   - Keep 100% of facts, numbers, formulas, config keys, defaults, edge cases, limits, trade-offs, gotchas, tables, code snippets, links, visuals/images, and valid Mermaid diagrams.
   - Never delete a factual claim to save words.
3. **Apply Simplification Rules**:
   - **Bullets First**: Replace multi-sentence prose paragraphs with flat, high-signal bullet points (`- **Key term**: concise fact`).
   - **Lead with the Takeaway**: Keep section openings to 1–2 direct sentences, then move immediately to bullets, tables, code blocks, or diagrams.
   - **Use Tables for Comparisons & Options**: Convert repetitive comparative prose into compact markdown tables.
   - **Eliminate Filler & Redundancy**: Cut throat-clearing phrases, conversational transitions, and prose that merely repeats what an adjacent table, code block, or Mermaid diagram already shows.
   - **Align Structure with Template**: If the document uses verbose legacy headings (e.g., long narrative sections in a `concept`, `lang`, `lib`, or `product` doc), reshape it to follow its matching template ([`concept.md`](./templates/software-engineer/concept.md), [`concept.md`](./templates/interest/concept.md), [`lang.md`](./templates/software-engineer/lang.md), [`lib.md`](./templates/software-engineer/lib.md), or [`product.md`](./templates/software-engineer/product.md)) cleanly.

---

### 5. `/doc refresh <doc paths | folder | type | topic | all>`

Run **`update` → `check` → `simplify`** on each target document in turn.

1. **Resolve Target List**:
   - Expand `<doc paths | folder | type | topic | all>` into an ordered list of markdown files.
2. **Process Each Document Sequentially**:
   - For each document in the list, run `/doc update`, `/doc check` (and fix any issues found), and `/doc simplify` in order before moving to the next document.
3. **Summarize**:
   - After processing all target files, report a brief per-file summary of what was updated, fixed, and simplified.

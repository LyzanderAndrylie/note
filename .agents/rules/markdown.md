---
trigger: glob
description: Markdown formatting and link rules for documents
globs: "*.md"
---

# Markdown Rules

1. **Relative Links**: Always use relative paths and the filename (the last path segment) as the link text when creating or modifying links to files in markdown documents (e.g., `[file.md](./path/to/file.md)` or `[file.md](../path/to/file.md)`).
2. **Mermaid Diagrams**:
   - **Flowcharts**: Quote node labels that contain parentheses, brackets, or special characters (e.g., `A["Label (Detail)"]`), and do not use `;`.
   - **State Diagrams (`stateDiagram-v2`)**: Do not quote transition labels and never include `:` (e.g., `Future::poll`), `;`, or raw HTML tags inside transition labels.
   - **Sequence Diagrams (`sequenceDiagram`)**: Never use Mermaid reserved keywords (case-insensitive, e.g., `off`, `end`, `loop`, `alt`, `opt`, `par`, `and`, `else`, `note`, `box`, `rect`) as participant IDs; use a safe alias ID with `as` instead (e.g., `participant Offsets as __consumer_offsets`). Never use unescaped `;` (or bare `#`) in `Note` text, messages, or participant labels, as `;` acts as a statement delimiter (use `—`, `,`, or `#59;` instead).
3. **Code Blocks**: Always tag fenced code blocks with a language identifier (`go`, `sql`, `shell`, `yaml`, `json`, `text`) and keep examples copy-pasteable. Do not use `assert` statements in code examples; demonstrate outputs with comments or print statements instead.
4. **Admonitions (Alerts)**: Use GitHub-style blockquote alerts (`> [!NOTE]`, `> [!TIP]`, `> [!IMPORTANT]`, `> [!WARNING]`, `> [!CAUTION]`) if needed for supplementary or critical information. Never nest or place them consecutively.

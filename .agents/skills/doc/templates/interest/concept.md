# {title}

<!--
- Author: Document creator (e.g., git config user.name).
-->

| Metadata      | Value                             |
| ------------- | --------------------------------- |
| Author        | {doc_author1}, {doc_author2}, ... |
| Creation Date | {Jan 2, 2006}                     |
| Last Updated  | {Jan 2, 2006}                     |

## References

<!--
- Web documents, books/courses, and related docs, each with what it covers.
- Follow the above order when adding references.
- When adding related docs, make sure to update other related docs' references too.
-->

- [{Web document}]({URL}): {what it covers}
- [{Doc filename}]({relative_path}): {what it covers}

## Description

<!--
- 1–2 sentences: what the concept is, its core idea, and why it matters or when to use it.
- Include the key rule, takeaway, or headline formula if there is a canonical one.
-->

{simple_description}

## Concepts

<!--
- One `###` per building block, ordered so each builds on the one before; the title is its one-line takeaway.
- Use bullets or tables when appropriate.
- Include concrete examples (e.g., worked examples, contrasts, or real-world scenarios) and LaTeX formulas (`$$ ... $$`) when applicable.
- Visuals: Include an inline visual directly under a concept or subconcept whenever it clarifies the concept better than text alone (e.g., timelines, charts, comparisons, mental models, or annotated diagrams); omit when no visual adds clarity:
  - Use handcrafted **SVG** (`.svg`) for crisp flat-vector diagrams, timelines, side-by-side comparisons, and exact label alignment.
  - Prefer Python (`matplotlib`) for exact quantitative plots, charts, and data comparisons.
  - Use AI image generation tools (e.g., `image-generator` subagent or `gemini-api` CLI) for conceptual illustrations, visual metaphors, or annotated scenes.
  - Save visual assets to `./attachments/<descriptive_snake_case_name>.{svg,png,jpg}` and inspect them to verify legibility, labels, and accuracy before embedding.
  - Use Mermaid (`flowchart`, `graph`, `mindmap`, or `sequenceDiagram`) when a lightweight structural diagram, decision tree, or flow works better.
-->

### 1. {concept_1_title}

{simple_concept_description}

- **{key_point_or_rule}**: {concise_explanation_or_example}
- **{exception_or_gotcha}**: {concise_note}

![{visual_description}](./attachments/{visual_name}.{svg|png})

#### a. {subconcept_1_title}

<!--
- Add subconcepts as appropriate when a concept breaks down into distinct parts, rules, variants, or strategies; omit when not needed.
-->

{simple_subconcept_description}

![{subvisual_description}](./attachments/{subvisual_name}.{svg|png})

## Applications

<!--
- Optional: show how the concept applies in real-world contexts (e.g., everyday scenarios, decision frameworks, worked examples, or quick-reference checklists).
- Omit if examples and applications are already integrated into Concepts.
-->

- **{scenario_or_use_case}**: {concrete_example_or_application}

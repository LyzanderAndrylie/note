# {Product Name}

<!--
- Author: Document creator (e.g., git config user.name), NOT the product author/creator.
- Visuals: Use a Mermaid diagram (`flowchart`, `sequenceDiagram`, etc.) or a generated image (saved under `./attachments/`) in any section where a visual clarifies usage, subsystem interactions, flows, boundaries, or trade-offs; omit when prose, bullets, or tables are already clear.
-->

| Metadata      | Value                             |
| ------------- | --------------------------------- |
| Author        | {doc_author1}, {doc_author2}, ... |
| Creation Date | {Jan 2, 2006}                     |
| Last Updated  | {Jan 2, 2006}                     |
| Repository    | {repo_url} ({version_or_commit})  |
| Stack         | {languages, frameworks, runtime}  |

## References

<!--
- Web documents, codes and other related docs, each with what it covers.
- Follow the above order when adding references.
- When adding related docs, make sure to update other related docs' references too.
-->

- [{Web document}]({URL}): {what it covers}
- [{Code filename}]({URL}): {what it covers}
- [{Doc title}]({path}): {what it covers}

## 1. Overview

<!--
- Open with a simple paragraph introducing the product and the problem it solves.
-->

{overview_and_problem_paragraph}

### Usage

<!--
- Show how the product is used: primary user workflows, entry points, inputs/outputs, or a concise example.
-->

{usage_description_or_example}

## 2. Architecture & Subsystems

<!--
- Summarize major layers/subsystems and where they live (top-level modules/packages only — no file-by-file tree).
- Show how the subsystems interact (e.g., `flowchart` or `sequenceDiagram`).
-->

| Subsystem       | Location | Responsibility               |
| --------------- | -------- | ---------------------------- |
| `{subsystem_1}` | `{path}` | {what it owns and abstracts} |
| `{subsystem_2}` | `{path}` | {what it owns and abstracts} |

```mermaid
flowchart TD
    A["{subsystem_1}"] --> B["{subsystem_2}"]
```

### {Subsystem 1}

<!--
- Give each major subsystem its own subsection explaining its role and internals with concise bullet points.
-->

- **{Key responsibility or mechanism}**: {concise explanation}

## 3. Core Flows

<!--
- Give each key end-to-end runtime flow its own subsection (e.g., primary request/agent/render loop, hot path, or recovery path).
- Accompany each core flow with a Mermaid diagram (`sequenceDiagram` or `flowchart`) or a generated image (saved under `./attachments/`) to visualize the flow clearly.
-->

### {Flow 1 Title}

```mermaid
sequenceDiagram
    A ->> B: {step_1}
    B -->> A: {step_2}
```

{flow_1_explanation}

## 4. Underlying Mechanics

<!--
- Explain how the product works under the hood using dedicated subsections (use paragraphs, tables, or examples — don't force complex mechanics into bullet points alone).
- Omit subsections that do not apply.
-->

### Data & State

<!--
- Core data models, state lifecycle, persistence, and caching/invalidation.
-->

{data_and_state_explanation}

### Concurrency & Performance

<!--
- Locking, async/streaming pipelines, resource management, and hot-path optimizations.
- Accompany concurrency, caching, or async control explanations with a Mermaid diagram (e.g., `sequenceDiagram`) to visualize how contention, caching, or async ordering works.
-->

```mermaid
sequenceDiagram
    A ->> B: {concurrent_or_cached_step}
    B -->> A: {result}
```

{concurrency_and_performance_explanation}

### Notable Algorithms

<!--
- Line-by-line code walkthroughs are not needed.
- Omit trivial/standard algorithms (e.g., binary search) unless they have a notable twist.
- Every algorithm listed here must include a concise illustrative example represented as a generated image (saved under `./attachments/`).
- Omit if the product has no notable custom algorithms.
-->

#### {Algorithm Name}

{concise_algorithm_explanation}

![{Algorithm example diagram}](./attachments/{algorithm_example}.jpg)

## 5. Runtime, Configuration & Isolation

<!--
- Omit subsections that do not apply.
-->

### Configuration

<!--
- Config sources, resolution/precedence order, and key overrides.
-->

{configuration_explanation}

### Execution & Isolation

<!--
- Supported execution environments (local, browser, server, container), sandboxing/security boundaries, and IPC or network protocols.
-->

{execution_and_isolation_explanation}

### Error Handling & Recovery

<!--
- How errors propagate, retry/fallback mechanisms, and recovery behavior.
-->

{error_handling_and_recovery_explanation}

## 6. Ecosystem & Extensibility

<!--
- Cover how the product integrates with its surrounding ecosystem. Omit subsections that do not apply.
-->

### Plugins, Hooks & Integrations

<!--
- How plugins, skills, hooks, or themes are discovered, loaded, isolated, and distributed.
-->

{plugins_and_hooks_explanation}

### APIs, Protocols & Registries

<!--
- Extension APIs, RPC/MCP/webhook protocols, and registries or marketplaces.
-->

{apis_and_protocols_explanation}

### Key Dependencies & Related Projects

| Dependency | Role   | Why Chosen  |
| ---------- | ------ | ----------- |
| `{dep_1}`  | {role} | {rationale} |

## 7. Distribution & Monetization

<!--
- Cover how the product is built, shipped, licensed, and monetized. Omit subsections that do not apply.
-->

### Build & Distribution

<!--
- Build pipeline, artifacts, package registries, and install/update channels.
-->

{build_and_distribution_explanation}

### Licensing & Monetization

<!--
- License, business model (open-source, open-core, freemium, hosted cloud, marketplace), and how paid tiers, hosted services, or feature gating work. Omit if purely non-commercial.
-->

{licensing_and_monetization_explanation}

## 8. Design Trade-offs & Limitations

<!--
- Summarize major architectural trade-offs and practical edge cases.
-->

### Key Design Trade-offs

| Decision / Pattern | Benefits   | Trade-offs   |
| ------------------ | ---------- | ------------ |
| `{decision_1}`     | {benefits} | {trade_offs} |
| `{decision_2}`     | {benefits} | {trade_offs} |

### Known Limitations

{known_limitations_explanation}

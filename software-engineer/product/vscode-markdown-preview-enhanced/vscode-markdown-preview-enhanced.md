# Markdown Preview Enhanced (MPE) for Visual Studio Code

| Metadata      | Value                                                                                                                                       |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| Author        | Lyzander Marciano Andrylie                                                                                                                  |
| Creation Date | Sep 13, 2026                                                                                                                                |
| Last Updated  | Dec 6, 2026                                                                                                                                 |
| Repository    | [shd101wyy/vscode-markdown-preview-enhanced](https://github.com/shd101wyy/vscode-markdown-preview-enhanced) (`v0.8.33`, `crossnote 0.9.33`) |
| Stack         | TypeScript 5.2, Node.js (v16+), VS Code Extension API (`^1.70.0`), `crossnote`, `@earendil-works/pi-ai`, `esbuild`, `gulp`                  |

## References

- [shd101wyy/vscode-markdown-preview-enhanced](https://github.com/shd101wyy/vscode-markdown-preview-enhanced): Official repository for the VS Code desktop and web extension
- [LICENSE.md](https://github.com/shd101wyy/vscode-markdown-preview-enhanced/blob/develop/LICENSE.md): University of Illinois/NCSA Open Source License
- [shd101wyy/crossnote](https://github.com/shd101wyy/crossnote): Headless Markdown parsing, diagram, PKM, and export engine powering MPE
- [Visual Studio Marketplace: Markdown Preview Enhanced](https://marketplace.visualstudio.com/items?itemName=shd101wyy.markdown-preview-enhanced): Extension marketplace listing and user documentation

## 1. Overview

Markdown Preview Enhanced (MPE) is a Markdown authoring and preview extension for Visual Studio Code and VS Code for the Web (`vscode.dev`), built as a VS Code host wrapper around the headless `crossnote` rendering engine. Standard editor previews only render static HTML, lacking embedded code execution, rich diagrams, advanced math, networked knowledge management, and publication-grade exports. MPE addresses this by pairing a universal extension host (Node.js on desktop, Web Worker in browser) with a Content-Security-Policy (CSP) sandboxed Webview running `crossnote`, supporting KaTeX/MathJax v4, Mermaid/PlantUML/D2/Graphviz/Vega/WaveDrom/TikZ diagrams, interactive code chunks, Obsidian-style PKM (`[[wikilinks]]`, `^block-id`, `#tags`, Graph View), streaming AI translation, and multi-format exports (HTML, Chrome PDF, Prince XML, Pandoc, eBook).

### Usage

- **Live Preview**: Run `Markdown Preview Enhanced: Open Preview to the Side` (`Ctrl+K V` / `Cmd+K V`) for a scroll-synchronized preview, or `Open Locked Preview to the Side` (`Ctrl+K Shift+L`) to pin the preview to one note while switching editor tabs.
- **Preview Modes**: Configure `markdown-preview-enhanced.previewMode` as `Single Preview` (one shared panel), `Multiple Previews` (one panel per note), or `Previews Only` (binds Markdown extensions directly to MPE's custom editor).
- **PKM & Knowledge Graph**: Type `[[` for wikilink/heading/`^block-id` completions, hover links for rich previews (with fuzzy typo suggestions), `Ctrl+Click` to jump or auto-create missing note stubs, and open the interactive Graph View.
- **Code Chunks & AI Translation**: Press `Shift+Enter` (`Ctrl+Shift+Enter` for all) to run embedded code chunks (Python, R, JS, Bash), or trigger AI translation to render a translated preview without modifying the source file on disk.

## 2. Architecture & Subsystems

MPE separates VS Code host integration (`src/`) from headless document compilation (`crossnote`), abstracting all workspace I/O through `vscode.workspace.fs` so desktop and browser extensions share the same core logic.

| Subsystem                   | Location                                                                               | Responsibility                                                                                |
| --------------------------- | -------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Entry & Common Coordinator  | `src/extension.ts`, `src/extension-web.ts`, `src/extension-common.ts`                  | Platform startup, command registration, editor/scroll listeners, language provider wiring     |
| Preview & Custom Editor     | `src/preview-provider.ts`, `src/preview-custom-editor-provider.ts`                     | WebviewPanel lifecycle, mutex/sequence control, CSP enforcement, whitelisted IPC, exports     |
| Notebooks & Virtual FS      | `src/notebooks-manager.ts`, `src/vscode-fs.ts`, `src/config.ts`, `src/file-watcher.ts` | Per-workspace `crossnote` `Notebook` lifecycle, config merging, `vscode.workspace.fs` bridge  |
| Headless Rendering Core     | `crossnote` (`node_modules/crossnote`, bundled to `./crossnote/`)                      | Markdown parsers (`markdown-it`, `pandoc`, `markdown_yo`), math, diagrams, PKM index, exports |
| Wikilinks & Knowledge Graph | `src/wikilink-*.ts`, `src/block-id-*.ts`, `src/graph-view-provider.ts`                 | Completion, hover cards, clickable links, stub note creation, 2D Graph View webview           |
| AI Translation Subsystem    | `src/ai-translator.ts`, `src/ai-translation-cache.ts`, `src/markdown-blocks.ts`        | Block splitting/hashing, LRU disk cache, LLM streaming via `@earendil-works/pi-ai`            |

```mermaid
flowchart TD
    Inputs["Editor Edits / Scroll / Commands / Webview Clicks"] --> Common["ExtensionCommon (src/extension-common.ts)"]
    Common --> Preview["PreviewProvider (Mutex + Render Seq + CSP)"]
    Common --> PKM["Wikilink Providers & GraphViewProvider"]
    Preview --> Mgr["NotebooksManager & VSCodeFS (vscode.workspace.fs)"]
    Preview --> AI["AI Translator & Block Cache"]
    PKM --> Mgr
    Mgr --> Core["Crossnote Engine (Notebook / NoteMarkdownEngine)"]
    Preview <-->|"Whitelisted postMessage IPC"| Webview["Sandboxed WebviewPanel (React DOM)"]
    Core --> Outputs["Live DOM / Graph View / Exports / Stub Notes"]
```

### Extension Host & Common Coordinator

- **Dual Entry Points**: Desktop (`src/extension.ts`) and browser (`src/extension-web.ts`) entry points both delegate to `initExtensionCommon` in `src/extension-common.ts`, with `src/extension.ts` adding desktop-only global directory watchers.
- **Command & Event Wiring**: Registers 29 user-facing `markdown-preview-enhanced.*` commands plus internal `_crossnote.*` commands, manages `copyBlockReference` (`[[note#^id]]`), and wires editor save, change, and scroll listeners.
- **PKM Provider Registration**: Registers workspace completion, hover, and document-link providers for Markdown files.

### Preview Provider & Sandboxed Webview

- **Panel Lifecycle & Concurrency**: `PreviewProvider` (`src/preview-provider.ts`) and `PreviewCustomEditorProvider` (`src/preview-custom-editor-provider.ts`) manage `vscode.WebviewPanel` instances per workspace via `WORKSPACE_PREVIEW_PROVIDER_MAP` and `WORKSPACE_MUTEX_MAP`.
- **Render Race Prevention**: Stamps initialization and render passes with monotonic sequence counters (`initRequestSeq`, `renderRequestSeq`) and debounces typing updates (`liveUpdateDebounceMs`).
- **Hardened Webview Boundary**: `buildPreviewCSP` enforces a strict Content Security Policy, and incoming webview `postMessage` calls are validated against `WEBVIEW_MESSAGE_COMMANDS` before invoking host commands.

### Notebooks Manager & Virtual Filesystem

- **Workspace Lifecycle**: `NotebooksManager` (`src/notebooks-manager.ts`) maintains one `crossnote` `Notebook` instance per workspace folder, merges global and workspace configurations (`src/config.ts`), and keeps note/tag indices updated via `src/file-watcher.ts`.
- **Universal Filesystem Adapter**: `src/vscode-fs.ts` (`wrapVSCodeFSAsApi`) adapts `vscode.workspace.fs` into `crossnote`'s `FileSystemApi` so shared code works identically across local disk, SSH/WSL remotes, and `vscode.dev`.
- **Safety Guards**: `warnIfFilesystemRoot` blocks indexing `/` or `C:\`, and `applyPreviewScripts` gates user script execution behind VS Code workspace trust.

### Wikilink & Knowledge Management

- **Shared Core Resolution**: PKM providers (`src/block-id-completion-provider.ts`, `src/wikilink-hover-provider.ts`, `src/wikilink-document-link-provider.ts`, `src/graph-view-provider.ts`) call `crossnote`'s `resolveWikilink`, `extractHeadings`, `extractBlockIds`, and `findFragmentTargetLine` so editor navigation matches the preview.
- **Missing Note Scaffolding**: Clicking an unresolved `[[MissingNote]]` or orphan graph node invokes `createMissingMarkdownNote` (`src/utils.ts`) to create `# MissingNote` before opening it.

### AI Translation Subsystem

- **Non-Destructive Translation**: `src/ai-translator.ts`, `src/ai-translation-cache.ts`, and `src/markdown-blocks.ts` translate notes without modifying source files on disk.
- **Incremental Caching & Streaming**: Splits Markdown into syntactic blocks, reuses unchanged blocks from a local SHA-256 disk cache, streams cache misses via `@earendil-works/pi-ai` using API keys in VS Code `SecretStorage`, and feeds results back into `PreviewProvider` via `translatedMarkdownOverrides` so TOC, diagrams, math, and exports continue working.

## 3. Core Flows

### Live Editing & Incremental Preview Sync

Typing in a Markdown editor triggers debounced, sequence-stamped compilation in `crossnote` followed by an in-place Webview DOM reconciliation rather than a full iframe reload whenever script/CSS dependencies remain unchanged.

```mermaid
sequenceDiagram
    participant Ed as "VS Code Editor"
    participant Host as "ExtensionCommon"
    participant PP as "PreviewProvider"
    participant CN as "Crossnote Engine"
    participant WV as "WebviewPanel"

    Ed ->> Host: onDidChangeTextDocument(event)
    Host ->> PP: update(document.uri)
    Note over PP: Reset 300ms debounce (liveUpdateDebounceMs)
    PP ->> PP: Increment renderRequestSeq & check overrides
    PP ->> WV: postMessage("startParsingMarkdown")
    PP ->> CN: engine.parseMD(text, { isForPreview: true })
    CN -->> PP: { html, tocHTML, JSAndCssFiles, yamlConfig }
    Note over PP: Drop if renderRequestSeq is stale
    PP ->> WV: postMessage("updateHtml", html, tocHTML)
    WV ->> WV: Reconcile DOM in place
```

If `!document.isDirty`, `PreviewProvider` reads bytes directly from disk via `vscode.workspace.fs.readFile` so external edits (e.g., Git checkouts or external editors) appear immediately. If `JSAndCssFiles` or `isPresentationMode` changed, it triggers a full panel refresh via `engine.generateHTMLTemplateForPreview()` instead of `updateHtml`.

### Bidirectional Scroll Synchronization

Editor-to-preview sync runs on `onDidChangeTextEditorVisibleRanges` in `src/extension-common.ts`, computing `midLine` from the visible range and posting `changeTextEditorSelection` to the webview. Conversely, scrolling or double-clicking in the preview posts `{ command: 'revealLine', args: [uri, line] }`, which passes `WEBVIEW_MESSAGE_COMMANDS` validation and invokes `_crossnote.revealLine`. Before calling `editor.revealRange()`, `ExtensionCommon` sets `editorScrollDelay = Date.now() + 500` so the resulting editor scroll event does not echo back to the webview.

```mermaid
sequenceDiagram
    participant Ed as "VS Code Editor"
    participant Host as "ExtensionCommon"
    participant PP as "PreviewProvider"
    participant WV as "WebviewPanel"

    alt User scrolls editor
        Ed ->> Host: onDidChangeTextEditorVisibleRanges
        Note over Host: Verify Date.now() >= editorScrollDelay
        Host ->> PP: postMessageToPreview(midLine)
        PP ->> WV: postMessage("changeTextEditorSelection", midLine)
    else User scrolls or clicks in webview
        WV ->> PP: postMessage("revealLine", uri, line)
        PP ->> Host: Verify whitelist & execute _crossnote.revealLine
        Note over Host: Set editorScrollDelay = Date.now() + 500ms
        Host ->> Ed: editor.revealRange(line)
    end
```

### Incremental AI Translation & Fallback

When AI translation starts, `translateIncrementally` splits the document into syntactic blocks, checks the disk cache for each block hash, groups cache misses into contiguous runs, and streams each run sequentially into `translatedMarkdownOverrides`, triggering serialized preview refreshes (`refreshChains`) top-to-bottom. If every incremental run fails (or block splitting yields no blocks), MPE falls back to `translateWholeDocumentStreaming` with a cancellable VS Code progress notification backed by an `AbortController`, surfacing an error notification only if the whole-document stream also fails.

```mermaid
sequenceDiagram
    participant PP as "PreviewProvider"
    participant Blocks as "markdown-blocks"
    participant Cache as "Block Cache (LRU 5000)"
    participant LLM as "AI Translator (pi-ai)"
    participant WV as "WebviewPanel"

    PP ->> Blocks: splitMarkdownBlocks() & hashBlock()
    PP ->> Cache: getBlockTranslation(hash)
    Cache -->> PP: Cached hits & cache-miss runs
    PP ->> LLM: streamTranslateBlock(run 1..N)
    alt Partial/all runs succeed
        LLM -->> PP: Translated run deltas
        PP ->> Cache: setBlockTranslation(hash, translated)
        PP ->> WV: refreshPreviewWithMarkdown() via refreshChains
    else All runs fail
        PP ->> LLM: translateWholeDocumentStreaming(markdown, AbortSignal)
        LLM -->> PP: Full translated markdown
        PP ->> WV: rerenderWithMarkdown()
    end
```

## 4. Underlying Mechanics

### Data & State

`MarkdownPreviewEnhancedConfig` (`src/config.ts`) implements `crossnote`'s `NotebookConfig` to control preview modes (`Single Preview`, `Multiple Previews`, `Previews Only`), parser selection (`markdown-it`, `pandoc`, `markdown_yo`), `scrollSync`, `enableWikiLinkSyntax`, and security flags (`enableScriptExecution`, `enablePreviewScripts`). Source text flows through optional AI block overrides (`translatedMarkdownOverrides`) into either `engine.parseMD()` (incremental HTML/TOC fragments) or `engine.generateHTMLTemplateForPreview()` (full HTML5 + CSP bootstrap).

| Persistent / Cached State | Location                                                                                      | Lifecycle             | Purpose                                                                     |
| ------------------------- | --------------------------------------------------------------------------------------------- | --------------------- | --------------------------------------------------------------------------- |
| Global Config             | `~/.crossnote/` (Windows) or `$XDG_CONFIG_HOME/crossnote` / `~/.local/state/crossnote` (Unix) | Persistent            | User-wide `style.less`, `config.js`, `parser.js`, `head.html`               |
| Workspace Config          | `<workspace>/.crossnote/`                                                                     | Per-Workspace         | Repository overrides merged on top of global config                         |
| Block Translation Cache   | `<globalConfigPath>/ai-translation-cache/blocks/`                                             | Persistent (LRU 5000) | Stores `<hash>.md` content and `<hash>.meta.json` (`BlockMeta`)             |
| AI API Key Secret         | VS Code `SecretStorage` (`mpe.aiTranslation.apiKey`)                                          | Persistent Encrypted  | Stores LLM provider API key outside settings files                          |
| Graph View Preferences    | VS Code `ExtensionContext.globalState`                                                        | Persistent Global     | Saves `graphViewMode` (`'global'` / `'local'`) and `graphViewColorByFolder` |

### Concurrency & Performance

```mermaid
sequenceDiagram
    participant Edit1 as "Edit #1 (T=0ms)"
    participant Edit2 as "Edit #2 (T=100ms)"
    participant PP as "PreviewProvider (WORKSPACE_MUTEX_MAP)"
    participant CN as "Crossnote Engine"
    participant Abort as "AbortController (AI Stream)"

    Edit1 ->> PP: Init / updateMarkdown -> seq=1
    Note over PP: Workspace mutex serializes provider init
    PP ->> CN: parseMD() for seq=1
    Edit2 ->> PP: New edit -> seq=2 & abort active AI stream
    PP ->> Abort: abort()
    PP ->> CN: parseMD() for seq=2
    CN -->> PP: Result for seq=1
    Note over PP: Discard seq=1 (latestRenderRequestBySourceUri == 2)
    CN -->> PP: Result for seq=2
    PP -->> Edit2: Dispatch updateHtml for seq=2
```

`WORKSPACE_MUTEX_MAP` (`async-mutex` in `src/preview-provider.ts`) serializes `PreviewProvider` initialization per workspace, while monotonic counters (`initRequestSeq`, `renderRequestSeq`) discard out-of-order parser responses when newer edits arrive. Per-URI `AbortController` instances immediately cancel in-flight LLM streams when a note changes or restores, and `refreshChains` serializes partial translation UI refreshes so updates never drop or reorder.

To keep editor typing responsive without scanning the filesystem on every keystroke, `NotebooksManager` serves note and `#tag` completions from `crossnote`'s in-memory `notebook.notes` and `TagReferenceMap` (updated incrementally via `mtime` and `FileWatcher`). `WikilinkCompletionProvider` shares a single in-flight `imageCachePromise` across concurrent keystrokes, and Graph View / Backlinks updates compare payload hashes (`graphData.hash` and SHA-256) to skip redundant `postMessage` dispatches.

### Notable Algorithms

#### Contiguous Block-Run Merging (`translateIncrementally` in `src/preview-provider.ts`)

Translating a long note paragraph-by-paragraph wastes LLM context and incurs high request latency, while re-translating the entire file wastes tokens on unchanged sections. `splitMarkdownBlocks` (`src/markdown-blocks.ts`) partitions Markdown on blank lines while preserving YAML front matter and fenced code blocks, hashes each block with truncated 16-char SHA-256 (`hashBlock`), and merges adjacent cache misses into contiguous runs capped at `MAX_RUN_BYTES = 8192` and `MAX_RUN_BLOCKS = 20`:

![Contiguous block-run merging for incremental AI translation](./attachments/contiguous_block_run_merging.jpg)

When Run 1 finishes streaming, `splitMarkdownBlocks` splits the translated output: if the block count matches `run.indices.length`, blocks align 1:1 and populate the disk cache; otherwise, the full run translation lands in `run.startIndex` and the remaining slots in the run are blanked to keep document structure intact.

#### Block-ID Fuzzy Suggester (`rankByCloseness` in `src/wikilink-hover-provider.ts`)

When hovering over an unresolved `[[Note^typo]]` link, `rankByCloseness` ranks candidate `^block-id` anchors by case-insensitive substring containment first (`contains = 0` if matched, `1` otherwise) and two-row Levenshtein edit distance second, surfacing the top 5 _"Did you mean"_ suggestions:

![Block-ID fuzzy suggester ranking example](./attachments/block_id_fuzzy_suggester.jpg)

## 5. Runtime, Configuration & Isolation

### Configuration

`NotebooksManager.loadNotebookConfig` resolves configuration in five layers:

1. `crossnote` built-in defaults (`getDefaultNotebookConfig()`).
2. VS Code settings (`markdown-preview-enhanced.*`).
3. Global customization files from `globalConfigPath`, always read through a local `file://` adapter so remote SSH/WSL workspaces still inherit the user's local styles and hooks.
4. Workspace overrides from `<workspace>/.crossnote/` (with `globalCss` concatenated and `previewTheme` mapped from `previewColorScheme`).
5. Host-enforced security gating via `applyPreviewScripts`: `notebook.previewScriptsEnabled` is enabled only when both `vscode.workspace.isTrusted` and `enablePreviewScripts` are true, preventing untrusted repositories from self-enabling script execution in `.crossnote/` or `.vscode/settings.json`.

### Execution & Isolation

MPE compiles into two runtime targets sharing `ExtensionCommon`:

- **Desktop Node.js (`out/native/extension.js`)**: Full OS access supporting external CLI renderers/exporters (Headless Chrome/Puppeteer, Pandoc, PrinceXML, Calibre `ebook-convert`, D2, Java + `plantuml.jar`, ImageMagick, LaTeX), `node-tikzjax`, `markdown_yo` WASM/native binary, and disk caching.
- **Web Extension (`out/web/extension.js`)**: Runs in a browser Web Worker (`vscode.dev`, `github.dev`) using `vscode.workspace.fs`, `markdown-it`, remote Kroki PlantUML rendering (`https://kroki.io/plantuml/svg/`), and webview assets loaded from `cdn.jsdelivr.net`.

The preview `WebviewPanel` runs under `buildPreviewCSP` (`object-src 'none'`, `form-action 'none'`, scripts/styles restricted to `panel.webview.cspSource` and `https:`). All webview-to-host IPC passes through `postMessage` and is strictly checked against `WEBVIEW_MESSAGE_COMMANDS` plus active-source-URI verification to prevent blind command execution vulnerabilities (GHSA-83c6-hcjv-pvmg).

### Error Handling & Recovery

- **Filesystem Root Guard**: `warnIfFilesystemRoot` detects `/` or `C:\` workspaces and disables note-relation indexing (warning once per session) to prevent recursive OS traversal.
- **Wikilink & URI Recovery**: Unresolved note hovers fall back from `notebook.resolveWikilink()` to same-directory `stat` and workspace basename search; clicking missing wikilinks creates stub notes; `clickTagA` decodes hex-encoded `vscode-resource` authorities so links resolve across WSL and SSH-Remote workspaces.
- **Stale Renders & Stream Failures**: Out-of-date renders are dropped silently; failed incremental AI runs fall back to whole-document streaming.

## 6. Ecosystem & Extensibility

### Plugins, Hooks & Integrations

Users customize rendering globally or per workspace via four `.crossnote/` hooks: `style.less` (custom CSS/themes), `config.js` (engine config), `parser.js` (lifecycle hooks `onWillParseMarkdown`, `onDidParseMarkdown`, `onWillTransformMarkdown`, `onDidTransformMarkdown`, and `extendMarkdownIt` for custom `markdown-it` plugins), and `head.html` (custom `<head>` tags/scripts when trusted). MPE also integrates external CLI compilers (Pandoc, Prince, Chrome, D2, PlantUML) and multi-provider LLMs via `@earendil-works/pi-ai` (OpenAI, Anthropic, Google, etc.).

### APIs, Protocols & Registries

MPE exposes 29 public `markdown-preview-enhanced.*` commands in `package.json`, internal `_crossnote.*` webview commands, `crossnote`'s `FileSystemApi` via `wrapVSCodeFSAsApi`, and a bidirectional `postMessage` IPC protocol (`updateHtml`, `startParsingMarkdown`, `changeTextEditorSelection`, `backlinks`, `graphData`, `setActiveFile`, `revealLine`, `runCodeChunk`). It is distributed on the Visual Studio Marketplace and Open VSX Registry under publisher `shd101wyy`.

### Key Dependencies & Related Projects

| Dependency              | Role                      | Why Chosen                                                                                      |
| ----------------------- | ------------------------- | ----------------------------------------------------------------------------------------------- |
| `crossnote` (`0.9.33`)  | Core Markdown engine      | Headless rendering engine unifying diagram compilers, math engines, PKM indexing, and exporters |
| `@earendil-works/pi-ai` | Multi-provider LLM client | Lightweight ESM streaming interface across OpenAI, Anthropic, and Google models                 |
| `async-mutex`           | Concurrency lock          | Serializes async `PreviewProvider` initialization per workspace                                 |
| `crypto-js`             | Cryptographic hashing     | Cross-platform SHA-256 hashing across Node.js and browser Web Workers without `node:crypto`     |
| `esbuild`               | Bundler                   | Produces tree-shaken native (`node16`) and browser (`es2020`) CJS bundles                       |

MPE builds atop standalone `crossnote` (also used as a CLI/library outside VS Code) and aligns with Obsidian-style wikilink/block-ID conventions and Quarto (`.qmd`) authoring.

## 7. Distribution & Monetization

### Build & Distribution

The build combines Gulp (`gulpfile.js`) and `esbuild` (`build.js`): `gulp copy-files` extracts prebuilt webview bundles, styles, and dependencies from `node_modules/crossnote/out/` into `./crossnote/`; `gulp clean-out` wipes `./out/`; and `node build.js` compiles `out/native/extension.js` (Node16 CJS) and `out/web/extension.js` (Browser ES2020 CJS with `esbuild-plugin-polyfill-node`) in parallel before copying `node-tikzjax/tex`, `jsdom`'s `xhr-sync-worker.js`, and `markdown_yo_wasm_api.wasm`. Automated GitHub Actions release workflows publish `.vsix` packages to the Visual Studio Marketplace, Open VSX Registry, and GitHub Releases.

### Licensing & Monetization

MPE is 100% free and open-source under the **University of Illinois/NCSA Open Source License**. There are no paid tiers, feature gating, or telemetry; optional sponsorship is accepted via GitHub Sponsors (`https://github.com/sponsors/shd101wyy/`).

## 8. Design Trade-offs & Limitations

### Key Design Trade-offs

| Decision / Pattern            | Benefits                                                             | Trade-offs                                                                             |
| ----------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Headless `crossnote` core     | Reuses parsing, diagrams, and PKM across CLI and editor integrations | Requires cross-repo releases and Gulp asset copying into `./crossnote/`                |
| Strict command whitelist      | Prevents blind webview command execution (GHSA-83c6-hcjv-pvmg)       | Every new webview action must be explicitly added to `WEBVIEW_MESSAGE_COMMANDS`        |
| `vscode.workspace.fs` adapter | Identical extension logic across desktop, SSH/WSL, and `vscode.dev`  | File existence checks require async promises (`await fs.stat()`) instead of sync calls |
| `Previews Only` custom editor | Renders Markdown directly inside standard editor tabs                | Mutates global `workbench.editorAssociations` and replaces the text editor tab         |

### Known Limitations

- **Web Extension Exports**: CLI-dependent exports (Pandoc, PrinceXML, Headless Chrome PDF/images, eBook) and `openInBrowser` are unavailable in `vscode.dev`, returning `"Not supported in MPE web extension."`.
- **Web AI Translation Cache**: `src/ai-translation-cache.ts` calls `node:fs` (polyfilled in the browser bundle) inside `try/catch`, so block translation disk caching is a no-op in pure browser sessions.
- **Filesystem Root Workspaces**: Opening `/` or `C:\` disables workspace note-relation indexing to avoid OS-wide recursive `stat` traversal.
- **Shared Code Constraints**: Shared providers must route workspace I/O through `vscode.workspace.fs` (never raw Node `fs`) and never execute unvalidated webview commands.

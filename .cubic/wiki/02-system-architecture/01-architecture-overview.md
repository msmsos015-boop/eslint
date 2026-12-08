---
title: "System Architecture Overview"
wiki_page_id: "architecture-overview"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](AGENTS.md)
- [lib/cli-engine/formatters/html.js](lib/cli-engine/formatters/html.js)
- [lib/linter/timing.js](lib/linter/timing.js)
- [Makefile.js](Makefile.js)
- [package.json](package.json)
- [README.md](README.md)
</details>

# System Architecture Overview

ESLint identifies and reports patterns in ECMAScript/JavaScript code using an Abstract Syntax Tree (AST). It employs a pluggable architecture where every linting rule exists as a plugin that can be added at runtime. The system leverages the Espree parser to convert source code into an AST for evaluation against configured rules.

Sources: [README.md:16-20](README.md#L16-L20), [package.json:115-121](package.json#L115-L121)

## Core Layered Architecture

The system uses a strict hierarchical layering where each layer only communicates with the layer immediately below it. This structure ensures separation of concerns between CLI handling, file system operations, and pure linting logic.

### Architectural Layers

| Layer | Responsibility | Primary Component |
| :--- | :--- | :--- |
| **CLI Entry** | Entry point for shell execution. | `bin/eslint.js` |
| **CLI Controller** | Manages `argv`, console output, and exit codes. | `lib/cli.js` |
| **Engine** | Owns FS access, config loading, and plugin resolution. | `lib/eslint/eslint.js` |
| **Linter** | Pure synchronous logic: AST traversal and event emission. | `lib/linter/linter.js` |
| **Rules** | Inspects AST nodes and reports problems via visitors. | `lib/rules/*.js` |

Sources: [AGENTS.md:46-55](AGENTS.md#L46-L55)

### Request Flow Diagram

The following diagram illustrates the synchronous call chain from the CLI entry point down to individual rule execution.

```mermaid
flowchart TD
    A[bin/eslint.js] --> B[lib/cli.js]
    B --> C[lib/eslint/eslint.js]
    C --> D[lib/linter/linter.js]
    D --> E[lib/rules/*.js]
    
    subgraph Core_Logic
    D
    E
    end
    
    subgraph IO_Layer
    C
    end
```

Sources: [AGENTS.md:46-51](AGENTS.md#L46-L51)

## Key System Components

### Linter (The Engine)
The `Linter` class is the core processing unit. It is pure and synchronous, meaning it performs no file I/O or network requests. Its `verify()` method parses text, traverses the AST, and emits events that rules subscribe to for analysis.

Sources: [AGENTS.md:52-55](AGENTS.md#L52-L55)

### Configuration System
ESLint uses a "flat config" system implemented in `lib/config/`. The `config-loader.js` identifies and loads `eslint.config.js`, while normalization and validation are handled by `flat-config-array.js` and `flat-config-schema.js`.

Sources: [AGENTS.md:58-60](AGENTS.md#L58-L60), [README.md:43-58](README.md#L43-L58)

### Language Implementation
Language-specific logic, including the `SourceCode` abstraction, is housed in `lib/languages/js/`. This abstraction allows ESLint to treat JavaScript as one of many potential supported languages through a plugin interface.

Sources: [AGENTS.md:61-63](AGENTS.md#L61-L63)

## Data Flow and Transformation

The data flow follows a transformation from raw source text to a structured report.

```mermaid
sequenceDiagram
    participant FS as File System
    participant ESLint as Engine (ESLint Class)
    participant Linter as Linter (verify)
    participant Parser as Espree/Parser
    participant Rules as Rules (Visitors)

    ESLint->>FS: Read Source Code
    ESLint->>Linter: verify(text, config)
    Linter->>Parser: parse(text)
    Parser-->>Linter: AST
    Linter->>Rules: Emit Node Events
    Rules->>Linter: Report Problems
    Linter-->>ESLint: Array of Messages
    ESLint-->>FS: Write/Format Results
```

Sources: [AGENTS.md:46-63](AGENTS.md#L46-L63), [lib/cli-engine/formatters/html.js:192-205](lib/cli-engine/formatters/html.js#L192-L205)

## Build and Tooling Infrastructure

The project uses a `Makefile.js` (based on ShellJS) for task automation rather than a standard Unix Makefile.

### Automation Tasks
*  **Linting:** `npm run lint` validates JavaScript, documentation, and rule types.
*  **Testing:** `npm test` executes the full suite, including Mocha unit tests and fuzzer runs.
*  **Site Generation:** `target.gensite` generates the documentation website and rule index.
*  **Performance:** `target.perf` measures rule execution times using Hyperfine.

Sources: [Makefile.js:332-402](Makefile.js#L332-L402), [AGENTS.md:29-41](AGENTS.md#L29-L41)

### Timing and Performance
ESLint tracks the performance of individual rules when the `TIMING` environment variable is enabled. The `lib/linter/timing.js` module collects execution durations and outputs a summary table of the most time-consuming rules.

Sources: [lib/linter/timing.js:63-100](lib/linter/timing.js#L63-L100)

## Conclusion

ESLint’s architecture is defined by a rigid separation between environment-dependent operations (CLI/FS) and pure logic (Linting/Rules). Its pluggable nature relies on AST traversal and event-based communication, allowing the core engine to remain language-agnostic while providing detailed pattern analysis for JavaScript.

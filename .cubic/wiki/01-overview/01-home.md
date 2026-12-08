---
title: "ESLint Overview"
wiki_page_id: "home"
---

<details>
<summary>Relevant source files</summary>
The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [AGENTS.md](AGENTS.md)
- [package.json](package.json)
- [tests/lib/api.js](tests/lib/api.js)
- [Makefile.js](Makefile.js)
- [tests/lib/linter/linter.js](tests/lib/linter/linter.js)
</details>

# ESLint Overview

ESLint identifies and reports patterns found in ECMAScript/JavaScript code. It uses an Abstract Syntax Tree (AST) to evaluate code patterns and is designed to be completely pluggable. Every rule in ESLint is a plugin that you can add or configure at runtime.
Sources: [README.md:16-21](README.md#L16-L21), [AGENTS.md:58-61](AGENTS.md#L58-L61)

## System Architecture

ESLint uses a strict layered architecture where each layer only interacts with the layers below it. The system separates the concerns of command-line interaction, file system access, and core linting logic.
Sources: [AGENTS.md:46-56](AGENTS.md#L46-L56)

### Architecture Layers

The following diagram illustrates the flow of a linting request through the system components.

```mermaid
flowchart TD
    A[bin/eslint.js] -->|CLI Entry| B[lib/cli.js]
    B -->|Exit Codes & Console| C[lib/eslint/eslint.js]
    C -->|FileSystem & Configs| D[lib/linter/linter.js]
    D -->|AST Traversal| E[lib/rules/*.js]
    
    subgraph Core_Engine
    C
    D
    end
    
    subgraph Logic_Layer
    E
    end
```

The diagram shows the synchronous progression from the command line entry point to individual rule execution.
Sources: [AGENTS.md:48-56](AGENTS.md#L48-L56)

### Component Responsibilities

| Layer | Component | Primary Responsibility | Side Effects |
| :--- | :--- | :--- | :--- |
| **CLI** | `lib/cli.js` | Reads `argv` and sets exit codes. | Writes to console. |
| **Orchestration** | `lib/eslint/` | Manages file resolution, config loading, and plugins. | Accesses file system. |
| **Core** | `lib/linter/` | Pure logic for parsing text and traversing AST. | None (Pure & Sync). |
| **Analysis** | `lib/rules/` | Inspects specific AST nodes and reports problems. | None. |

Sources: [AGENTS.md:48-61](AGENTS.md#L48-L61)

## Core Classes and APIs

The project exposes several primary classes through its public API, including `ESLint`, `Linter`, and `SourceCode`.
Sources: [tests/lib/api.js:19-33](tests/lib/api.js#L19-L33)

### Linter Class
The `Linter` class performs the actual linting of source code text. It is a pure JavaScript component that does not perform I/O. The `verify()` method parses text, traverses the resulting AST, and emits events that rules subscribe to for analysis.
Sources: [AGENTS.md:58-61](AGENTS.md#L58-L61), [tests/lib/linter/linter.js:77-80](tests/lib/linter/linter.js#L77-L80)

### ESLint Class
The `ESLint` class serves as the primary high-level API. It manages environmental concerns including:
- Loading configuration files (e.g., `eslint.config.js`).
- Resolving plugins and formatters.
- Processing files and globs on the file system.
Sources: [AGENTS.md:53-56](AGENTS.md#L53-L56), [tools/generate-formatter-examples.js:58-62](tools/generate-formatter-examples.js#L58-L62)

### SourceCode Class
`SourceCode` represents the parsed AST along with the original source text and metadata like comments and tokens.
Sources: [AGENTS.md:69-72](AGENTS.md#L69-L72), [tests/lib/languages/js/source-code/source-code.js:46-52](tests/lib/languages/js/source-code/source-code.js#L46-L52)

## Configuration System

ESLint utilizes a "flat config" system typically defined in an `eslint.config.js` file. Configurations define rules, language options, and file patterns.
Sources: [README.md:45-58](README.md#L45-L58), [AGENTS.md:65-68](AGENTS.md#L65-L68)

### Rule Configuration Levels

Rules are configured using specific error levels that dictate how ESLint reports findings and affects execution.
Sources: [README.md:61-68](README.md#L61-L68)

- **"off" or 0**: Disables the rule entirely.
- **"warn" or 1**: Reports findings as warnings without affecting the final process exit code.
- **"error" or 2**: Reports findings as errors, causing the CLI to exit with a non-zero code.

### Language Options
The `languageOptions` object defines the execution environment and parsing requirements.
Sources: [tests/lib/linter/linter.js:151-175](tests/lib/linter/linter.js#L151-L175), [tools/check-rule-examples.js:44-50](tools/check-rule-examples.js#L44-L50)

```javascript
// Example Language Configuration
{
    languageOptions: {
        ecmaVersion: "latest", // Defaults to latest supported standard
        sourceType: "module",  // "module", "script", or "commonjs"
        globals: {
            varName: "readonly" // Defines global variables
        }
    }
}
```

Sources: [README.md:104-106](README.md#L104-L106), [tests/lib/linter/linter.js:256-260](tests/lib/linter/linter.js#L256-L260)

## Rules and Plugins

Rules are the fundamental units of analysis. Each rule exports a `meta` object containing documentation and a `create` function that returns AST visitor methods.
Sources: [AGENTS.md:83-88](AGENTS.md#L83-L88)

### Rule Execution Flow

```mermaid
sequenceDiagram
    participant Linter
    participant Traverser
    participant Rule
    Linter->>Linter: verify(text, config)
    Linter->>Traverser: traverse(AST)
    loop For each Node
        Traverser->>Rule: call visitor(node)
        alt Problem Found
            Rule->>Linter: context.report(problem)
        end
    end
    Linter-->>User: Array of LintMessages
```

The diagram describes how the Linter coordinates AST traversal and rule notifications.
Sources: [AGENTS.md:58-61](AGENTS.md#L58-L61), [tests/lib/linter/linter.js:518-540](tests/lib/linter/linter.js#L518-L540)

### Rule Types
Rules are categorized into three primary types defined in their metadata:
1. **problem**: Code that may break or is likely a bug.
2. **suggestion**: Code that can be improved but is not a bug.
3. **layout**: Concerns regarding whitespace and formatting.
Sources: [AGENTS.md:84-85](AGENTS.md#L84-L85)

## Development and Build Tools

The project manages complex build and maintenance tasks through a custom `Makefile.js` script using `shelljs`.
Sources: [AGENTS.md:41-43](AGENTS.md#L41-L43), [Makefile.js:35-43](Makefile.js#L35-L43)

### Key Build Commands

| Command | Action |
| :--- | :--- |
| `npm test` | Runs rule checks, mocha unit tests, coverage, and the fuzzer. |
| `npm run lint` | Lints all project files including JS, Markdown, and configuration. |
| `npm run build:site` | Generates the documentation website. |
| `node Makefile.js perf` | Runs performance benchmarks using `hyperfine`. |

Sources: [AGENTS.md:27-35](AGENTS.md#L27-L35), [package.json:65-85](package.json#L65-L85), [Makefile.js:685-700](Makefile.js#L685-L700)

### Security and Releases
ESLint follows a two-week release cycle. It adheres to Semantic Versioning (SemVer), but with specific interpretations:
- **Minor Releases**: May report more linting errors than previous versions (due to bug fixes or new rules).
- **Patch Releases**: Intended to be strictly non-breaking, typically containing bug fixes that reduce reported errors.
Sources: [README.md:144-150](README.md#L144-L150), [README.md:167-175](README.md#L167-L175)

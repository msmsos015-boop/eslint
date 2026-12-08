---
title: "ESLint Core Class"
wiki_page_id: "eslint-class"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](AGENTS.md)
- [lib/linter/linter.js](lib/linter/linter.js)
- [lib/eslint/eslint.js](lib/eslint/eslint.js)
- [lib/languages/js/source-code/source-code.js](lib/languages/js/source-code/source-code.js)
- [README.md](README.md)
- [tools/generate-formatter-examples.js](tools/generate-formatter-examples.js)
</details>

# ESLint Core Class

The `ESLint` class serves as the primary Node.js API for identifying and reporting patterns in ECMAScript/JavaScript code. It encapsulates high-level operations such as file system access, configuration loading, and plugin management. This class acts as a coordinator between the user's input and the lower-level `Linter` engine.

Sources: [README.md](README.md), [AGENTS.md](AGENTS.md)

## Architecture and Responsibilities

The `ESLint` class occupies a specific layer in the system architecture. It handles asynchronous operations and external environmental interactions that lower layers are forbidden from performing.

- **File System Ownership**: `ESLint` manages file and glob resolution, as well as loading configurations from the disk.
- **Dependency Management**: It loads plugins, parsers, and formatters required for the linting process.
- **Separation of Concerns**: Unlike the `Linter` class, which is pure and synchronous, the `ESLint` class handles the I/O-bound tasks necessary to prepare for linting.

Sources: [AGENTS.md](AGENTS.md)

### Layered Data Flow
The following diagram illustrates the position of the `ESLint` class within the overall system execution flow.

```mermaid
flowchart TD
    CLI[bin/eslint.js] --> CLI_LIB[lib/cli.js]
    CLI_LIB --> ESLINT_CLASS[lib/eslint/eslint.js]
    ESLINT_CLASS --> LINTER_CLASS[lib/linter/linter.js]
    LINTER_CLASS --> RULES[lib/rules/*.js]
```

The execution starts at the CLI, moves through the `ESLint` class for environment preparation, and finally reaches the synchronous `Linter` and individual rules.

Sources: [AGENTS.md](AGENTS.md)

## Key Functions and API

The `ESLint` class provides methods to process text and files, returning results that include counts of errors and warnings.

### Linting Methods

| Method | Description |
| :--- | :--- |
| `lintFiles(patterns)` | Lints files matching the provided glob patterns. |
| `lintText(code, options)` | Lints a string of code. Useful for editors or standard input. |
| `loadFormatter(name)` | Loads a formatter by name to process linting results. |

Sources: [tools/generate-formatter-examples.js:68-80](tools/generate-formatter-examples.js#L68-L80), [lib/eslint/eslint.js](lib/eslint/eslint.js)

### Interaction with Linter and SourceCode

While `ESLint` manages the environment, it uses the `Linter` class to perform the actual analysis. The `Linter` class operates on `SourceCode` objects, which represent the Abstract Syntax Tree (AST) and the original text.

```mermaid
sequenceDiagram
    participant E as ESLint Class
    participant L as Linter Class
    participant S as SourceCode
    E->>L: verify(text, config)
    L->>S: new SourceCode(text, ast)
    L->>L: Run Rules on AST
    L-->>E: return LintMessages[]
```

`ESLint` prepares the configuration and text, then passes them to `Linter.verify()`. The `Linter` creates a `SourceCode` instance to facilitate AST traversal for rules.

Sources: [tests/lib/linter/linter.js](tests/lib/linter/linter.js), [tests/lib/languages/js/source-code/source-code.js](tests/lib/languages/js/source-code/source-code.js)

## Configuration Handling

The `ESLint` class manages "flat config" files (e.g., `eslint.config.js`). It normalizes these configurations before passing them to the linter.

- **Validation**: It ensures that rules exist and that their schemas are valid.
- **Normalization**: It converts short-hand rule severities (like `1` or `2`) into internal representations.
- **Language Options**: It resolves `ecmaVersion`, `sourceType`, and `parser` settings.

Sources: [tests/lib/linter/linter.js:103-240](tests/lib/linter/linter.js#L103-L240)

### Configuration Fields

| Field | Type | Purpose |
| :--- | :--- | :--- |
| `languageOptions` | Object | Defines `ecmaVersion`, `sourceType`, and custom parsers. |
| `rules` | Object | Map of rule IDs to their severity and options. |
| `plugins` | Object | Custom extensions providing new rules or environments. |
| `linterOptions` | Object | Global settings like `reportUnusedDisableDirectives`. |

Sources: [tests/lib/linter/linter.js:2830-2860](tests/lib/linter/linter.js#L2830-L2860), [README.md](README.md)

## Results and Formatting

After linting, the class produces `LintResult` objects. These results are typically passed to a formatter to generate user-readable output (e.g., HTML, Stylish, JSON).

- **Error Counts**: Results include `errorCount`, `warningCount`, and `fatalErrorCount`.
- **Messages**: Each message contains the `ruleId`, `severity`, `line`, and `column`.
- **Autofix**: If `fix: true` is provided in options, the class applies fixes to the code and provides the `fixed` status in the result.

Sources: [tests/lib/linter/linter.js:3160-3180](tests/lib/linter/linter.js#L3160-L3180), [tests/lib/cli-engine/formatters/html.js](tests/lib/cli-engine/formatters/html.js)

## Summary

The `ESLint` Core Class is the operational hub of the library. It abstracts complex file system and configuration logic, providing a clean asynchronous API for developers. By coordinating the lifecycle from input patterns to formatted reports, it ensures that the core linting engine remains a pure, environment-agnostic component.

Sources: [AGENTS.md](AGENTS.md), [README.md](README.md)

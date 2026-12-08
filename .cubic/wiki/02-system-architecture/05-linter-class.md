---
title: "Linter Class & Execution Context"
wiki_page_id: "linter-class"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [lib/linter/linter.js](lib/linter/linter.js)
- [lib/linter/file-context.js](lib/linter/file-context.js)
- [tests/lib/linter/linter.js](tests/lib/linter/linter.js)
- [tests/lib/linter/file-report.js](tests/lib/linter/file-report.js)
- [tests/lib/languages/js/source-code/source-code.js](tests/lib/languages/js/source-code/source-code.js)
- [AGENTS.md](AGENTS.md)
</details>

# Linter Class & Execution Context

The `Linter` class provides the core, synchronous logic for identifying and reporting patterns in source code. It operates as a pure component that avoids file system access, console output, and Node-specific APIs. Instead, it parses text, traverses an Abstract Syntax Tree (AST), and manages the lifecycle of rules through a specialized execution context.

The execution context ensures that each rule operates in isolation while receiving necessary metadata about the file being analyzed. This system supports multi-language linting, flat configuration normalization, and complex autofixing through iterative passes.

Sources: [AGENTS.md:73-77](AGENTS.md#L73-L77), [tests/lib/linter/linter.js:46-50](tests/lib/linter/linter.js#L46-L50)

## Architecture and Core Components

The `Linter` acts as the engine that coordinates between the source code, the configuration, and the rules. It uses a `SourceCode` object to represent the parsed AST and its metadata.

### Core Processing Flow
When `verify()` or `verifyAndFix()` is called, the `Linter` performs a series of steps to initialize the environment and execute rules.

```mermaid
flowchart TD
    A[Linter.verify] --> B[Initialize FileContext]
    B --> C[Parse Source Code]
    C --> D[Initialize SourceCode Object]
    D --> E[Normalize Flat Config]
    E --> F[Run Rule Visitors]
    F --> G[Collect LintMessages]
    G --> H[Return Results]
```

The diagram shows the synchronous path taken by the Linter to process a single file.
Sources: [AGENTS.md:76-78](AGENTS.md#L76-L78), [tests/lib/linter/linter.js:1074-1085](tests/lib/linter/linter.js#L1074-L1085)

### Key Classes and Structures

| Component | Description |
| :--- | :--- |
| `Linter` | The main class orchestrating the linting process. It is pure and synchronous. |
| `SourceCode` | An abstraction of the source text, including the AST, tokens, comments, and scope manager. |
| `FileContext` | Manages the specific state of a file during linting, including configuration and preprocessors. |
| `FileReport` | Tracks messages, warnings, and fixes reported by rules for a specific file. |
| `RuleContext` | The object passed to each rule's `create` method, providing APIs like `report()`. |

Sources: [AGENTS.md:76-78](AGENTS.md#L76-L78), [tests/lib/linter/file-report.js:65-72](tests/lib/linter/file-report.js#L65-L72), [tests/lib/languages/js/source-code/source-code.js:52-65](tests/lib/languages/js/source-code/source-code.js#L52-L65)

## Execution Context and Rule API

The `Linter` passes a `context` object to rules, which serves as the interface between the rule logic and the internal engine.

### Rule Lifecycle
Rules export a `meta` object and a `create` function. The `Linter` invokes `create(context)`, and the rule returns an object with visitor methods (e.g., `Program`, `Identifier`) that the `Linter` calls during AST traversal.

```mermaid
sequenceDiagram
    participant L as Linter
    participant C as RuleContext
    participant R as Rule
    L->>R: create(context)
    R-->>L: Return visitor methods
    L->>L: Traverse AST
    L->>R: Call visitor (e.g., Program)
    R->>C: context.report(descriptor)
    C->>L: Store LintMessage
```

The sequence diagram illustrates how a rule interacts with the Linter and its Context during traversal.
Sources: [AGENTS.md:85-92](AGENTS.md#L85-L92), [tests/lib/linter/linter.js:1140-1160](tests/lib/linter/linter.js#L1140-L1160)

### Reporting and Location Information
Rules report problems using `context.report()`. The `FileReport` class translates these reports into `LintMessage` objects, handling 0-based or 1-based line/column conversions depending on the language implementation.

*  **Mapping Locations**: Reports can target a specific AST node or a `loc` object.
*  **Message Interpolation**: Placeholders like `{{name}}` are replaced with data provided in the report descriptor.
*  **Unique Ranges**: The system ensures that fix ranges are unique to prevent overlapping conflicts during autofixing.

Sources: [tests/lib/linter/file-report.js:77-100](tests/lib/linter/file-report.js#L77-L100), [tests/lib/linter/file-report.js:1072-1090](tests/lib/linter/file-report.js#L1072-L1090)

## Language and Configuration Handling

The `Linter` supports multiple languages and configuration styles. It defaults to flat configuration, which normalizes settings before execution.

### Language Options
The execution context provides access to `languageOptions`, allowing rules to behave differently based on the ECMAScript version or source type.

| Option | Effect |
| :--- | :--- |
| `ecmaVersion` | Controls global variables and parsing capabilities (e.g., 5, 2015, "latest"). |
| `sourceType` | Determines if the code is a "script", "module", or "commonjs". |
| `parser` | Specifies a custom parser to generate the AST. |
| `globals` | Defines additional global variables as "readonly", "writable", or "off". |

Sources: [tests/lib/linter/linter.js:119-140](tests/lib/linter/linter.js#L119-L140), [tests/lib/linter/linter.js:250-265](tests/lib/linter/linter.js#L250-L265)

### Inline Directives
The `Linter` parses and respects inline comments (directives) that modify the execution context dynamically:
*  `/*eslint-disable*/` and `/*eslint-enable*/`: Suppress or restore reporting for specific rules.
*  `/*global*/`: Declare variables in the global scope.
*  `/*exported*/`: Mark variables as used in the global scope.

Sources: [tests/lib/linter/linter.js:1435-1450](tests/lib/linter/linter.js#L1435-L1450), [tests/lib/linter/linter.js:1745-1760](tests/lib/linter/linter.js#L1745-L1760)

## Verification and Autofixing

The `Linter` provides two primary methods for execution: `verify()` and `verifyAndFix()`.

### Autofix Iteration
`verifyAndFix()` applies fixes in multiple passes. If a rule provides a `fix` function, the `Linter` applies the change to the source text and re-runs verification on the updated text. This continues until no more fixes are available or a maximum of 10 passes is reached.

```mermaid
flowchart TD
    Start[Start Fix Pass] --> Verify[Run verify]
    Verify --> HasFixes{Has Fixes?}
    HasFixes -- Yes --> Apply[Apply Fixes to Text]
    Apply --> MaxPass{Pass < 10?}
    MaxPass -- Yes --> Verify
    MaxPass -- No --> End[Return Final Result]
    HasFixes -- No --> End
```

The flow shows the iterative loop used by the Linter to apply autofixes safely.
Sources: [tests/lib/linter/linter.js:3160-1175](tests/lib/linter/linter.js#L3160-L1175), [tests/lib/linter/linter.js:3185-3200](tests/lib/linter/linter.js#L3185-L3200)

### Protection against Circular Fixes
The `Linter` detects circular autofixes where two or more rules repeatedly revert each other's changes. If a circular fix is detected, the `Linter` stops the fixing process and emits a warning through the `WarningService`.

Sources: [tests/lib/linter/linter.js:3310-3330](tests/lib/linter/linter.js#L3310-L3330)

## Summary

The `Linter` class and its execution context form the core engine of ESLint. By maintaining a strict boundary against I/O and environment-specific APIs, the `Linter` ensures high performance and portability. The context system allows rules to remain simple AST-pattern matchers while the engine handles complex tasks like configuration merging, directive processing, and iterative autofixing.

---
title: "Plugins and Processor Services"
wiki_page_id: "plugins-processors"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [lib/services/processor-service.js](lib/services/processor-service.js)
- [tests/lib/services/processor-service.js](tests/lib/services/processor-service.js)
- [lib/config/config.js](lib/config/config.js)
- [tests/lib/linter/linter.js](tests/lib/linter/linter.js)
- [AGENTS.md](AGENTS.md)

</details>

# Plugins and Processor Services

Plugins and processor services allow ESLint to extend its core functionality to different file formats and custom rule sets. Plugins act as containers for rules, processors, languages, and configurations. The processor service manages the lifecycle of text transformation, enabling ESLint to extract and lint embedded code blocks within non-JavaScript files, such as Markdown or HTML.

Sources: [AGENTS.md:88-100](AGENTS.md#L88-L100), [lib/config/config.js:460-480](lib/config/config.js#L460-L480)

## Plugin Architecture and Resolution

Plugins provide modular extensions to the ESLint environment. Each plugin can export a set of rules, processors, or language definitions. ESLint resolves these components using a naming convention that combines the plugin namespace and the specific object name.

### Object Identification
ESLint uses a specific parsing logic to separate the plugin identifier from the object name. If an ID contains a slash, the part before the last slash is treated as the plugin name (supporting scoped npm packages), and the part after is the object name.

Sources: [lib/config/config.js:145-168](lib/config/config.js#L145-L168), [lib/config/config.js:315-325](lib/config/config.js#L315-L325)

```mermaid
flowchart TD
    A[Input Identifier] --> B{Contains / ?}
    B -- Yes --> C{Starts with @ ?}
    B -- No --> D[Plugin: @, Object: Input]
    C -- Yes --> E[Plugin: Up to last /, Object: After last /]
    C -- No --> F[Plugin: Up to first /, Object: After first /]
```

This diagram illustrates how ESLint parses rule and processor identifiers from configuration strings.
Sources: [lib/config/config.js:145-168](lib/config/config.js#L145-L168)

### Language Support Validation
The `Config` class validates whether a rule supports the language of the file currently being linted. If a rule defines a `meta.languages` array, the system checks the normalized language name against this list. Wildcards like `*` or `plugin/*` allow broad support across multiple languages or namespaces.

Sources: [lib/config/config.js:352-404](lib/config/config.js#L352-L404), [lib/config/config.js:685-700](lib/config/config.js#L685-L700)

## Processor Service Operations

The `ProcessorService` coordinates the transformation of source text before and after the linting process. It ensures that processors receive the correct file metadata and handles the transition between the raw file and individual code blocks.

### Preprocessing Logic
The `preprocessSync` function executes the processor's `preprocess` method. It passes the raw file body and the physical file path. The preprocessor returns an array of code blocks, which the service converts into `VFile` instances for individual linting.

Sources: [lib/services/processor-service.js:1-50](lib/services/processor-service.js#L1-L50), [tests/lib/services/processor-service.js:23-40](tests/lib/services/processor-service.js#L23-L40)

| Operation | Input | Output | Description |
| :--- | :--- | :--- | :--- |
| `preprocessSync` | `VFile`, `Config` | `Object` | Extracts code blocks from source text. |
| `postprocessSync`| `VFile`, `Messages[][]`, `Config` | `Messages[]` | Maps block messages back to the original file. |

Sources: [lib/services/processor-service.js:1-100](lib/services/processor-service.js#L1-L100), [tests/lib/services/processor-service.js:106-135](tests/lib/services/processor-service.js#L106-L135)

### Block Naming and Subpaths
When a preprocessor extracts multiple blocks, the `ProcessorService` assigns each block a unique path. This path combines the original filename with an index and the block's suggested filename (e.g., `file.md/0_block.js`). This enables targeted configuration for specific blocks using glob patterns.

Sources: [tests/lib/services/processor-service.js:42-70](tests/lib/services/processor-service.js#L42-L70), [tests/lib/linter/linter.js:2500-2545](tests/lib/linter/linter.js#L2500-L2545)

```mermaid
sequenceDiagram
    participant L as Linter
    participant PS as ProcessorService
    participant P as Processor
    L->>PS: preprocessSync(file, config)
    PS->>P: preprocess(text, path)
    P-->>PS: Array of Blocks [text, filename]
    PS-->>L: { ok: true, files: VFile[] }
    Note over L: Lint individual blocks
    L->>PS: postprocessSync(file, messageLists, config)
    PS->>P: postprocess(messageLists, path)
    P-->>PS: Flat Message List
    PS-->>L: Final Messages
```

This sequence diagram shows the data flow between the Linter and the ProcessorService during a linting session.
Sources: [lib/services/processor-service.js:1-120](lib/services/processor-service.js#L1-L120), [tests/lib/linter/linter.js:2580-2610](tests/lib/linter/linter.js#L2580-L2610)

## Error Handling and Validation

The system enforces strict validation on processor outputs and metadata to prevent runtime failures.

- **Preprocessing Errors**: If a preprocessor throws an error, the service catches it and returns a fatal linting message with severity 2. It strips common prefixes like "line N:" from error messages for cleaner reporting.
- **Async Constraints**: ESLint's current processor service implementation is synchronous. It throws an error if a preprocessor returns a `Promise`.
- **Autofix Support**: Processors must explicitly set `supportsAutofix: true` for ESLint to apply fixes to extracted blocks. The `postprocess` method is responsible for adjusting fix ranges to match the original source coordinates.

Sources: [lib/services/processor-service.js:68-80](lib/services/processor-service.js#L68-L80), [tests/lib/services/processor-service.js:88-104](tests/lib/services/processor-service.js#L88-L104), [tests/lib/linter/linter.js:2612-2650](tests/lib/linter/linter.js#L2612-L2650)

## Configuration Normalization

The `Config` class handles the integration of plugins and processors into the final linting configuration.

1. **Schema Validation**: The `Config` constructor validates the entire configuration object against a predefined schema.
2. **Severity Normalization**: Rule severities are converted from strings (e.g., "error", "warn") to numeric values (2, 1, 0).
3. **Default Options**: The service merges `meta.defaultOptions` from the rule definition with any user-provided options in the configuration file.

Sources: [lib/config/config.js:520-560](lib/config/config.js#L520-L560), [lib/config/config.js:630-660](lib/config/config.js#L630-L660)

Processors and plugins form the backbone of ESLint's extensibility. By abstracting file transformation into a dedicated service, ESLint maintains a consistent linting interface regardless of the underlying file format or language complexity.

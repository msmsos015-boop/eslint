---
title: "Flat Configuration Architecture"
wiki_page_id: "flat-config"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [lib/config/flat-config-array.js](lib/config/flat-config-array.js)
- [lib/config/flat-config-schema.js](lib/config/flat-config-schema.js)
- [lib/config/config.js](lib/config/config.js)
- [lib/linter/linter.js](lib/linter/linter.js)
- [tests/lib/config/flat-config-array.js](tests/lib/config/flat-config-array.js)
- [AGENTS.md](AGENTS.md)
</details>

# Flat Configuration Architecture

The Flat Configuration Architecture is the modern configuration system for ESLint. It replaces the legacy `.eslintrc` system with a more predictable, array-based model where configurations are evaluated based on their order in the array. This system treats the configuration file as the "root," eliminating complex recursive directory searches and providing a clear merge logic for rules, language options, and plugins.

This architecture centralizes logic in `lib/config/`, utilizing specialized classes to normalize, validate, and merge configuration objects. It enforces a strict schema and provides detailed error reporting to help you identify configuration issues during the normalization process.

Sources: [AGENTS.md:65-70](AGENTS.md#L65-L70), [lib/config/flat-config-array.js:14-18](lib/config/flat-config-array.js#L14-L18)

## Core Components

The Flat Configuration system consists of several primary components that work together to transform raw configuration objects into a finalized state used by the Linter.

### FlatConfigArray
The `FlatConfigArray` class extends `@eslint/config-array` to manage an ordered list of configuration objects. It handles the initial aggregation of base configurations, user-defined configs, and CLI overrides.

```mermaid
flowchart TD
    Base[Base Config] --> FCA[FlatConfigArray]
    User[User Config] --> FCA
    CLI[CLI Config] --> FCA
    FCA --> Norm[Normalization]
    Norm --> Final[Finalization]
    Final --> ConfigObj[Final Config Object]
```

The diagram shows how various configuration sources flow into the `FlatConfigArray` before being normalized and finalized.

Sources: [lib/config/flat-config-array.js:82-113](lib/config/flat-config-array.js#L82-L113), [tests/lib/config/flat-config-array.js:255-265](tests/lib/config/flat-config-array.js#L255-L265)

### Configuration Normalization and Validation
Normalization ensures all configuration objects follow the `flatConfigSchema`. If a configuration contains keys from the legacy system (like `env`, `extends`, or `parserOptions` at the top level), the system throws a descriptive `TypeError` indicating the specific index and location of the error.

| Legacy Key | Flat Config Equivalent |
| :--- | :--- |
| `env` | `languageOptions.globals` |
| `parser` | `languageOptions.parser` |
| `parserOptions` | `languageOptions.parserOptions` |
| `globals` | `languageOptions.globals` |
| `ignorePatterns` | `ignores` |

Sources: [lib/config/flat-config-array.js:37-65](lib/config/flat-config-array.js#L37-L65), [messages/eslintrc-incompat.js:5-100](messages/eslintrc-incompat.js#L5-L100)

## Configuration Lifecycle

The lifecycle of a configuration object involves preprocessing, normalization, and finalization.

### Preprocessing
During preprocessing, the system evaluates global ignore patterns. If `shouldIgnore` is false, it strips `ignores` fields from configuration objects that do not contain other functional keys.

Sources: [lib/config/flat-config-array.js:154-177](lib/config/flat-config-array.js#L154-L177)

### Finalization
The `finalizeConfig` method converts a raw, merged configuration object into a `Config` instance. This step replaces plugin string references with actual plugin objects and validates rule options against their respective schemas.

```mermaid
sequenceDiagram
    participant FCA as FlatConfigArray
    participant C as Config
    participant P as Plugins
    FCA->>FCA: Merge Config Objects
    FCA->>C: new Config(mergedObject)
    activate C
    C->>P: Resolve Plugin References
    C->>C: Validate Rule Schemas
    deactivate C
    FCA-->>FCA: Return Finalized Config
```

The sequence diagram illustrates the transition from a merged configuration object to a finalized `Config` instance.

Sources: [lib/config/flat-config-array.js:186-188](lib/config/flat-config-array.js#L186-L188), [lib/config/config.js](lib/config/config.js)

## Configuration Structure

A flat configuration object is structured into specific top-level namespaces to prevent key collisions and clarify intent.

### Language Options
The `languageOptions` object centralizes how JavaScript (or other languages) should be parsed and evaluated.

*  **ecmaVersion**: Specifies the version of ECMAScript syntax to support.
*  **sourceType**: Defines the mode (e.g., `"module"`, `"commonjs"`, or `"script"`).
*  **parser**: An object containing `parse()` or `parseForESLint()` methods.
*  **globals**: An object mapping variable names to their access level (`"readonly"`, `"writable"`, or `"off"`).

Sources: [lib/config/flat-config-schema.js](lib/config/flat-config-schema.js), [tests/lib/config/flat-config-array.js:680-750](tests/lib/config/flat-config-array.js#L680-L750)

### Plugins and Rules
Plugins are defined as objects in the `plugins` namespace. Unlike the legacy system, plugins must be imported/required and passed directly as objects. Rules are then referenced using the plugin name as a prefix (e.g., `pluginName/ruleName`).

| Field | Type | Description |
| :--- | :--- | :--- |
| `plugins` | Object | Map of namespace names to plugin objects. |
| `rules` | Object | Map of rule IDs to their severity and options. |
| `processor` | String/Object | Defines a processor to extract code from files. |

Sources: [tests/lib/config/flat-config-array.js:495-510](tests/lib/config/flat-config-array.js#L495-L510), [lib/config/flat-config-array.js:186-188](lib/config/flat-config-array.js#L186-L188)

## Error Handling and Debugging

The architecture includes a detailed error wrapping mechanism. When a `ConfigError` occurs during normalization, the system identifies if the error originated in:
1.  **Base**: The internal default ESLint configuration.
2.  **Original**: The initial configurations passed to the constructor.
3.  **User-defined**: The configurations loaded from the user's `eslint.config.js`.

Sources: [lib/config/flat-config-array.js:37-65](lib/config/flat-config-array.js#L37-L65)

## Conclusion

The Flat Configuration Architecture provides a robust and transparent way to manage ESLint settings. By moving away from recursive file-system lookups and adopting a unified array-based merge strategy, it simplifies the configuration lifecycle for both users and plugin developers. The strict separation of concerns into namespaces like `languageOptions` and `linterOptions` ensures that configurations remain scalable and maintainable.

Sources: [AGENTS.md:65-70](AGENTS.md#L65-L70), [README.md:120-135](README.md#L120-L135)

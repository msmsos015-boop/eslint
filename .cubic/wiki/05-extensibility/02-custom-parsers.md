---
title: "Custom Parsers & Languages Support"
wiki_page_id: "custom-parsers"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [lib/services/parser-service.js](lib/services/parser-service.js)
- [tests/lib/services/parser-service.js](tests/lib/services/parser-service.js)
- [lib/languages/js/validate-language-options.js](lib/languages/js/validate-language-options.js)
- [tests/lib/linter/linter.js](tests/lib/linter/linter.js)
- [tests/lib/languages/js/source-code/source-code.js](tests/lib/languages/js/source-code/source-code.js)
- [AGENTS.md](AGENTS.md)
- [tools/check-rule-examples.js](tools/check-rule-examples.js)
</details>

# Custom Parsers & Languages Support

ESLint provides a pluggable architecture to support multiple programming languages and custom syntax through specialized parsers. The system abstracts language-specific logic into language plugins, allowing the core linter to remain language-agnostic while processing various file types like TypeScript, JSON, or JSX.

Sources: [AGENTS.md:65-68](AGENTS.md#L65-L68), [README.md:16-18](README.md#L16-L18)

## Parser Service Architecture

The `ParserService` manages the transformation of raw file content into a structured `SourceCode` object. It executes the parsing logic synchronously and handles potential errors during the translation from text to an Abstract Syntax Tree (AST).

### Execution Flow

The `ParserService.parseSync()` method coordinates the parsing process by interacting with the configured language object.

1.  **Call Parser**: The service invokes the `parse()` method on the provided language implementation.
2.  **Verify Result**: If the parser returns a promise, the service throws an error because it only supports synchronous parsing.
3.  **Handle Success**: If parsing succeeds, the service calls `language.createSourceCode()` to wrap the AST and text into a usable object.
4.  **Handle Failure**: If parsing fails, the service formats the errors and prefixes them with "Parsing error: ".

Sources: [lib/services/parser-service.js:1-50](lib/services/parser-service.js#L1-L50), [tests/lib/services/parser-service.js:25-104](tests/lib/services/parser-service.js#L25-L104)

```mermaid
flowchart TD
    A[File Input] --> B[ParserService.parseSync]
    B --> C{Language.parse}
    C -- Success --> D[Language.createSourceCode]
    C -- Failure --> E[Format & Return Errors]
    D --> F[SourceCode Object]
    E --> G[Fatal Lint Message]
```

The diagram above shows the synchronous data flow within the Parser Service from raw input to the final SourceCode representation.

## Language Options Validation

ESLint enforces strict validation for language-related configurations to ensure parsers receive expected data types and values.

### Validated Configuration Keys

| Key | Description | Valid Values |
| :--- | :--- | :--- |
| `ecmaVersion` | Specifies the version of ECMAScript syntax. | Number (e.g., 2022) or "latest". |
| `sourceType` | Defines how the parser should treat the code. | "script", "module", or "commonjs". |
| `globals` | Defines global variables available in the scope. | Object with values like "readonly" or "writable". |
| `parser` | The custom parser object. | Must contain `parse()` or `parseForESLint()`. |

Sources: [lib/languages/js/validate-language-options.js:45-145](lib/languages/js/validate-language-options.js#L45-L145), [tools/check-rule-examples.js:50-80](tools/check-rule-examples.js#L50-L80)

### Parser Object Requirements
A custom parser must be an object. It must implement either a `parse()` function for basic AST generation or a `parseForESLint()` function for advanced integration. Advanced parsers can return additional data structures like `scopeManager` or `visitorKeys`.

Sources: [lib/languages/js/validate-language-options.js:105-115](lib/languages/js/validate-language-options.js#L105-L115), [tests/lib/linter/linter.js:345-365](tests/lib/linter/linter.js#L345-L365)

## Custom Parser Advanced Features

Advanced parsers provide more than just an AST to the linter. They can control how ESLint traverses nodes and manages variable scopes.

### Advanced Return Properties

*  **ast**: The root node of the parsed Abstract Syntax Tree.
*  **services**: An object containing additional APIs that rules can consume.
*  **scopeManager**: A custom object to handle complex scoping rules (e.g., for TypeScript or flow).
*  **visitorKeys**: An object defining custom keys for node traversal, enabling the linter to visit nodes unknown to standard JavaScript.

Sources: [tests/lib/linter/linter.js:345-420](tests/lib/linter/linter.js#L345-L420), [tests/lib/languages/js/source-code/source-code.js:60-70](tests/lib/languages/js/source-code/source-code.js#L60-L70)

```mermaid
classDiagram
    class ParserResult {
        +Object ast
        +Object services
        +ScopeManager scopeManager
        +Object visitorKeys
    }
    class SourceCode {
        +String text
        +Object ast
        +Object visitorKeys
        +ScopeManager scopeManager
        +getScope(node)
    }
    ParserResult --> SourceCode : Initialized from
```

The diagram illustrates the relationship between the data returned by an advanced parser and the internal SourceCode object used by ESLint rules.

## Error Handling in Parsers

When a parser encounters invalid syntax, the `ParserService` converts these failures into fatal lint messages. These messages include specific line and column information to help developers locate the issue.

*  **Fatal Flag**: All parsing errors are marked as `fatal: true`.
*  **Severity**: Parsing errors always have a severity of `2` (error).
*  **Rule ID**: The `ruleId` for parsing errors is always `null`.

Sources: [tests/lib/services/parser-service.js:80-100](tests/lib/services/parser-service.js#L80-L100), [tests/lib/linter/linter.js:2050-2065](tests/lib/linter/linter.js#L2050-L2065)

## Custom Language Support Example: JSON

ESLint can lint non-JavaScript languages like JSON by using a language plugin. In this case, the `language` configuration property points to a specialized implementation (e.g., `json/json`) that provides its own parser and AST structure.

Sources: [tests/lib/linter/linter.js:2100-2120](tests/lib/linter/linter.js#L2100-L2120)

### Multi-Language Integration Flow
1.  Assign the custom language to the `language` property in the config.
2.  The linter uses `ParserService` to invoke that specific language's parser.
3.  Rules registered for that language inspect the resulting AST nodes.

Sources: [tests/lib/linter/linter.js:2125-2150](tests/lib/linter/linter.js#L2125-L2150), [AGENTS.md:70-73](AGENTS.md#L70-L73)

## Summary

Custom Parsers and Languages Support allows ESLint to extend its reach beyond standard JavaScript. The `ParserService` acts as a bridge, ensuring that various parsers produce a standardized `SourceCode` object. Through validation of `languageOptions` and support for advanced features like `visitorKeys` and `scopeManager`, ESLint provides a robust framework for linting virtually any text-based language that can be represented as an AST.

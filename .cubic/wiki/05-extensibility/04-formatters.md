---
title: "Output Formatters"
wiki_page_id: "formatters"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [lib/cli-engine/formatters/stylish.js](lib/cli-engine/formatters/stylish.js)
- [lib/cli-engine/formatters/html.js](lib/cli-engine/formatters/html.js)
- [lib/cli-engine/formatters/formatters-meta.json](lib/cli-engine/formatters/formatters-meta.json)
- [tools/generate-formatter-examples.js](tools/generate-formatter-examples.js)
- [tests/lib/cli-engine/formatters/stylish.js](tests/lib/cli-engine/formatters/stylish.js)
- [tests/lib/cli-engine/formatters/html.js](tests/lib/cli-engine/formatters/html.js)
</details>

# Output Formatters

Output Formatters transform linting results into specific visual or data formats for user consumption or programmatic processing. They receive an array of results from the ESLint engine and return a string representation of those results. Formatters support various output styles, including terminal-optimized text, browser-viewable HTML, and machine-readable JSON.

Sources: [lib/cli-engine/formatters/formatters-meta.json](lib/cli-engine/formatters/formatters-meta.json), [tools/generate-formatter-examples.js:63-95](tools/generate-formatter-examples.js#L63-L95)

## Formatter Architecture

Formatters function as pure functions or modules that accept two primary arguments: `results` and `data`. The `results` argument contains an array of objects representing the linting outcome for each file. The `data` argument provides additional context, such as rule metadata or color configuration.

```mermaid
flowchart TD
    A[ESLint Engine] -->|Lint Results| B{Formatter Selector}
    B --> C[Stylish Formatter]
    B --> D[HTML Formatter]
    B --> E[JSON Formatter]
    C --> F[Terminal Output]
    D --> G[HTML Document]
    E --> H[JSON String]
```

The diagram shows the data flow from the ESLint engine through a specific formatter to the final output medium.
Sources: [lib/cli-engine/formatters/stylish.js:77](lib/cli-engine/formatters/stylish.js#L77), [lib/cli-engine/formatters/html.js:231](lib/cli-engine/formatters/html.js#L231)

### Input Data Structures

The `results` array passed to formatters contains detailed information about each file's status. Each result object includes the file path, error/warning counts, and an array of individual linting messages.

| Field | Type | Description |
| :--- | :--- | :--- |
| `filePath` | String | The absolute path to the linted file. |
| `messages` | Array | Objects containing line, column, severity, and rule IDs. |
| `errorCount` | Number | Total number of errors (severity 2). |
| `warningCount` | Number | Total number of warnings (severity 1). |
| `fixableErrorCount`| Number | Errors that the `--fix` option can resolve. |
| `fixableWarningCount`| Number | Warnings that the `--fix` option can resolve. |

Sources: [lib/cli-engine/formatters/stylish.js:89-94](lib/cli-engine/formatters/stylish.js#L89-L94), [tests/lib/cli-engine/formatters/html.js:106-118](tests/lib/cli-engine/formatters/html.js#L106-L118)

## Built-in Formatter Types

ESLint provides several default formatters maintained in the core repository.

### Stylish Formatter
The `stylish` formatter is the default human-readable format. It uses terminal colors and tables to align problem locations, severities, and rule identifiers. It strips trailing periods from error messages to maintain a consistent visual style.

*  **Coloring**: Uses `util.styleText` for ANSI colors.
*  **Summary**: Appends a final summary showing total problems and potential fixes.

Sources: [lib/cli-engine/formatters/stylish.js:77-160](lib/cli-engine/formatters/stylish.js#L77-L160), [lib/cli-engine/formatters/formatters-meta.json](lib/cli-engine/formatters/formatters-meta.json)

### HTML Formatter
The `html` formatter generates a standalone HTML document. It provides a visual overview with color-coded severity levels (Green for 0 issues, Yellow for warnings, Red for errors).

*  **Interactive**: Includes a script to toggle the visibility of specific file results.
*  **Metadata**: Links rule identifiers to their documentation URLs if provided in `rulesMeta`.

Sources: [lib/cli-engine/formatters/html.js:25-132](lib/cli-engine/formatters/html.js#L25-L132), [lib/cli-engine/formatters/html.js:231-253](lib/cli-engine/formatters/html.js#L231-L253)

### JSON Formatters
Formatters like `json` and `json-with-metadata` provide machine-readable output. These are intended for integration with CI/CD pipelines or IDE extensions. `json-with-metadata` includes the core results inside a `results` property and adds a `metadata` property for rule details.

Sources: [lib/cli-engine/formatters/formatters-meta.json](lib/cli-engine/formatters/formatters-meta.json)

## Implementation Logic

Formatters process the results array iteratively to build a final string.

### Summary and Severity Calculation
Formatters calculate global totals by iterating through the `results` array. Severity is typically mapped to numeric codes: 0 for success, 1 for warning, and 2 for error.

```mermaid
sequenceDiagram
    participant E as ESLint Engine
    participant F as Formatter
    E->>F: format(results, data)
    activate F
    F->>F: Initialize totals (errors=0, warnings=0)
    loop For each result in results
        F->>F: Accumulate errorCount and warningCount
        F->>F: Process result.messages
    end
    F->>F: Render Summary (pluralize words)
    F-->>E: Return Output String
    deactivate F
```

The sequence shows how formatters aggregate data before rendering the final string.
Sources: [lib/cli-engine/formatters/stylish.js:87-101](lib/cli-engine/formatters/stylish.js#L87-L101), [lib/cli-engine/formatters/html.js:231-253](lib/cli-engine/formatters/html.js#L231-L253)

### Handling ANSI and Colors
The `stylish` formatter uses an internal helper `getStyleText` to determine if colors should be applied. It respects the `color` property in the data argument or terminal stream validation.

```javascript
function getStyleText(color) {
    if (typeof color === "undefined") {
        return (format, text) =>
            util.styleText(format, text, { validateStream: true });
    }
    if (color) {
        return (format, text) =>
            util.styleText(format, text, { validateStream: false });
    }
    return (_, text) => text;
}
```

Sources: [lib/cli-engine/formatters/stylish.js:20-33](lib/cli-engine/formatters/stylish.js#L20-L33)

## Utility Functions

Formatters share common logical patterns for string manipulation.

*  **Pluralization**: Appends "s" to words like "problem", "error", or "warning" when counts are not equal to one.
*  **HTML Encoding**: The HTML formatter encodes special characters (`&`, `<`, `>`, `"`, `'`) to prevent XSS and ensure valid document structure.
*  **Visible Width Calculation**: The stylish formatter calculates string length by stripping VT control characters (ANSI codes) to ensure table columns align correctly.

Sources: [lib/cli-engine/formatters/stylish.js:69-72](lib/cli-engine/formatters/stylish.js#L69-L72), [lib/cli-engine/formatters/html.js:14-23](lib/cli-engine/formatters/html.js#L14-L23), [lib/cli-engine/formatters/stylish.js:49-55](lib/cli-engine/formatters/stylish.js#L49-L55)

## Summary

Output formatters are modular components that translate internal linting data into user-facing reports. By separating the linting engine from the presentation layer, the system supports diverse output requirements ranging from terminal diagnostics to rich browser reports and automated tool integrations. Key implementations like `stylish` and `html` prioritize human readability, while `json` variants enable programmatic interoperability.

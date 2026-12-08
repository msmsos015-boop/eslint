---
title: "Messages and Error Reporting"
wiki_page_id: "messaging-system"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [lib/shared/message-counts.js](lib/shared/message-counts.js)
- [lib/cli-engine/formatters/html.js](lib/cli-engine/formatters/html.js)
- [lib/linter/linter.js](lib/linter/linter.js)
- [lib/linter/file-report.js](lib/linter/file-report.js)
- [tests/lib/cli-engine/formatters/stylish.js](tests/lib/cli-engine/formatters/stylish.js)
- [AGENTS.md](AGENTS.md)
</details>

# Messages and Error Reporting

Messages and Error Reporting is the system that identifies, aggregates, and presents linting results to users. The system categorizes problems by severity, tracks fixable issues, and generates human-readable reports through various formatters.

This system spans multiple layers: rules report problems to the `Linter`, which uses `FileReport` to aggregate messages, and finally, CLI formatters transform these data structures into visual output. Sources: [AGENTS.md:68-80](AGENTS.md#L68-L80), [lib/linter/linter.js](lib/linter/linter.js)

## Problem Identification and Severity

The `Linter` processes code and allows rules to report violations using the `context.report()` API. Each reported problem is assigned a severity level that determines how the application handles the result.

### Severity Levels

ESLint uses numeric codes and string labels to define the impact of a reported message.

| Level | Value | Description |
| :--- | :--- | :--- |
| `off` | 0 | The rule is disabled and reports nothing. |
| `warn` | 1 | The rule reports a warning that does not affect the exit code. |
| `error` | 2 | The rule reports an error that causes a non-zero exit code. |

Sources: [README.md:82-88](README.md#L82-L88), [lib/cli-engine/formatters/html.js:146-155](lib/cli-engine/formatters/html.js#L146-L155)

### Fatal Errors

Fatal errors represent parsing failures or internal system crashes. The system treats fatal errors as high-priority problems, typically forcing a severity of 2 regardless of rule configuration. Sources: [lib/shared/message-counts.js:33-35](lib/shared/message-counts.js#L33-L35), [tests/lib/linter/linter.js:2010-2025](tests/lib/linter/linter.js#L2010-L2025)

## Result Aggregation

The system calculates statistics for each file to summarize the impact of linting. The `calculateStatsPerFile` function iterates through messages to generate counts for different categories.

```mermaid
flowchart TD
    A[Message Array] --> B{Is Fatal?}
    B -- Yes --> C[Increment errorCount & fatalErrorCount]
    B -- No --> D{Severity?}
    D -- 2 --> E[Increment errorCount]
    D -- 1 --> F[Increment warningCount]
    E --> G{Has Fix?}
    F --> G
    G -- Yes --> H[Increment fixable Count]
    H --> I[Return Stats Object]
```

The diagram shows the logic used to count errors and warnings within a single file. Sources: [lib/shared/message-counts.js:13-50](lib/shared/message-counts.js#L13-L50)

### File Statistics Schema

The aggregation process produces an object with the following fields:

- `errorCount`: Total number of errors (severity 2) and fatal errors.
- `fatalErrorCount`: Total number of fatal parsing errors.
- `warningCount`: Total number of warnings (severity 1).
- `fixableErrorCount`: Errors that can be resolved automatically with the `--fix` flag.
- `fixableWarningCount`: Warnings that can be resolved automatically.

Sources: [lib/shared/message-counts.js:13-26](lib/shared/message-counts.js#L13-L26)

## Formatting and Presentation

Formatters convert raw message data into structured output for the user. The project supports multiple formats, including Stylish (terminal output) and HTML.

### HTML Reporting Structure

The HTML reporter generates a visual dashboard of the linting session. It uses a color-coded summary and expandable sections for each file.

| Feature | Description |
| :--- | :--- |
| Overview | A summary bar showing total problems, errors, and warnings. |
| Color Coding | Green (0 errors), Yellow (warnings only), Red (errors present). |
| File Groups | Expandable table rows containing specific rule violations. |
| Rule Links | Direct links to documentation for each reported rule ID. |

Sources: [lib/cli-engine/formatters/html.js:46-136](lib/cli-engine/formatters/html.js#L46-L136)

### Message Data Flow

The following sequence illustrates how a message moves from a rule to a formatted report.

```mermaid
sequenceDiagram
    participant R as Rule
    participant L as Linter
    participant FR as FileReport
    participant F as Formatter
    R->>L: context.report(descriptor)
    L->>FR: addRuleMessage(ruleId, severity, ...)
    FR->>FR: Interpolate message data
    FR-->>L: Message Object
    L->>F: format(results)
    F-->>User: Visual Output
```

The diagram depicts the synchronous flow of message data from detection to display. Sources: [lib/linter/linter.js:800-850](lib/linter/linter.js#L800-L850), [lib/linter/file-report.js:55-100](lib/linter/file-report.js#L55-L100), [AGENTS.md:73-75](AGENTS.md#L73-L75)

## Inline Configuration Directives

Users can control error reporting directly within source code using comments. These directives allow for fine-grained suppression of specific messages.

- `/* eslint-disable */`: Suppresses all reporting from this point forward.
- `/* eslint-enable */`: Re-enables reporting previously disabled.
- `// eslint-disable-line`: Suppresses reports on the current line only.
- `// eslint-disable-next-line`: Suppresses reports on the following line.

Sources: [tests/lib/linter/linter.js:2500-2650](tests/lib/linter/linter.js#L2500-L2650)

The `Linter` tracks "unused disable directives." If a suppression comment exists but no rule violation occurs at that location, the system can report the directive itself as an unnecessary configuration problem. Sources: [lib/linter/linter.js:3300-3350](lib/linter/linter.js#L3300-L3350)

## Conclusion

Messages and Error Reporting ensures that code quality issues are not only detected but also communicated effectively. By aggregating results into `FileReport` objects and using modular formatters, the system provides both raw data for tools and formatted reports for developers. Sources: [AGENTS.md:72-80](AGENTS.md#L72-L80), [lib/shared/message-counts.js](lib/shared/message-counts.js)

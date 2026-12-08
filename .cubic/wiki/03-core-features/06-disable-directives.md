---
title: "Directives & Suppressions Service"
wiki_page_id: "disable-directives"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [lib/linter/apply-disable-directives.js](lib/linter/apply-disable-directives.js)
- [lib/services/suppressions-service.js](lib/services/suppressions-service.js)
- [lib/shared/directives.js](lib/shared/directives.js)
- [tests/lib/services/suppressions-service.js](tests/lib/services/suppressions-service.js)
- [tests/lib/linter/apply-disable-directives.js](tests/lib/linter/apply-disable-directives.js)
</details>

# Directives & Suppressions Service

The Directives & Suppressions Service manages the exclusion of linting violations through source code comments and external metadata files. It filters reported problems by matching them against `eslint-disable` and `eslint-enable` comments or persistent suppression records stored in JSON format.

Sources: [lib/linter/apply-disable-directives.js:1-10](lib/linter/apply-disable-directives.js#L1-L10), [lib/services/suppressions-service.js:1-15](lib/services/suppressions-service.js#L1-L15)

## Directive Processing Logic

Directives are metadata parsed from comments that instruct the linter to ignore specific rules for defined ranges of code. The system classifies these into block-level directives and line-level directives.

### Directive Types
The service recognizes several directive formats defined by specific regular expression patterns.

| Directive Type | Description |
| :--- | :--- |
| `disable` | Suppresses violations from the comment location until the end of the file or an `enable` directive. |
| `enable` | Resumes reporting for previously disabled rules. |
| `disable-line` | Suppresses violations only on the current line. |
| `disable-next-line` | Suppresses violations only on the line immediately following the comment. |

Sources: [lib/shared/directives.js:13-17](lib/shared/directives.js#L13-L17), [lib/linter/apply-disable-directives.js:314-350](lib/linter/apply-disable-directives.js#L314-L350)

### Filtering Mechanism
The `applyDirectives` function iterates through reported problems and checks if a valid suppression exists for each problem's location and `ruleId`.

```mermaid
flowchart TD
    Start[Reported Problems] --> Loop{For each problem}
    Loop --> Match{Matching directive?}
    Match -- Yes --> Disable[Add suppression info]
    Match -- No --> Keep[Keep problem active]
    Disable --> Next[Move to next problem]
    Keep --> Next
    Next --> Loop
    Loop -- Done --> Report[Report active problems]
```

Sources: [lib/linter/apply-disable-directives.js:219-270](lib/linter/apply-disable-directives.js#L219-L270)

## External Suppressions Service

The `SuppressionsService` manages violations that are suppressed via an external JSON file rather than inline comments. This allows for bulk suppression of legacy errors without modifying source files.

### Key Methods

| Method | Action |
| :--- | :--- |
| `load()` | Reads the suppressions file from disk and parses it into a JSON object. |
| `save(suppressions)` | Writes current suppression data to the specified path in a deterministic, sorted order. |
| `suppress(results, rules)` | Records new violations into the suppression file based on a provided list of rules. |
| `prune(results)` | Removes stale suppressions for violations that no longer occur or files that no longer exist. |
| `applySuppressions(results)` | Matches active violations against the loaded suppression file and filters them out. |

Sources: [tests/lib/services/suppressions-service.js:46-435](tests/lib/services/suppressions-service.js#L46-L435)

### Data Flow for External Suppressions

The service computes relative file paths using the Current Working Directory (`cwd`) to ensure the suppression file remains portable across different environments.

```mermaid
sequenceDiagram
    participant Linter
    participant SS as SuppressionsService
    participant FileSystem
    Linter->>SS: applySuppressions(lintResults)
    SS->>FileSystem: readFile(filePath)
    FileSystem-->>SS: JSON Data
    SS->>SS: Compare violation counts
    SS-->>Linter: { filteredResults, unusedSuppressions }
```

Sources: [tests/lib/services/suppressions-service.js:347-380](tests/lib/services/suppressions-service.js#L347-L380), [lib/services/suppressions-service.js](lib/services/suppressions-service.js)

## Unused Directive Reporting

The system tracks which directives were actually used to suppress a problem. If a directive exists but no violation was reported for it, the service generates a new linting problem to alert the developer that the comment is unnecessary.

### Processing Unused Directives
1.  **Group**: Unused directives are grouped by their parent comment.
2.  **Verify**: If a comment disables multiple rules, only the specific unused `ruleId` is marked for removal.
3.  **Report**: A new message is generated with a `fix` object to automatically remove the unused text.

Sources: [lib/linter/apply-disable-directives.js:145-177](lib/linter/apply-disable-directives.js#L145-L177), [lib/linter/apply-disable-directives.js:272-300](lib/linter/apply-disable-directives.js#L272-L300)

### Removal Behavior
When an unused directive is identified for a multi-rule comment, the system creates a precise range removal.

```javascript
// Before fix
// eslint-disable-line rule-one, unused-rule, rule-three
// After fix
// eslint-disable-line rule-one, rule-three
```

Sources: [lib/linter/apply-disable-directives.js:69-130](lib/linter/apply-disable-directives.js#L69-L130)

## Summary

The Directives & Suppressions Service ensures that linting remains flexible by providing two layers of suppression: inline comments for localized overrides and external files for global legacy management. It maintains code health by proactively reporting unused disable comments, preventing stale configurations from accumulating in the codebase.

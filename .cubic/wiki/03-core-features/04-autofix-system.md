---
title: "Auto-Fixing System"
wiki_page_id: "autofix-system"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [lib/linter/source-code-fixer.js](lib/linter/source-code-fixer.js)
- [tests/lib/linter/source-code-fixer.js](tests/lib/linter/source-code-fixer.js)
- [tests/lib/linter/linter.js](tests/lib/linter/linter.js)
- [tests/lib/linter/file-report.js](tests/lib/linter/file-report.js)
- [AGENTS.md](AGENTS.md)
</details>

# Auto-Fixing System

The Auto-Fixing System provides a mechanism to automatically correct linting violations by modifying the source code. It coordinates between individual lint rules that suggest changes and a central application logic that applies these changes safely.

This system ensures code integrity by resolving overlaps between suggested fixes and enforcing limits on recursive modifications. It consists of the orchestrating `Linter` class and the specialized `SourceCodeFixer` utility.

## System Architecture

The auto-fixing process follows a multi-pass execution loop. The `Linter` class manages this loop, while `SourceCodeFixer` performs the actual string manipulation.

```mermaid
flowchart TD
    Start[Start verifyAndFix] --> Verify[Linter.verify]
    Verify --> Collect[Collect Fixes from Rules]
    Collect --> Apply[SourceCodeFixer.applyFixes]
    Apply --> CheckFixed{Were fixes applied?}
    CheckFixed -- Yes --> PassLimit{Under 10 passes?}
    PassLimit -- Yes --> Verify
    PassLimit -- No --> End[Return Results]
    CheckFixed -- No --> End
    Apply -.-> Circular[Circular Fix Detection]
    Circular --> Stop[Stop and Warn]
```

The system uses a loop because applying one fix might reveal new violations or allow other rules to fire.
Sources: [tests/lib/linter/linter.js:2000-2030](tests/lib/linter/linter.js#L2000-L2030), [AGENTS.md:75-80](AGENTS.md#L75-L80)

## Core Components

### Linter (verifyAndFix)
The `Linter` provides the `verifyAndFix` method as the primary entry point for the auto-fixing system. It executes the following logic:
1.  It runs the standard verification process to gather all rule violations.
2.  It extracts `fix` objects from the reported messages.
3.  It invokes `SourceCodeFixer` to generate the new source text.
4.  It repeats this process up to 10 times if fixes continue to be applied.
Sources: [tests/lib/linter/linter.js:1970-1990](tests/lib/linter/linter.js#L1970-L1990), [tests/lib/linter/linter.js:2000-2015](tests/lib/linter/linter.js#L2000-L2015)

### SourceCodeFixer
The `SourceCodeFixer` is a utility that applies a set of fix objects to a source string. It sorts fixes by their range to process them in order and detects overlapping ranges to prevent conflicting modifications.

| Feature | Description |
| :--- | :--- |
| **Range Sorting** | Sorts fixes by their start index to ensure sequential application. |
| **BOM Support** | Detects and preserves or removes Byte Order Marks (BOM) during fixing. |
| **Overlap Detection** | Skips a fix if its range overlaps with a previously applied fix. |
| **Fix Filtering** | Supports an optional `shouldFix` predicate to granularly control applied fixes. |
Sources: [lib/linter/source-code-fixer.js:42-120](lib/linter/source-code-fixer.js#L42-L120)

## Fix Objects and Rules

For a rule to participate in the auto-fixing system, it must fulfill specific requirements:
1.  **Metadata Requirement**: The rule must set `meta.fixable` to either `"code"` or `"whitespace"`.
2.  **Report Descriptor**: The rule's `context.report()` call must include a `fix` function.
3.  **Fix Function**: This function receives a `fixer` object and returns one or more fix operations.

### Fix Data Model
A fix is represented as an object with two primary fields:
- `range`: An array of two integers representing the `[start, end]` character indices in the source text.
- `text`: The string to insert or replace the identified range with.
Sources: [lib/linter/source-code-fixer.js:68-70](lib/linter/source-code-fixer.js#L68-L70), [tests/lib/linter/linter.js:2040-2055](tests/lib/linter/linter.js#L2040-L2055)

```mermaid
sequenceDiagram
    participant Rule
    participant FileReport
    participant Linter
    participant SCF as SourceCodeFixer

    Rule->>FileReport: report({ fix(fixer) { ... } })
    FileReport->>FileReport: Execute fix() function
    FileReport->>Linter: Return message with fix object
    Linter->>SCF: applyFixes(text, messages)
    SCF-->>Linter: Result (output, fixed flag)
```

Sources: [tests/lib/linter/file-report.js:100-120](tests/lib/linter/file-report.js#L100-L120), [lib/linter/source-code-fixer.js:42-50](lib/linter/source-code-fixer.js#L42-L50)

## Implementation Details

### Overlap and Conflict Resolution
`SourceCodeFixer` prevents text corruption by tracking the `lastPos` (the end index of the last applied fix). If a subsequent fix starts before `lastPos`, it is considered an overlap and is skipped.

```javascript
function attemptFix(problem) {
    const fix = problem.fix;
    const start = fix.range[0];
    const end = fix.range[1];

    // Remain it as a problem if it's overlapped or it's a negative range
    if (lastPos >= start || start > end) {
        remainingMessages.push(problem);
        return false;
    }
    // ... apply fix ...
}
```

Sources: [lib/linter/source-code-fixer.js:68-80](lib/linter/source-code-fixer.js#L68-L80)

### Multi-Fix Reports
Rules can report multiple fixes in a single message. The system merges these into a single "master" fix range for that specific report before passing them to the global application logic.
Sources: [tests/lib/linter/file-report.js:420-450](tests/lib/linter/file-report.js#L420-L450)

### Constraints and Limits
- **Pass Limit**: The system stops after 10 iterations to prevent infinite loops from conflicting rules.
- **Circular Fixes**: If the system detects that the source code has returned to a previously seen state within the same multi-pass session, it terminates and emits a circular fixes warning.
- **BOM Manipulation**: Fixes can target index `-1` to remove a BOM or index `0` to insert one.
Sources: [tests/lib/linter/linter.js:2000-2015](tests/lib/linter/linter.js#L2000-L2015), [tests/lib/linter/linter.js:2130-2150](tests/lib/linter/linter.js#L2130-L2150), [lib/linter/source-code-fixer.js:16-18](lib/linter/source-code-fixer.js#L16-L18)

## Conclusion
The Auto-Fixing System enables safe, automated code refactoring. By isolating string manipulation in `SourceCodeFixer` and managing the execution lifecycle in the `Linter`, the project maintains a robust environment where rules can suggest complex changes without risking source code corruption or infinite execution loops.

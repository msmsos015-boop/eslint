---
title: "Fuzzing and Ecosystem Tests"
wiki_page_id: "fuzzing"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [tools/eslint-fuzzer.js](tools/eslint-fuzzer.js)
- [tools/fuzzer-runner.js](tools/fuzzer-runner.js)
- [tools/test-ecosystem/build-failure-summary.js](tools/test-ecosystem/build-failure-summary.js)
- [Makefile.js](Makefile.js)
- [tests/tools/eslint-fuzzer.js](tests/tools/eslint-fuzzer.js)
</details>

# Fuzzing and Ecosystem Tests

Fuzzing and ecosystem tests ensure the stability and reliability of ESLint by subjecting the linter to random inputs and real-world package configurations. The fuzzing system identifies edge cases where rules might crash or produce invalid code during autofixing. Ecosystem tests evaluate the impact of changes on the broader plugin landscape.

These tools serve as a defense mechanism against regressions that standard unit tests might miss. The fuzzer specifically targets internal logic errors, while ecosystem summaries provide visibility into integration failures with third-party components.

Sources: [Makefile.js:633-634](Makefile.js#L633-L634), [tools/eslint-fuzzer.js:6-9](tools/eslint-fuzzer.js#L6-L9)

## ESLint Fuzzer Architecture

The fuzzer generates random JavaScript code samples and executes ESLint against them using various rule configurations. It detects two primary categories of failures: crashes and broken autofixes.

### Fuzzing Categories

| Problem Type | Description | Detection Method |
| :--- | :--- | :--- |
| **Crash** | A rule or core module throws an unhandled exception (e.g., `TypeError`). | Caught during `linter.verify()` or `linter.verifyAndFix()`. |
| **Autofix Bug** | An applied autofix transforms valid code into syntactically invalid code. | A fatal parsing error appears in the linting messages after a fix. |

Sources: [tools/eslint-fuzzer.js:46-56](tools/eslint-fuzzer.js#L46-L56), [tests/tools/eslint-fuzzer.js:80-120](tests/tools/eslint-fuzzer.js#L80-L120)

### Code Sample Lifecycle
The fuzzer follows a structured pipeline to identify and simplify bugs. When it detects a problem, it attempts to isolate the specific rule and the minimal code necessary to reproduce the failure.

```mermaid
flowchart TD
    A[Generate Random JS] --> B{Check Autofixes?}
    B -- Yes --> C[Run verifyAndFix]
    B -- No --> D[Run verify]
    C --> E{Crash or Syntax Error?}
    D --> F{Crash?}
    E -- Yes --> G[Isolate Bad Autofix Pass]
    F -- Yes --> H[Isolate Minimal Config]
    G --> H
    H --> I[Minimize Code Sample]
    I --> J[Report Problem]
```

The fuzzer uses `eslump` for random code generation and a `sampleMinimizer` to reduce complex triggering code into a readable reproduction case.

Sources: [tools/eslint-fuzzer.js:144-205](tools/eslint-fuzzer.js#L144-L205), [tools/fuzzer-runner.js:60-75](tools/fuzzer-runner.js#L60-L75)

## Fuzzer Runner and Execution

The `fuzzer-runner.js` acts as an opinionated wrapper that manages the execution flow and provides feedback through a progress bar. It balances crash-only tests and autofix tests based on a performance ratio, as autofix checking is approximately four times slower.

### Runner Logic
You execute the fuzzer via the build system or directly. The runner splits the requested `amount` of iterations into two distinct phases.

1.  **Crash Phase**: Runs `amount * 3` iterations focusing only on detecting rule crashes.
2.  **Autofix Phase**: Runs `amount` iterations (if enabled) to detect syntax-breaking fixes.

Sources: [tools/fuzzer-runner.js:23-46](tools/fuzzer-runner.js#L23-L46), [Makefile.js:633-640](Makefile.js#L633-L640)

### Build System Integration
The `fuzz` target in `Makefile.js` captures results and handles output formatting. In CI environments, it prints raw JSON results. On local machines, it saves logs to the `./debug/` directory with unique numeric suffixes to prevent overwriting.

```javascript
// From Makefile.js
target.fuzz = function ({ amount = 1000, fuzzBrokenAutofixes = false } = {}) {
    const { run } = require("./tools/fuzzer-runner");
    const fuzzResults = run({ amount, fuzzBrokenAutofixes });

    if (fuzzResults.length) {
        // Formats and saves unique stack traces
        const formattedResults = JSON.stringify({ results: fuzzResults }, null, 4);
        // ... logic to save to ./debug/fuzzer-log-N.json
    }
};
```

Sources: [Makefile.js:633-678](Makefile.js#L633-L678)

## Isolation and Minimization

When a bug is found, the system performs "Isolators" to make the report actionable for developers.

### Config Isolation
`isolateBadConfig` iterates through all rules enabled during the failure. It attempts to find a single-rule configuration that still produces the crash or autofix bug. This helps developers identify which specific rule logic is flawed.

Sources: [tools/eslint-fuzzer.js:77-100](tools/eslint-fuzzer.js#L77-L100)

### Autofix Pass Isolation
`isolateBadAutofixPass` identifies which specific iteration of the multi-pass autofix process caused the error. If a crash occurs on the second pass, the fuzzer identifies the source text from the end of the first pass as the true reproduction case.

Sources: [tools/eslint-fuzzer.js:108-132](tools/eslint-fuzzer.js#L108-L132)

## Ecosystem Test Summaries

The ecosystem test suite validates ESLint against third-party plugins. The `build-failure-summary.js` utility processes the raw test results to generate human-readable reports for GitHub Actions.

### Result Processing
The utility scans the `raw-results` directory for JSON files. Each file represents a plugin test result. It extracts the following data:
- **pluginKey**: The unique identifier for the tested plugin.
- **passed**: A boolean indicating test success.
- **errorMessage**: The first 1000 characters of any error encountered.

Sources: [tools/test-ecosystem/build-failure-summary.js:18-39](tools/test-ecosystem/build-failure-summary.js#L18-L39)

### Failure Reporting
The script produces two main outputs for the CI environment. It lists all failed plugins and provides a summary block containing truncated error details to assist in triage.

| Output Variable | Content |
| :--- | :--- |
| `summary_text` | Markdown text including pass/fail counts and error snippets. |
| `failed_list` | A comma-separated string of failing plugin keys. |

Sources: [tools/test-ecosystem/build-failure-summary.js:41-57](tools/test-ecosystem/build-failure-summary.js#L41-L57)

## Conclusion

The combination of the random-input fuzzer and the ecosystem test summary ensures that ESLint remains robust across millions of possible code variations and third-party integrations. The fuzzer's ability to minimize failing samples significantly reduces the time required for developers to debug complex AST-related crashes.

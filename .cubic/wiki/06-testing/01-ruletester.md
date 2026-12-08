---
title: "RuleTester Framework"
wiki_page_id: "ruletester"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [lib/rule-tester/rule-tester.js](lib/rule-tester/rule-tester.js)
- [tests/lib/rule-tester/rule-tester.js](tests/lib/rule-tester/rule-tester.js)
- [AGENTS.md](AGENTS.md)
- [Makefile.js](Makefile.js)
- [lib/linter/timing.js](lib/linter/timing.js)
</details>

# RuleTester Framework

`RuleTester` is a utility class provided by ESLint to facilitate the testing of individual rules. It provides a structured way to define valid and invalid code samples and asserts that the rule behaves as expected, including reporting the correct errors and applying appropriate autofixes.

The framework acts as a wrapper over test runners like Mocha or Jest. It uses the `Linter` class internally to execute rules against provided code snippets and compares the results against expected outcomes defined in test cases.

Sources: [lib/rule-tester/rule-tester.js:15-25](lib/rule-tester/rule-tester.js#L15-L25), [AGENTS.md:73-74](AGENTS.md#L73-L74)

## Core Architecture and Logic

The `RuleTester` framework operates by processing a collection of test scenarios. Each scenario is divided into `valid` cases (code that should produce no errors) and `invalid` cases (code that should produce specific errors or suggestions).

### Execution Flow

When you call `run()`, the framework initializes a suite using the underlying test runner's `describe` and `it` globals. It iterates through the provided cases, configuring a fresh `Linter` instance for each execution to ensure isolation.

```mermaid
flowchart TD
    Start[ruleTester.run] --> InitSuite[Initialize Suite with Rule Name]
    InitSuite --> ValidBranch{Process Valid Cases?}
    ValidBranch -->|Yes| ExecValid[Iterate Valid Array]
    ExecValid --> TestValid[Assert No Messages Reported]
    TestValid --> ValidBranch
    ValidBranch -->|No| InvalidBranch{Process Invalid Cases?}
    InvalidBranch -->|Yes| ExecInvalid[Iterate Invalid Array]
    ExecInvalid --> TestInvalid[Assert Specific Messages & Autofix]
    TestInvalid --> InvalidBranch
    InvalidBranch -->|No| End[Finish Suite]
```

The diagram above illustrates the high-level loop for processing rule test scenarios.

Sources: [lib/rule-tester/rule-tester.js:885-1100](lib/rule-tester/rule-tester.js#L885-L1100)

### Parser Wrapping

To prevent rules from using deprecated or discouraged AST properties, `RuleTester` wraps the configured parser. This wrapper intercepts the AST generation and modifies nodes, tokens, and comments to throw errors if the `start` or `end` properties are accessed, forcing the use of `range`.

Sources: [lib/rule-tester/rule-tester.js:213-247](lib/rule-tester/rule-tester.js#L213-L247)

## Test Case Configuration

Test cases are defined as either simple strings (for valid cases) or objects. Object-based test cases support extensive configuration to simulate various environments.

### Valid Test Cases

A valid test case is expected to produce zero linting messages.

| Property | Type | Description |
| :--- | :--- | :--- |
| `code` | `string` | The source code to be linted. |
| `name` | `string` | An optional descriptive name for the test case. |
| `options` | `any[]` | Array of options passed to the rule. |
| `languageOptions` | `Object` | Configuration for parser, ecmaVersion, sourceType, etc. |
| `settings` | `Object` | Shared settings available to the rule via `context.settings`. |
| `filename` | `string` | A virtual filename for the test case. |

Sources: [lib/rule-tester/rule-tester.js:37-47](lib/rule-tester/rule-tester.js#L37-L47)

### Invalid Test Cases

Invalid cases require explicit definitions of expected errors.

| Property | Type | Description |
| :--- | :--- | :--- |
| `errors` | `number \| Array` | The number of expected errors or an array of error descriptor objects. |
| `output` | `string \| null` | The expected output after autofix. If `null`, asserts no autofix occurs. |
| `only` | `boolean` | If `true`, the test runner focuses only on this case. |

Sources: [lib/rule-tester/rule-tester.js:52-64](lib/rule-tester/rule-tester.js#L52-L64)

## Assertion Logic

The framework performs multiple assertions for invalid cases to ensure precise rule behavior.

### Error Object Matching

When an array of objects is provided to `errors`, `RuleTester` validates:
1.  **Message Content**: Matches `message` (string or RegExp) or `messageId`.
2.  **Location**: Validates `line`, `column`, `endLine`, and `endColumn`.
3.  **Data**: If `messageId` is used, it verifies that the `data` provided for interpolation results in the expected final string.

Sources: [lib/rule-tester/rule-tester.js:1003-1080](lib/rule-tester/rule-tester.js#L1003-L1080)

### Autofix and Suggestions Validation

`RuleTester` automatically applies fixes if the rule is fixable. It asserts that the resulting code exactly matches the `output` property. If the rule provides suggestions, the framework validates the suggestion description, messageId, and the code resulting from applying the suggestion's fix.

```mermaid
sequenceDiagram
    participant RT as RuleTester
    participant L as Linter
    participant SC as SourceCodeFixer
    
    RT->>L: verify(code, config)
    L-->>RT: returns messages
    RT->>RT: Assert message count/type
    alt fixable is true
        RT->>SC: applyFixes(code, messages)
        SC-->>RT: fixed output
        RT->>RT: Assert output == expectedOutput
    end
```

This sequence shows the interaction between the tester, the linter, and the fixer during an invalid test case execution.

Sources: [lib/rule-tester/rule-tester.js:930-960](lib/rule-tester/rule-tester.js#L930-L960), [lib/rule-tester/rule-tester.js:1158-1250](lib/rule-tester/rule-tester.js#L1158-L1250)

## Performance Tracking

The framework supports performance monitoring of rules during testing via the `TIMING` environment variable. When enabled, it tracks the execution time of each rule and displays a summary table upon process exit.

| Header | Description |
| :--- | :--- |
| `Rule` | The unique ID of the rule. |
| `Time (ms)` | Total time spent executing the rule across all tests. |
| `Relative` | Percentage of total execution time consumed by this rule. |

Sources: [lib/linter/timing.js:28-66](lib/linter/timing.js#L28-L66)

## Summary

The `RuleTester` framework is a robust system for ensuring rule quality. It enforces best practices by restricting access to discouraged AST properties, provides deep validation for complex reporting (including data interpolation and suggestions), and allows developers to focus on specific test cases via `RuleTester.only()`. It integrates with standard Node.js test runners while maintaining a high degree of isolation for every test case.

Sources: [lib/rule-tester/rule-tester.js:770-800](lib/rule-tester/rule-tester.js#L770-L800), [AGENTS.md:73-82](AGENTS.md#L73-L82)

---
title: "Authoring Custom Rules"
wiki_page_id: "custom-rules"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](AGENTS.md)
- [lib/rule-tester/rule-tester.js](lib/rule-tester/rule-tester.js)
- [lib/rules/linebreak-style.js](lib/rules/linebreak-style.js)
- [lib/rules/handle-callback-err.js](lib/rules/handle-callback-err.js)
- [tests/lib/linter/linter.js](tests/lib/linter/linter.js)
- [tools/update-rule-type-headers.js](tools/update-rule-type-headers.js)
- [Makefile.js](Makefile.js)
</details>

# Authoring Custom Rules

ESLint rules identify and report patterns in ECMAScript/JavaScript code. Each rule consists of a source file that defines its metadata and traversal logic. The core architecture treats every rule as a plugin, allowing you to add new rules at runtime to evaluate code against an Abstract Syntax Tree (AST).

Rules subscribe to node-type events emitted by the `Linter` during AST traversal. When a rule identifies a violation, it reports the problem through a provided `context` object. Rules must be pure and synchronous; they cannot perform file I/O or use Node-specific APIs.

Sources: [AGENTS.md:78-83](AGENTS.md#L78-L83), [README.md:16-18](README.md#L16-L18)

## Rule Object Structure

Every rule source file exports a rule module. This module is an object containing two primary properties: `meta` and `create`.

### Rule Metadata (meta)
The `meta` object contains descriptive information and configuration schemas for the rule.

| Field | Description |
| :--- | :--- |
| `type` | Categorizes the rule as `problem`, `suggestion`, or `layout`. |
| `docs` | Contains documentation details like `description`, `recommended` status, and `url`. |
| `fixable` | Indicates if the rule can fix issues. Values are `"code"` or `"whitespace"`. |
| `hasSuggestions` | Boolean indicating if the rule provides alternative manual fixes. |
| `schema` | A JSON Schema defining the options the rule accepts. |
| `messages` | A map of message IDs to error message templates. |
| `deprecated` | Information about rule deprecation and potential replacements. |

Sources: [AGENTS.md:88-92](AGENTS.md#L88-L92), [lib/rules/linebreak-style.js:31-76](lib/rules/linebreak-style.js#L31-L76), [tools/update-rule-type-headers.js:189-216](tools/update-rule-type-headers.js#L189-L216)

### Rule Creator (create)
The `create` function accepts a `context` object and returns an object with visitor methods. These methods represent AST node types or selectors. The `Linter` executes these visitors as it traverses the code.

```mermaid
flowchart TD
    A[Linter starts verify] --> B[Parse Code to AST]
    B --> C[Initialize Rule via create context]
    C --> D[Return Visitor Methods]
    D --> E[Linter Traverses AST]
    E --> F{Node Type Match?}
    F -- Yes --> G[Execute Rule Visitor]
    G --> H[Rule calls context.report]
    F -- No --> I[Continue Traversal]
    H --> I
    I --> J[Return Problems]
```

This diagram shows the lifecycle of a rule during the linting process. Sources: [AGENTS.md:93-94](AGENTS.md#L93-L94), [tests/lib/linter/linter.js:1071-1100](tests/lib/linter/linter.js#L1071-L1100)

## The Context Object

The `context` object provides rules with the data and tools necessary to perform analysis. It acts as the interface between the rule logic and the ESLint engine.

### Key Properties and Methods
*  **`context.options`**: Provides an array of configurations defined by the user in their settings.
*  **`context.sourceCode`**: Grants access to the `SourceCode` object for retrieving text, comments, and tokens.
*  **`context.report(descriptor)`**: Notifies ESLint of a violation. The descriptor must include a `node` or `loc`, and a `message` or `messageId`.
*  **`context.filename`**: The name of the file being linted.
*  **`context.cwd`**: The current working directory.

Rules should factor common checks into helper functions at the module scope rather than inside `create` to improve performance.

Sources: [AGENTS.md:95-97](AGENTS.md#L95-L97), [lib/rules/linebreak-style.js:80-128](lib/rules/linebreak-style.js#L80-L128), [tests/lib/linter/linter.js:1396-1463](tests/lib/linter/linter.js#L1396-L1463)

## Reporting and Fixing

Rules report violations using `context.report()`. If a rule is defined as `fixable`, the report descriptor can include a `fix` function.

### Fixer Functions
The `fix` function receives a `fixer` object. This object provides methods to modify the source code, such as `insertTextAfter`, `replaceTextRange`, or `remove`. ESLint applies these fixes iteratively until no more fixes are available or a limit is reached.

### Suggestions
For rules where an automatic fix is not appropriate, authors can provide a `suggest` array. Each suggestion contains a description and a `fix` function that a user can manually apply through an editor integration.

```mermaid
sequenceDiagram
    participant R as Rule
    participant C as Context
    participant F as Fixer
    R->>C: context.report({ node, messageId, fix })
    Note over C: Linter collects reports
    C->>F: Execute fix(fixer)
    F-->>C: Return atomic fix command
    C->>C: Apply fix to source code
    C->>R: Re-run rule on modified source
```

This sequence illustrates how a rule interacts with the fixing mechanism. Sources: [lib/rule-tester/rule-tester.js:1159-1175](lib/rule-tester/rule-tester.js#L1159-L1175), [lib/rules/linebreak-style.js:93-127](lib/rules/linebreak-style.js#L93-L127), [tests/lib/linter/linter.js:2750-2800](tests/lib/linter/linter.js#L2750-L2800)

## Testing Custom Rules

Custom rules are tested using the `RuleTester` utility. It wraps Mocha/Jest to execute a series of `valid` and `invalid` test cases.

### Test Case Structure
*  **Valid Cases**: Strings of code or objects that should not trigger any reports.
*  **Invalid Cases**: Code samples that must trigger specific errors. These cases define the expected `messageId`, `line`, `column`, and the resulting `output` after autofixing.

Rule tests must cover expected behavior, edge cases, and error handling. For bug fixes, authors must include a test case that fails without the fix.

Sources: [AGENTS.md:104-108](AGENTS.md#L104-L108), [lib/rule-tester/rule-tester.js:819-860](lib/rule-tester/rule-tester.js#L819-L860)

## Validation and Metadata Requirements

ESLint enforces strict requirements for rule source files to maintain consistency:
1.  **Rule Index**: New rules must be registered in `lib/rules/index.js`.
2.  **Documentation**: Every rule requires a corresponding Markdown file in `docs/src/rules/`.
3.  **TSDoc Headers**: Rule files should include a JSDoc comment with the rule type annotation: `/** @type {import('../types').Rule.RuleModule} */`.
4.  **Consistency**: The build system validates that mandatory headers like "Rule Details" and "Options" exist in the documentation.

Sources: [AGENTS.md:85-87](AGENTS.md#L85-L87), [Makefile.js:464-580](Makefile.js#L464-L580), [tools/update-rule-type-headers.js:220-252](tools/update-rule-type-headers.js#L220-L252)

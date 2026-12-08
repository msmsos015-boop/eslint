---
title: "AST Utilities and Helpers"
wiki_page_id: "ast-utils"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [lib/rules/utils/ast-utils.js](lib/rules/utils/ast-utils.js)
- [lib/shared/ast-utils.js](lib/shared/ast-utils.js)
- [tests/lib/rules/utils/ast-utils.js](tests/lib/rules/utils/ast-utils.js)
- [tests/lib/shared/ast-utils.js](tests/lib/shared/ast-utils.js)
- [tests/lib/languages/js/source-code/source-code.js](tests/lib/languages/js/source-code/source-code.js)
</details>

# AST Utilities and Helpers

AST Utilities and Helpers provide a centralized set of functions to analyze and manipulate Abstract Syntax Trees (AST) in ESLint. These utilities simplify common tasks such as identifying node types, comparing tokens, and navigating scope for rules and the core linter.

The library is divided into shared utilities used across the project and specific helpers designed for rule implementation. These helpers abstract the complexities of the ESTree specification to ensure consistent analysis of JavaScript patterns.
Sources: [lib/shared/ast-utils.js](lib/shared/ast-utils.js), [lib/rules/utils/ast-utils.js](lib/rules/utils/ast-utils.js)

## Shared AST Utilities

Shared AST utilities provide foundational patterns and matching logic for code structure. These include regular expressions for line breaks and logic to identify breakable statements.

### Structural Patterns
The system uses pre-defined regex patterns to identify specific source code elements like shebangs and line terminators.

| Pattern | Description |
| :--- | :--- |
| `breakableTypePattern` | Matches AST types that support `break` or `continue` (e.g., loops and switches). |
| `lineBreakPattern` | Identifies all supported line break characters including `\n`, `\r`, and Unicode separators. |
| `shebangPattern` | Detects a shebang line (e.g., `#!/usr/bin/env node`) at the start of a file. |

Sources: [lib/shared/ast-utils.js:13-75](lib/shared/ast-utils.js#L13-L75), [tests/lib/shared/ast-utils.js:15-132](tests/lib/shared/ast-utils.js#L15-L132)

### Line Break Logic
The utility provides methods to create global matchers for line breaks. This ensures that text splitting is consistent across different operating systems and file encodings.

```mermaid
flowchart TD
    A[Source Text] --> B[createGlobalLinebreakMatcher]
    B --> C{Regex Match?}
    C -- Yes --> D[Split Text by \n, \r, \u2028, or \u2029]
    C -- No --> E[Return Original String]
```

The `createGlobalLinebreakMatcher` function returns a new `RegExp` instance with the `global` and `unicode` flags set to ensure thread safety and accurate character matching.
Sources: [lib/shared/ast-utils.js:33-40](lib/shared/ast-utils.js#L33-L40), [tests/lib/shared/ast-utils.js:46-72](tests/lib/shared/ast-utils.js#L46-L72)

## Rule-Specific Utilities

Rule utilities provide high-level APIs for inspecting node properties and relationships. These helpers are frequently used within the `create` method of ESLint rules to validate coding patterns.

### Node Identification
Helpers determine if a node matches specific JavaScript constructs, such as functions, loops, or literals.

*  **Function Detection**: `isFunction(node)` checks if a node is a `FunctionDeclaration`, `FunctionExpression`, or `ArrowFunctionExpression`.
*  **Loop Detection**: `isLoop(node)` identifies `WhileStatement`, `DoWhileStatement`, `ForStatement`, `ForInStatement`, and `ForOfStatement`.
*  **Static Values**: `getStaticStringValue(node)` extracts the string representation of literals and simple template strings.

Sources: [lib/rules/utils/ast-utils.js](lib/rules/utils/ast-utils.js), [tests/lib/rules/utils/ast-utils.js:451-512](tests/lib/rules/utils/ast-utils.js#L451-L512)

### Token Comparison and Analysis
Utilities like `equalTokens` and `canTokensBeAdjacent` allow rules to compare code chunks and determine if tokens can reside next to each other without syntax errors.

```mermaid
flowchart TD
    Start[Compare Two Nodes] --> T1[Get Tokens for Node A]
    T1 --> T2[Get Tokens for Node B]
    T2 --> Len{Same Length?}
    Len -- No --> ResultFail[Not Equal]
    Len -- Yes --> Loop[Iterate Tokens]
    Loop --> Match{Value & Type Match?}
    Match -- No --> ResultFail
    Match -- Yes --> AllDone{End of List?}
    AllDone -- No --> Loop
    AllDone -- Yes --> ResultPass[Equal Tokens]
```

The `equalTokens` helper requires a `SourceCode` instance to retrieve and compare the underlying token stream of two AST nodes.
Sources: [tests/lib/rules/utils/ast-utils.js:1134-1153](tests/lib/rules/utils/ast-utils.js#L1134-L1153)

### Location and Parenthesis Helpers
Rules often need to determine if a node is wrapped in parentheses or find the exact start of a function head (including parameters and return types).

| Function | Purpose |
| :--- | :--- |
| `isParenthesised(sourceCode, node)` | Checks if a node is wrapped in one or more pairs of parentheses. |
| `getFunctionHeadLoc(node, sourceCode)` | Returns the location range covering the `function` keyword through the parameter list. |
| `getNextLocation(sourceCode, loc)` | Calculates the next character location, accounting for line breaks. |

Sources: [tests/lib/rules/utils/ast-utils.js:416-435](tests/lib/rules/utils/ast-utils.js#L416-L435), [tests/lib/rules/utils/ast-utils.js:809-943](tests/lib/rules/utils/ast-utils.js#L809-L943)

## Scope and Variable Analysis

The utility library extends basic scope management by providing helpers to identify global references and modifying assignments.

### Global References
`isGlobalReference(node)` determines if an identifier refers to a variable defined in the global scope rather than a local or shadowed variable. This is critical for rules like `no-undef` or `no-global-assign`.

```mermaid
sequenceDiagram
    participant Rule
    participant Utils as ast-utils
    participant SM as ScopeManager
    Rule->>Utils: isGlobalReference(IdentifierNode)
    Utils->>SM: Find Variable in Current Scope
    SM-->>Utils: Variable Object
    Utils->>Utils: Check if scope is 'global'
    Utils-->>Rule: Boolean Result
```

Sources: [tests/lib/languages/js/source-code/source-code.js:1326-1550](tests/lib/languages/js/source-code/source-code.js#L1326-L1550)

### Modifying References
`getModifyingReferences(references)` filters a list of variable references to return only those where the variable's value is being changed (e.g., through assignment or update operators).
Sources: [tests/lib/rules/utils/ast-utils.js:239-340](tests/lib/rules/utils/ast-utils.js#L239-L340)

## Conclusion

AST Utilities and Helpers serve as the technical backbone for pattern matching in ESLint. By abstracting ESTree traversal and token analysis into reusable functions, they enable developers to write rules that are both accurate and performant across diverse JavaScript syntax versions.

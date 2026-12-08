---
title: "SourceCode API and Token Store"
wiki_page_id: "source-code-api"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [tests/lib/languages/js/source-code/source-code.js](tests/lib/languages/js/source-code/source-code.js)
- [tests/lib/languages/js/source-code/token-store.js](tests/lib/languages/js/source-code/token-store.js)
- [lib/rules/indent.js](lib/rules/indent.js)
- [tests/lib/linter/linter.js](tests/lib/linter/linter.js)
- [AGENTS.md](AGENTS.md)
</details>

# SourceCode API and Token Store

The `SourceCode` class provides an abstraction over JavaScript source code, encapsulating the Abstract Syntax Tree (AST), the raw source text, and the tokens that make up the program. It acts as the primary interface for rules to interact with the code's structure and metadata during the linting process.

The `TokenStore` component, integrated within `SourceCode`, manages the collection of tokens and comments. It enables efficient lookup and traversal of tokens based on ranges or AST nodes, allowing rules to examine specific parts of the source code that are not explicitly represented as nodes in the AST.

Sources: [tests/lib/languages/js/source-code/source-code.js](tests/lib/languages/js/source-code/source-code.js), [AGENTS.md:50-52](AGENTS.md#L50-L52)

## SourceCode Architecture

The `SourceCode` object is initialized with the source text and the AST produced by a parser. It ensures that tokens and comments are stored and sorted by their range in the file.

```mermaid
classDiagram
    class SourceCode {
        +string text
        +Object ast
        +Array lines
        +boolean hasBOM
        +Object scopeManager
        +Object parserServices
        +getText(node, before, after) string
        +getLoc(node) Object
        +getRange(node) Array
        +getScope(node) Scope
        +traverse() Array
        +markVariableAsUsed(name, node) boolean
    }
    class TokenStore {
        +getTokenBefore(node, options) Token
        +getTokenAfter(node, options) Token
        +getTokens(node, options) Array
        +getCommentsBefore(node) Array
    }
    SourceCode *-- TokenStore : contains
```

Sources: [tests/lib/languages/js/source-code/source-code.js:46-75](tests/lib/languages/js/source-code/source-code.js#L46-L75), [tests/lib/languages/js/source-code/token-store.js:51](tests/lib/languages/js/source-code/token-store.js#L51)

### Core Properties
`SourceCode` maintains several read-only properties that describe the state of the source file:
*  **text**: The full source code string, excluding the Byte Order Mark (BOM) if present.
*  **ast**: The root node of the parsed Abstract Syntax Tree.
*  **lines**: An array of strings representing each line of the source code.
*  **hasBOM**: A boolean indicating if the original source text contained a UTF-8 BOM.
*  **tokensAndComments**: A combined, sorted list of all tokens and comments in the file.

Sources: [tests/lib/languages/js/source-code/source-code.js:46-55, 126-157](tests/lib/languages/js/source-code/source-code.js#L46-L55)

## TokenStore API

The `TokenStore` class provides methods to retrieve tokens and comments relative to AST nodes or specific range indices. It allows rules to perform fine-grained analysis of the source code's lexical structure.

### Token Retrieval Methods
| Method | Description |
| :--- | :--- |
| `getTokens(node, options)` | Retrieves all tokens for a given node. |
| `getTokenBefore(node, options)` | Retrieves the single token immediately preceding a node or token. |
| `getTokenAfter(node, options)` | Retrieves the single token immediately following a node or token. |
| `getFirstToken(node, options)` | Retrieves the first token of a node's token stream. |
| `getLastToken(node, options)` | Retrieves the last token of a node's token stream. |
| `getTokensBetween(nodeA, nodeB)` | Retrieves all tokens between two nodes. |

Sources: [tests/lib/languages/js/source-code/token-store.js:54-200](tests/lib/languages/js/source-code/token-store.js#L54-L200)

### Retrieval Options
Most `TokenStore` methods accept an options object or an integer (treated as `skip` or `count`).
*  **includeComments**: (boolean) If true, includes comments in the returned results.
*  **filter**: (function) A callback to filter tokens based on custom criteria.
*  **skip**: (number) The number of tokens to skip before returning.
*  **count**: (number) The number of tokens to return.

Sources: [tests/lib/languages/js/source-code/token-store.js:77-100](tests/lib/languages/js/source-code/token-store.js#L77-L100)

### Comment Handling
`TokenStore` provides specialized methods for accessing comments associated with specific points in the code:
*  **getCommentsBefore(node)**: Returns comments that appear before a node or token.
*  **getCommentsAfter(node)**: Returns comments that appear after a node or token.
*  **getCommentsInside(node)**: Returns all comments contained within a node's range.

Sources: [tests/lib/languages/js/source-code/token-store.js:710-754](tests/lib/languages/js/source-code/token-store.js#L710-L754)

## Data Flow in Linting

When the `Linter` processes a file, it creates a `SourceCode` instance. This instance is then passed to rules through the `context` object, enabling them to query the code's structure.

```mermaid
flowchart TD
    A[Parser] -->|AST + Tokens| B(Linter)
    B --> C[Create SourceCode Instance]
    C --> D[Initialize TokenStore]
    D --> E[Execute Rules]
    E -->|Queries| F[SourceCode API]
    F -->|Retrieves| G[AST Nodes / Tokens]
```

Sources: [tests/lib/linter/linter.js:2038-2055](tests/lib/linter/linter.js#L2038-L2055), [AGENTS.md:50-55](AGENTS.md#L50-L55)

## Practical Applications in Rules

Rules use `SourceCode` and `TokenStore` to determine specific formatting or logical patterns.

### Indentation Analysis
The `indent` rule uses a specialized `TokenInfo` helper class to map the first tokens of every line and determine their actual indentation using `SourceCode.text`.

Sources: [lib/rules/indent.js:156-180](lib/rules/indent.js#L156-L180)

### Scope and Variable Tracking
`SourceCode` provides methods to interact with the `ScopeManager`:
*  **getScope(node)**: Returns the scope associated with a specific node.
*  **markVariableAsUsed(name, node)**: Marks a variable in a specific scope as used, preventing "unused variable" warnings.
*  **getDeclaredVariables(node)**: Retrieves all variables declared by a specific node.

Sources: [tests/lib/languages/js/source-code/source-code.js:520-550, 715-730](tests/lib/languages/js/source-code/source-code.js#L520-L550)

## Location and Range Mapping

`SourceCode` facilitates the conversion between different ways of representing positions in the file.

### Coordinate Conversion
*  **getLocFromIndex(index)**: Converts a raw range index (0-based) into a line/column object (line is 1-based, column is 0-based).
*  **getIndexFromLoc(loc)**: Converts a line/column object into a raw range index.

Sources: [tests/lib/languages/js/source-code/source-code.js:460-515](tests/lib/languages/js/source-code/source-code.js#L460-L515)

### Text Extraction
The `getText(node, before, after)` method extracts the source string for a node. The optional `before` and `after` parameters allow rules to include extra characters around the node's range.

Sources: [tests/lib/languages/js/source-code/source-code.js:255-290](tests/lib/languages/js/source-code/source-code.js#L255-L290)

## Summary

The `SourceCode` API and `TokenStore` are fundamental to ESLint's ability to analyze JavaScript. While the AST provides the high-level logical structure, the `SourceCode` API provides the necessary context—such as whitespace, comments, and raw text—required for comprehensive linting and formatting rules. By centralizing token management in the `TokenStore`, ESLint ensures that rules can perform complex lexical analysis efficiently.

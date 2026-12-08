---
title: "Rule Engine & Visitor Pattern"
wiki_page_id: "rule-engine"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [lib/linter/linter.js](lib/linter/linter.js)
- [lib/rules/require-atomic-updates.js](lib/rules/require-atomic-updates.js)
- [AGENTS.md](AGENTS.md)
- [tests/lib/linter/linter.js](tests/lib/linter/linter.js)
- [tests/lib/rule-tester/rule-tester.js](tests/lib/rule-tester/rule-tester.js)
- [lib/linter/timing.js](lib/linter/timing.js)
- [lib/shared/traverser.js](lib/shared/traverser.js)
</details>

# Rule Engine & Visitor Pattern

The Rule Engine in ESLint provides a pluggable architecture for analyzing Abstract Syntax Trees (AST) and reporting problematic patterns. It uses a **Visitor Pattern** to decouple the tree traversal logic from the specific analysis logic implemented in rules. The engine traverses the AST and emits events for each node type, which rules subscribe to via specific visitor methods.

Sources: [AGENTS.md:46-51](AGENTS.md#L46-L51), [lib/linter/linter.js](lib/linter/linter.js)

## Architecture Overview

The system operates within the `Linter` class, which is a pure and synchronous component. The `verify()` method initiates the process by parsing code into an AST and then traversing that tree. During traversal, the engine maintains a code path analysis and emits events that rules use to perform inspections.

### Core Components

| Component | Responsibility |
| :--- | :--- |
| `Linter` | Orchestrates the `verify` process, manages rule registration, and handles source code analysis. |
| `Traverser` | Performs the depth-first search of the AST, entering and exiting nodes. |
| `Rule Engine` | Loads rules and maps node events to rule visitor methods. |
| `SourceCode` | Encapsulates the AST, original text, and provides utility methods like `getScope()` or `getAllComments()`. |

Sources: [AGENTS.md:46-56](AGENTS.md#L46-L56), [tests/lib/linter/linter.js:779-798](tests/lib/linter/linter.js#L779-L798)

## The Visitor Pattern

Rules analyze code by providing a `create` method that returns an object containing visitor methods. These methods correspond to AST node types (e.g., `Identifier`, `FunctionDeclaration`) or code path events (e.g., `onCodePathStart`).

### Execution Flow

The `Traverser` visits each node twice: once when entering the node and once when exiting. Rules subscribe to these phases using the node name for entry (e.g., `Literal`) or the node name with `:exit` for exit (e.g., `Literal:exit`).

```mermaid
sequenceDiagram
    participant T as Traverser
    participant RE as Rule Engine
    participant R as Rule Visitor
    T->>RE: Enter Node (e.g., Identifier)
    RE->>R: Execute Identifier(node)
    T->>T: Traverse Children
    T->>RE: Exit Node
    RE->>R: Execute Identifier:exit(node)
```

Rules can also use CSS-style selectors to target specific patterns, such as `"Identifier[name='foo']"` or `:expression:exit`.

Sources: [AGENTS.md:65-68](AGENTS.md#L65-L68), [lib/rules/require-atomic-updates.js:189-214](lib/rules/require-atomic-updates.js#L189-L214), [tests/lib/linter/linter.js:1066-1080](tests/lib/linter/linter.js#L1066-L1080)

## Rule Structure and Registration

Each rule is defined as a module exporting a `meta` object and a `create` function. The `meta` object contains the rule's documentation, schema for options, and error messages.

### Rule Module Definition

```javascript
module.exports = {
    meta: {
        type: "problem", // suggestion | layout
        docs: { description: "Brief description", url: "..." },
        schema: [], // JSON Schema for options
        messages: { errorKey: "Message with {{data}}" }
    },
    create(context) {
        return {
            Identifier(node) {
                if (node.name === "forbidden") {
                    context.report({ node, messageId: "errorKey", data: { data: "..." } });
                }
            }
        };
    }
};
```

The `context` object provides rules with information about the file and utilities to report issues. It includes `sourceCode`, `settings`, `filename`, and the `report()` function.

Sources: [AGENTS.md:65-74](AGENTS.md#L65-L74), [lib/rules/require-atomic-updates.js:124-150](lib/rules/require-atomic-updates.js#L124-L150), [tests/lib/linter/linter.js:1150-1170](tests/lib/linter/linter.js#L1150-L1170)

## Code Path Analysis

Beyond simple node visiting, the engine supports **Code Path Analysis**. This allows rules to track state across different segments of execution, identifying patterns like race conditions or unreachable code. Rules tap into this by implementing specific hooks:

*  `onCodePathStart`: Triggered at the beginning of a code path (e.g., start of a function).
*  `onCodePathSegmentStart`: Triggered when entering a specific branch or segment.
*  `onCodePathEnd`: Triggered at the end of the analysis.

### Code Path Logic in Rules

Rules like `require-atomic-updates` use these hooks to manage stacks of variable references and detect if a variable has been "outdated" by an `await` expression before being reassigned.

```mermaid
flowchart TD
    Start[onCodePathStart] --> Seg[onCodePathSegmentStart]
    Seg --> Visit[Visit Nodes/Identifiers]
    Visit --> Expr[":expression:exit"]
    Expr --> IsAwait{Type == Await?}
    IsAwait -- Yes --> Outdated[Mark variables outdated]
    IsAwait -- No --> Check[Check for non-atomic updates]
    Check --> End[onCodePathEnd]
```

Sources: [lib/rules/require-atomic-updates.js:154-188](lib/rules/require-atomic-updates.js#L154-L188), [tests/lib/linter/linter.js:100-120](tests/lib/linter/linter.js#L100-L120)

## Rule Timing and Performance

The engine includes a performance tracking system that measures the execution time of individual rules. This is enabled via the `TIMING` environment variable. The system wraps rule visitor methods with a timer to calculate total millisecond consumption and relative percentage of execution time.

Sources: [lib/linter/timing.js:50-80](lib/linter/timing.js#L50-L80), [AGENTS.md:31](AGENTS.md#L31)

## Testing Rules

Rules are validated using the `RuleTester` utility, which wraps a test framework (like Mocha) to execute a suite of `valid` and `invalid` cases. It verifies that:
1. Valid code produces zero errors.
2. Invalid code produces the exact number and type of errors specified.
3. Autofixers (if present) produce the expected output string.

Sources: [tests/lib/rule-tester/rule-tester.js:200-250](tests/lib/rule-tester/rule-tester.js#L200-L250), [AGENTS.md:60-63](AGENTS.md#L60-L63)

## Summary

The Rule Engine leverages the Visitor Pattern and AST traversal to provide a flexible environment for code analysis. By abstracting the traversal logic into a centralized `Traverser` and exposing a hook-based API for rules, the system allows developers to focus on pattern matching and logic without managing tree navigation. The inclusion of code path analysis and timing utilities ensures that rules can perform complex analysis while remaining performant.

Sources: [AGENTS.md](AGENTS.md), [lib/linter/linter.js](lib/linter/linter.js)

---
title: "Code Path Analysis"
wiki_page_id: "code-path-analysis"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [lib/linter/code-path-analysis/code-path-analyzer.js](lib/linter/code-path-analysis/code-path-analyzer.js)
- [lib/linter/code-path-analysis/code-path.js](lib/linter/code-path-analysis/code-path.js)
- [lib/linter/code-path-analysis/code-path-segment.js](lib/linter/code-path-analysis/code-path-segment.js)
- [tests/lib/linter/code-path-analysis/code-path-analyzer.js](tests/lib/linter/code-path-analysis/code-path-analyzer.js)
- [lib/linter/linter.js](lib/linter/linter.js)
</details>

# Code Path Analysis

Code Path Analysis tracks the execution flow of a program or function by representing it as a series of connected segments. This system allows ESLint to identify unreachable code, exhaustive returns, and complex control flow patterns during the linting process.

The analysis executes synchronously during the traversal of the Abstract Syntax Tree (AST). It emits specific events that rules can subscribe to, such as `onCodePathStart` and `onCodePathSegmentStart`, allowing rules to perform logic based on the program's control flow rather than just its syntax.
Sources: [lib/linter/linter.js](lib/linter/linter.js), [AGENTS.md:52-54](AGENTS.md#L52-L54), [tests/lib/linter/code-path-analysis/code-path-analyzer.js:93-100](tests/lib/linter/code-path-analysis/code-path-analyzer.js#L93-L100)

## Core Components

The analysis system consists of three primary classes that manage the hierarchy and connections of code execution paths.

### CodePath
The `CodePath` class represents the entire control flow of a single program or function. It maintains a reference to its parent (upper) code path and a collection of child code paths, forming a tree structure that mirrors function nesting.
Sources: [lib/linter/code-path-analysis/code-path.js](lib/linter/code-path-analysis/code-path.js), [tests/lib/linter/code-path-analysis/code-path-analyzer.js:106-118](tests/lib/linter/code-path-analysis/code-path-analyzer.js#L106-L118)

### CodePathSegment
A `CodePathSegment` is a basic block of code where the execution flow is linear. Segments are connected via `nextSegments` and `prevSegments` arrays to represent branches, loops, and jumps.
Sources: [lib/linter/code-path-analysis/code-path-segment.js](lib/linter/code-path-analysis/code-path-segment.js), [tests/lib/linter/code-path-analysis/code-path-analyzer.js:154-173](tests/lib/linter/code-path-analysis/code-path-analyzer.js#L154-L173)

### CodePathAnalyzer
The `CodePathAnalyzer` is the engine that drives the analysis. It listens to AST traversal events and updates the current code path and segments accordingly.
Sources: [lib/linter/code-path-analysis/code-path-analyzer.js](lib/linter/code-path-analysis/code-path-analyzer.js), [tests/lib/linter/code-path-analysis/code-path-analyzer.js:93-95](tests/lib/linter/code-path-analysis/code-path-analyzer.js#L93-L95)

## Architecture and Data Flow

The following diagram illustrates the relationship between `CodePath` objects and their internal segments.

```mermaid
classDiagram
    class CodePath {
        +String id
        +CodePath upper
        +CodePath[] childCodePaths
        +CodePathSegment initialSegment
        +CodePathSegment[] finalSegments
        +CodePathSegment[] returnedSegments
        +CodePathSegment[] thrownSegments
    }
    class CodePathSegment {
        +String id
        +CodePathSegment[] nextSegments
        +CodePathSegment[] prevSegments
        +Boolean reachable
    }
    CodePath "1" *-- "many" CodePathSegment : contains
    CodePath "1" o-- "1" CodePath : upper
    CodePathSegment "many" -- "many" CodePathSegment : connections
```

This structure allows the analyzer to track how execution enters a function (initial segment) and all possible ways it can exit (returned or thrown segments).
Sources: [tests/lib/linter/code-path-analysis/code-path-analyzer.js:106-148](tests/lib/linter/code-path-analysis/code-path-analyzer.js#L106-L148)

### Analysis Hierarchy and Lifecycle
When the linter encounters a function or a program node, the `CodePathAnalyzer` creates a new `CodePath`.

| Event | Trigger Point |
| :--- | :--- |
| `onCodePathStart` | Start of a `Program`, `FunctionDeclaration`, `FunctionExpression`, or `ArrowFunctionExpression`. |
| `onCodePathSegmentStart` | When execution enters a new basic block (e.g., entering an `if` block or after a `return`). |
| `onCodePathSegmentEnd` | When execution leaves a basic block. |
| `onCodePathEnd` | End of the function or program node. |
| `onCodePathSegmentLoop` | When an edge is created from a tail segment back to a head segment (e.g., in `while` or `for` loops). |
Sources: [tests/lib/linter/code-path-analysis/code-path-analyzer.js:192-332](tests/lib/linter/code-path-analysis/code-path-analyzer.js#L192-L332), [tests/lib/linter/code-path-analysis/code-path-analyzer.js:464-475](tests/lib/linter/code-path-analysis/code-path-analyzer.js#L464-L475)

## Control Flow Logic

The analyzer handles complex JavaScript control flow including conditional branching and loops.

### Branching and Unreachability
The analyzer tracks the `reachable` state of segments. If code follows a `return` or `throw` statement without a label or surrounding loop to catch it, the analyzer identifies subsequent segments as unreachable.

```mermaid
flowchart TD
    Start[Initial Segment] --> If{If Condition}
    If -- True --> Ret[Return Segment]
    If -- False --> Else[Else Segment]
    Ret --> Unreachable[Unreachable Segment]
    Else --> End[Final Segment]
    style Unreachable fill:#f96,stroke:#333,stroke-dasharray: 5 5
```

Rules can specifically listen for unreachable segments using the `onUnreachableCodePathSegmentStart` event.
Sources: [tests/lib/linter/code-path-analysis/code-path-analyzer.js:334-350](tests/lib/linter/code-path-analysis/code-path-analyzer.js#L334-L350), [tests/lib/linter/code-path-analysis/code-path-analyzer.js:180-183](tests/lib/linter/code-path-analysis/code-path-analyzer.js#L180-L183)

### Loop Handling
Loops create cycles in the code path graph. The analyzer identifies these cycles and triggers `onCodePathSegmentLoop`. This event provides references to the `fromSegment` (where the loop ends) and the `toSegment` (where the loop restarts).
Sources: [tests/lib/linter/code-path-analysis/code-path-analyzer.js:464-475](tests/lib/linter/code-path-analysis/code-path-analyzer.js#L464-L475)

| Loop Type | Connection Logic |
| :--- | :--- |
| `WhileStatement` | Connects the end of the body back to the test condition. |
| `DoWhileStatement` | Connects the body end to the test, and the test back to the body start. |
| `ForStatement` | Connects the `update` expression segment back to the `test` segment. |
| `ForIn` / `ForOf` | Connects the end of the body back to the iteration start. |
Sources: [tests/lib/linter/code-path-analysis/code-path-analyzer.js:466-577](tests/lib/linter/code-path-analysis/code-path-analyzer.js#L466-L577)

## Implementation Example: Tracking Segment Entry
Rules interact with code path analysis by defining listeners in the `create` method.

```javascript
// Example Rule Listener
create(context) {
    return {
        onCodePathStart(codePath, node) {
            // Logic for when a new path (function) starts
        },
        onCodePathSegmentStart(segment, node) {
            // segment.id is a unique string
            // segment.reachable indicates if code can execute here
        }
    };
}
```

Sources: [tests/lib/linter/code-path-analysis/code-path-analyzer.js:93-104](tests/lib/linter/code-path-analysis/code-path-analyzer.js#L93-L104), [tests/lib/linter/code-path-analysis/code-path-analyzer.js:154-162](tests/lib/linter/code-path-analysis/code-path-analyzer.js#L154-L162)

## Summary
Code Path Analysis transforms the linear AST traversal into a directed graph of execution segments. By providing unique IDs and connectivity data for every basic block, it enables ESLint rules to detect sophisticated logical errors such as unreachable code and improper function exits that are invisible to pure syntax analysis.
Sources: [tests/lib/linter/code-path-analysis/code-path-analyzer.js:106-125](tests/lib/linter/code-path-analysis/code-path-analyzer.js#L106-L125), [tests/lib/linter/code-path-analysis/code-path-analyzer.js:144-148](tests/lib/linter/code-path-analysis/code-path-analyzer.js#L144-L148)

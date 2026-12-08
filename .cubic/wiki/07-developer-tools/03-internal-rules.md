---
title: "Internal Rules and Meta-Linting"
wiki_page_id: "internal-rules"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [tools/internal-rules/index.js](tools/internal-rules/index.js)
- [tools/internal-rules/no-invalid-meta.js](tools/internal-rules/no-invalid-meta.js)
- [tests/tools/internal-rules/no-invalid-meta.js](tests/tools/internal-rules/no-invalid-meta.js)
- [AGENTS.md](AGENTS.md)
- [Makefile.js](Makefile.js)
</details>

# Internal Rules and Meta-Linting

Internal rules and meta-linting constitute the specialized validation layer used to ensure the quality and consistency of the ESLint codebase itself. Unlike public rules that target general JavaScript patterns, these internal rules specifically target the structure of ESLint rule files, documentation, and metadata to maintain project standards.

The internal linting system operates during development and continuous integration. It validates that every rule includes required metadata, follows the correct architectural boundaries, and provides appropriate documentation headers. This process, often referred to as "meta-linting," prevents regression in the rule development lifecycle.

Sources: [AGENTS.md:68-68](AGENTS.md#L68), [tools/internal-rules/index.js](tools/internal-rules/index.js)

## Architecture and Rule Structure

Internal rules reside in the `tools/internal-rules/` directory. They are exposed through a plugin-like interface that the project uses to lint itself. This internal plugin is loaded by the ESLint engine when running project-wide linting commands.

### Rule Requirements
Every internal rule must adhere to the standard ESLint rule structure, exporting a `meta` object and a `create` function. The `meta` object describes the rule's properties, while the `create` function defines the AST (Abstract Syntax Tree) visitors that perform the actual analysis.

```mermaid
graph TD
    A[Internal Rule File] --> B[meta Object]
    A --> C[create Function]
    B --> D[docs: description, recommended, url]
    B --> E[schema: options validation]
    B --> F[fixable: code or whitespace]
    B --> G[messages: messageId mapping]
    C --> H[AST Visitors]
    H --> I[context.report]
```

The architecture enforces strict layering. For example, rules in `lib/rules/` are forbidden from accessing Node-specific APIs or performing asynchronous operations. Internal meta-rules often validate that these architectural constraints are met.

Sources: [AGENTS.md:70-85](AGENTS.md#L70-L85), [tools/internal-rules/no-invalid-meta.js:14-20](tools/internal-rules/no-invalid-meta.js#L14-L20)

## The no-invalid-meta Internal Rule

The `no-invalid-meta` rule is a primary tool for meta-linting. It validates the structure of the `meta` object within ESLint's own rules to ensure they contain all mandatory fields and valid configurations.

### Validated Components
The rule specifically checks for:
*  **Mandatory Export:** Ensures the file exports an object with a `create` method.
*  **Missing Meta:** Identifies rules that lack the `meta` property entirely.
*  **Metadata Content:** Verifies the presence of `meta.docs`, `meta.schema`, and valid `meta.type` definitions.
*  **Fixable Consistency:** Ensures that if a rule provides a `fix` function in `context.report()`, it also declares the `meta.fixable` property.

### Reporting Logic
When the rule encounters a violation, it uses specific `messageId` keys to report the problem.

| messageId | Description |
| :--- | :--- |
| `noExport` | The file does not export a valid rule object. |
| `missingMeta` | The rule object is missing the required `meta` property. |
| `missingMetaDocs` | The `meta` object is missing the `docs` property. |
| `missingFixable` | The rule has a fixer but `meta.fixable` is not defined. |

Sources: [tools/internal-rules/no-invalid-meta.js:46-65](tools/internal-rules/no-invalid-meta.js#L46-L65), [tests/tools/internal-rules/no-invalid-meta.js:100-155](tests/tools/internal-rules/no-invalid-meta.js#L100-L155)

## Build and Execution Flow

The internal linting process is integrated into the project's task runner, `Makefile.js`. Developers trigger these checks via `npm run lint`.

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant MK as Makefile.js
    participant EL as ESLint CLI
    participant IR as Internal Rules
    Dev->>MK: npm run lint
    MK->>EL: node bin/eslint.js .
    EL->>IR: Load tools/internal-rules/index.js
    IR-->>EL: Register internal rules
    EL->>EL: Lint project files
    EL-->>Dev: Return results
```

The `target.checkRuleFiles` task in `Makefile.js` performs additional manual meta-linting checks that are not yet fully encapsulated in AST rules. It validates:
1.  **Documentation Consistency:** Matches rule IDs in the index against documentation filenames.
2.  **Mandatory Headers:** Ensures rule documentation includes "Rule Details" and "Options" sections.
3.  **Recommended Parity:** Verifies that rules marked as `recommended` in metadata are also present in the `eslint:recommended` configuration package.

Sources: [Makefile.js:630-745](Makefile.js#L630-L745), [AGENTS.md:25-30](AGENTS.md#L25-L30)

## Documentation Meta-Linting

Meta-linting extends beyond rule code into documentation files (`docs/src/rules/*.md`). The `tools/check-rule-examples.js` script validates the code snippets provided within rule documentation.

### Example Validation Flow
1.  **Parsing:** The script uses `markdown-it` to extract code blocks tagged with `::: incorrect` or `::: correct`.
2.  **Configuration Check:** It verifies that each example includes an inline ESLint configuration comment.
3.  **Linter Verification:** It runs the ESLint `Linter` class against the example code.
4.  **Expectation Matching:** It confirms that "incorrect" examples actually produce the reported linting error and that "correct" examples pass without errors.

Sources: [tools/check-rule-examples.js:125-220](tools/check-rule-examples.js#L125-L220), [AGENTS.md:95-100](AGENTS.md#L95-L100)

Internal rules and meta-linting serve as the project's primary defense against structural decay. By automating the verification of rule metadata, documentation examples, and architectural boundaries, ESLint ensures that new contributions meet the same rigorous standards as established built-in rules.

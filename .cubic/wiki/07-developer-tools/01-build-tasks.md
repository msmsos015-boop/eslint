---
title: "Build Tasks and Tooling"
wiki_page_id: "build-tasks"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [Makefile.js](Makefile.js)
- [package.json](package.json)
- [AGENTS.md](AGENTS.md)
- [tools/update-readme.js](tools/update-readme.js)
- [tools/check-rule-examples.js](tools/check-rule-examples.js)
- [tools/fetch-docs-links.js](tools/fetch-docs-links.js)
</details>

# Build Tasks and Tooling

Build tasks and tooling manage the development lifecycle of ESLint. This system automates code validation, testing, documentation generation, and project releases. The infrastructure ensures that project metadata, such as the README and rule documentation, remains consistent with the source code.

The project uses a custom JavaScript-based build system instead of a traditional Makefile. Most automation logic resides in `Makefile.js`, which leverages the `shelljs` library to execute shell commands across different operating systems. Developers interact with these tasks primarily through `npm` scripts defined in `package.json`.

Sources: [Makefile.js:1-26](Makefile.js#L1-L26), [AGENTS.md:31-34](AGENTS.md#L31-L34), [package.json:57-89](package.json#L57-L89)

## Build System Architecture

The build system functions as an orchestration layer. `Makefile.js` defines "targets" as properties on a global `target` object. The project uses `shelljs/make` to execute these functions from the command line.

```mermaid
flowchart TD
    User([Developer]) --> NPM[npm run script]
    NPM --> wrapper[node Makefile.js target]
    wrapper --> Make[Makefile.js]
    subgraph Execution
        Make --> Target[Target Function]
        Target --> ShellJS[shelljs/exec]
        ShellJS --> Tools[External CLI Tools]
    end
    Tools --> c8[c8 coverage]
    Tools --> Mocha[Mocha]
    Tools --> Webpack[Webpack]
```

This diagram shows how user commands propagate from npm scripts through Makefile.js to specific execution tools.
Sources: [Makefile.js:28-40](Makefile.js#L28-L40), [AGENTS.md:33-34](AGENTS.md#L33-L34), [package.json:57-80](package.json#L57-L80)

### Core Components
*  **Makefile.js**: The central entry point for build logic. It defines tasks for linting, testing, and site generation.
*  **shelljs**: Provides Unix-like shell commands (cat, cd, exec, find, mkdir) in JavaScript.
*  **npm scripts**: Acts as a standard interface for common commands like `npm test` or `npm run lint`.

Sources: [Makefile.js:15-50](Makefile.js#L15-L50), [package.json:57-89](package.json#L57-L89)

## Verification and Testing Tasks

Verification tasks validate code quality and correctness. These include static analysis (linting), unit testing, and automated fuzzing.

### Testing Suites
The project implements several testing layers:
1.  **Unit Tests**: Executes via Mocha. The `target.mocha` task also checks code coverage using `c8`.
2.  **Browser Tests**: Uses Cypress to test the Webpack-bundled version of ESLint.
3.  **Fuzzing**: The `target.fuzz` task executes the fuzzer-runner to find edge cases in the parser and rules.
4.  **Performance**: Uses the `hyperfine` tool to benchmark ESLint performance against single and multiple files.

Sources: [Makefile.js:387-434](Makefile.js#L387-L434), [Makefile.js:630-660](Makefile.js#L630-L660), [AGENTS.md:19-24](AGENTS.md#L19-L24)

### Static Analysis
Linting tasks verify both JavaScript and Markdown files. The `target.lint` function runs ESLint on the codebase and `markdownlint-cli2` on documentation.

Sources: [Makefile.js:347-380](Makefile.js#L347-L380), [package.json:62-67](package.json#L62-L67)

| Task Name | Tool | Description |
| :--- | :--- | :--- |
| `lint` | ESLint / markdownlint | Validates JS and MD source files. |
| `mocha` | Mocha / c8 | Runs unit tests and enforces 99% coverage. |
| `fuzz` | Custom runner | Runs 1000 iterations of random code to find crashes. |
| `perf` | Hyperfine | Measures loading and linting speed. |
| `checkLicenses` | npm-license | Validates that dependencies use permissible open-source licenses. |

Sources: [Makefile.js:347-380](Makefile.js#L347-L380), [Makefile.js:387-434](Makefile.js#L387-L434), [Makefile.js:589-620](Makefile.js#L589-L620), [AGENTS.md:19-27](AGENTS.md#L19-L27)

## Documentation Tooling

Documentation tools automate the generation and validation of the ESLint website and rule documentation.

### Site Generation Flow
The `target.gensite` task performs a multi-step process to build the documentation data:
1.  **Rule Versioning**: Scans rule documentation files to determine when rules were added or removed.
2.  **Index Generation**: Produces `rules.json` and `rules_meta.json` for the site.
3.  **Formatter Examples**: Executes `tools/generate-formatter-examples.js` to create documentation showing different output styles.

```mermaid
flowchart TD
    Src[docs/src/rules/*.md] --> Target[target.gensite]
    Target --> Ver[Update rule_versions.json]
    Target --> Index[Generate rules.json]
    Target --> Examples[generateFormatterExamples]
    Index --> Data[_data/rules.json]
    Ver --> Data
    Examples --> FormatterDoc[docs/src/use/formatters/index.md]
```

This diagram represents the data flow during the documentation build process.
Sources: [Makefile.js:464-508](Makefile.js#L464-L508), [tools/generate-formatter-examples.js:15-30](tools/generate-formatter-examples.js#L15-L30)

### Rule Validation
The project includes specialized tools to ensure rule documentation quality:
*  **Rule File Check**: `target.checkRuleFiles` validates that every rule has a documentation file and test file. It checks for mandatory headers like "Rule Details" and "Options".
*  **Example Validation**: `tools/check-rule-examples.js` parses Markdown files, extracts code blocks, and runs them through the ESLint Linter class. It ensures that "incorrect" examples actually report errors and "correct" examples do not.

Sources: [Makefile.js:514-580](Makefile.js#L514-L580), [tools/check-rule-examples.js:145-180](tools/check-rule-examples.js#L145-L180)

## Release Management

The project uses `eslint-release` and custom build targets to handle the automated release process. The process is divided into generation and publication phases.

### Release Sequence
1.  **Generation**: The `generateRelease` function uses `ReleaseOps.generateRelease` to update the changelog and version. It then generates a blog post using an EJS template.
2.  **Versioning**: Updates `docs/src/_data/versions.json` to reflect the new latest or next version.
3.  **Publication**: `publishRelease` pushes the generated commits and tags to GitHub and publishes the package to npm.

Sources: [Makefile.js:246-290](Makefile.js#L246-L290), [Makefile.js:300-336](Makefile.js#L300-L336)

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant MF as Makefile.js
    participant RO as ReleaseOps
    participant Git as GitHub
    participant NPM as npm Registry

    Dev->>MF: target.generateRelease(packageTag)
    MF->>RO: generateRelease()
    RO-->>MF: Release Info
    MF->>MF: target.gensite()
    MF->>MF: generateBlogPost()
    MF->>Git: commit & tag (local)
    Dev->>MF: target.publishRelease()
    MF->>RO: publishRelease()
    RO->>NPM: npm publish
    MF->>Git: push branch & tags
```

This sequence diagram shows the steps taken to release a new version of ESLint.
Sources: [Makefile.js:246-336](Makefile.js#L246-L336)

## Summary

Build tasks and tooling in ESLint provide a unified infrastructure for maintaining a large-scale project. By centering logic in `Makefile.js` and providing wrappers in `package.json`, the project maintains cross-platform compatibility for developers. Specialized scripts like `update-readme.js` and `check-rule-examples.js` reduce manual maintenance efforts and ensure that documentation accurately reflects the behavior of the linting engine.

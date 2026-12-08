---
title: "Contribution Guidelines & AI Policy"
wiki_page_id: "contributing"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CONTRIBUTING.md](CONTRIBUTING.md)
- [AGENTS.md](AGENTS.md)
- [README.md](README.md)
- [Makefile.js](Makefile.js)
- [package.json](package.json)
</details>

# Contribution Guidelines & AI Policy

ESLint provides a structured framework for community contributions, covering bug reports, feature requests, and code submissions. The project follows strict architectural layering and requires specific disclosures for AI-assisted content to maintain code quality and legal compliance.

Sources: [CONTRIBUTING.md:1-5](CONTRIBUTING.md#L1-L5), [README.md:1-10](README.md#L1-L10)

## AI Usage Policy

ESLint welcomes AI-assisted contributions provided they adhere to the project's [AI Usage Policy](https://eslint.org/docs/latest/contribute/ai-policy). AI agents and human contributors using AI tools must disclose the specific model used in all GitHub interactions.

### Disclosure Requirements
You must include a bold disclosure sentence based on the type of submission:

| Submission Type | Requirement | Location |
| :--- | :--- | :--- |
| **Issues** | **This issue was created with AI (Model Name).** | Top of body |
| **Pull Requests** | **This pull request was created with AI (Model Name).** | Top of description |
| **Comments** | **Created by AI (Model Name).** | Final paragraph |

AI-generated Pull Requests are only considered for issues previously labeled as `accepted`. Furthermore, maintainer feedback requires a human response rather than an AI-generated one.

Sources: [AGENTS.md:5-24](AGENTS.md#L5-L24), [CONTRIBUTING.md:10-14](CONTRIBUTING.md#L10-L14)

## Contributor Requirements

### Code of Conduct and CLA
Contributors must adhere to the [OpenJS Foundation Code of Conduct](https://eslint.org/conduct). Before a first Pull Request can be merged, you must sign the [Contributor License Agreement (CLA)](https://cla.openjsf.org/).

Sources: [CONTRIBUTING.md:6-8](CONTRIBUTING.md#L6-L8), [CONTRIBUTING.md:27-29](CONTRIBUTING.md#L27-L29), [README.md:58-59](README.md#L58-L59)

### Filing Issues
You should categorize issues according to the following guidelines before submission:
- **Bug Reports**: Documentation of unexpected behavior.
- **Rule Proposals**: Requests for new core rules.
- **Rule Changes**: Proposed modifications to existing rules.
- **General Changes**: Requests for CLI or core improvements.

Security vulnerabilities must be reported via the [GitHub advisory form](https://github.com/eslint/eslint/security/advisories/new) rather than public issues.

Sources: [CONTRIBUTING.md:16-25](CONTRIBUTING.md#L16-L25), [README.md:61-67](README.md#L61-L67)

## Development Workflow

The project uses a `Makefile.js` (based on ShellJS) to manage build and test tasks. Standard `npm` scripts wrap these tasks for common developer operations.

### Essential Commands
You should use these commands during local development:

```bash
npm test                 # Runs full suite (rules, mocha, coverage, fuzzer)
npm run lint             # Lints JS, Markdown, and configuration files
npm run lint:fix         # Automatically fixes linting issues
npm run fmt              # Formats code using Prettier
npm run test:cli <file>  # Runs mocha against a specific test file
```

Sources: [AGENTS.md:26-35](AGENTS.md#L26-L35), [package.json:57-65](package.json#L57-L65)

### Build and Test Flow
The following diagram illustrates the typical validation flow for a code contribution:

```mermaid
flowchart TD
    Start[Modify Code] --> Lint[npm run lint]
    Lint --> Fmt[npm run fmt]
    Fmt --> UnitTests[npm run test:cli]
    UnitTests --> FullSuite[npm test]
    FullSuite --> Coverage{Coverage Gates?}
    Coverage -- No --> Fail[Build Fails]
    Coverage -- Yes --> Pass[Ready for PR]

    subgraph Gates [Coverage Requirements]
    direction TB
    G1[99% Statements/Lines]
    G2[98% Branches]
    end
```

ESLint enforces strict coverage gates. A change that lowers coverage below these thresholds fails the build even if all tests pass.

Sources: [AGENTS.md:37-43](AGENTS.md#L37-L43), [Makefile.js:460-475](Makefile.js#L460-L475)

## Architectural Constraints

Contributors must respect the strict layering of the ESLint codebase. Each layer is forbidden from performing actions reserved for the layers below it.

### Layer Hierarchy

```mermaid
graph TD
    BIN[bin/eslint.js - Entry Point] --> CLI[lib/cli.js - I/O & Exit Codes]
    CLI --> ESL[lib/eslint/eslint.js - FS & Config Loading]
    ESL --> LIN[lib/linter/linter.js - Pure Logic & AST Traversal]
    LIN --> RUL[lib/rules/*.js - AST Inspection]

    style LIN fill:#f9f,stroke:#333,stroke-width:2px
    style RUL fill:#f9f,stroke:#333,stroke-width:2px
```

*  **`lib/linter/`**: Must remain pure and synchronous. No file I/O, no console access, and no Node-specific APIs are permitted.
*  **`lib/eslint/`**: Owns all file system access and plugin loading but must not print to the console.
*  **`lib/cli.js`**: The only location permitted to read `argv`, write to the console, or set exit codes.

Sources: [AGENTS.md:52-78](AGENTS.md#L52-L78)

## Rule Contribution Requirements

Every new rule requires three distinct files:
1.  **Source**: `lib/rules/<name>.js`
2.  **Test**: `tests/lib/rules/<name>.js`
3.  **Documentation**: `docs/src/rules/<name>.md`

New rules must be registered in the `LazyLoadingRuleMap` within `lib/rules/index.js`. The rule source must export a `meta` object (containing type, docs, schema, and messages) and a `create` method that returns AST visitor methods.

Sources: [AGENTS.md:82-95](AGENTS.md#L82-L95), [Makefile.js:636-655](Makefile.js#L636-L655)

## Summary

Contributing to ESLint requires adherence to specific technical and procedural standards. Contributors must ensure high test coverage, respect architectural boundaries between pure logic and I/O, and provide transparent disclosures when utilizing AI assistance. These guidelines ensure the project remains maintainable, performant, and legally compliant.

Sources: [README.md:118-124](README.md#L118-L124), [AGENTS.md:123-131](AGENTS.md#L123-L131)

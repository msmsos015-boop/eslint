---
title: "Setup and Installation"
wiki_page_id: "setup"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [package.json](package.json)
- [README.md](README.md)
- [AGENTS.md](AGENTS.md)
- [Makefile.js](Makefile.js)
- [packages/eslint-config-eslint/README.md](packages/eslint-config-eslint/README.md)
</details>

# Setup and Installation

ESLint is a pluggable pattern checker for JavaScript that identifies and reports on patterns in ECMAScript/JavaScript code. This page describes the prerequisites, installation methods, and initial project setup required to use ESLint.

Sources: [README.md:16-20](README.md#L16-L20), [package.json:5](package.json#L5)

## Prerequisites

You must meet specific environment requirements before installing ESLint.

*  **Node.js**: Requires versions `^20.19.0`, `^22.13.0`, or `>=24`.
*  **Build Requirements**: Node.js must include SSL and ICU support. Official Node.js distributions include these by default.
*  **TypeScript**: If you use ESLint's TypeScript type definitions, you must use TypeScript 5.3 or later.

Sources: [README.md:27-31](README.md#L27-L31), [package.json:200-202](package.json#L200-L202)

## Core Installation

You can install ESLint using various package managers. The project supports `npm`, `pnpm`, `yarn`, and `bun`.

### Automated Setup
The recommended way to start a new configuration is using the initialization command:

```shell
npm init @eslint/config@latest
```

Sources: [README.md:35-37](README.md#L35-L37)

### Manual Installation
If you prefer manual setup, install ESLint as a development dependency:

```shell
npm install eslint --save-dev
# or
pnpm add eslint -D
```

Sources: [packages/eslint-config-eslint/README.md:32-38](packages/eslint-config-eslint/README.md#L32-L38)

### pnpm Specific Configuration
When using `pnpm`, you should create or modify a `.npmrc` file to ensure compatibility:

```text
auto-install-peers=true
node-linker=hoisted
```

Sources: [README.md:46-52](README.md#L46-L52)

## Project Architecture and Commands

The project uses a layered architecture and provides various development commands for testing and linting the tool itself.

```mermaid
flowchart TD
    CLI[bin/eslint.js] --> CLILogic[lib/cli.js]
    CLILogic --> ESLintClass[lib/eslint/eslint.js]
    ESLintClass --> LinterClass[lib/linter/linter.js]
    LinterClass --> Rules[lib/rules/*.js]
    
    subgraph Layers
        CLILogic
        ESLintClass
        LinterClass
        Rules
    end
```

The diagram above shows the synchronous execution flow of ESLint from the CLI entry point down to individual rule execution. Sources: [AGENTS.md:46-54](AGENTS.md#L46-L54)

### Development Commands
ESLint uses a `Makefile.js` (based on `shelljs`) to manage tasks. You can run these via `npm scripts`.

| Command | Action |
| :--- | :--- |
| `npm test` | Runs the full suite: rule checks, mocha tests, fuzzer, and license check. |
| `npm run lint` | Validates JS files, documentation, and rule types. |
| `npm run fmt` | Formats the codebase using Prettier. |
| `npm run test:performance` | Measures linting speed using `hyperfine`. |

Sources: [AGENTS.md:21-30](AGENTS.md#L21-L30), [package.json:50-100](package.json#L50-L100), [Makefile.js:370](Makefile.js#L370)

## Initial Configuration

ESLint requires an `eslint.config.js` file in the project root to apply rules.

```javascript
import { defineConfig } from "eslint/config";

export default defineConfig([
    {
        files: ["**/*.js"],
        rules: {
            "prefer-const": "warn",
            "no-constant-binary-expression": "error",
        },
    },
]);
```

Sources: [README.md:58-69](README.md#L58-L69)

### Rule Severity Levels
| Level | Value | Description |
| :--- | :--- | :--- |
| `"off"` | `0` | Disables the rule entirely. |
| `"warn"` | `1` | Enables the rule as a warning (does not affect exit code). |
| `"error"` | `2` | Enables the rule as an error (triggering a non-zero exit code). |

Sources: [README.md:73-77](README.md#L73-L77)

## Development Environment Setup

If you are contributing to the ESLint repository, additional tools are required for testing.

1.  **Mocha**: Used for unit tests. Default timeout is 10,000ms.
2.  **Hyperfine**: Required for performance testing. You must install `hyperfine` version `1.13.0` or later separately on your system.
3.  **Cypress**: Used for browser-based unit tests.

Sources: [Makefile.js:84](Makefile.js#L84), [Makefile.js:655-680](Makefile.js#L655-L680), [AGENTS.md:21-30](AGENTS.md#L21-L30)

### Performance Test Setup Flow
The following sequence describes how the system prepares for performance benchmarking.

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant MF as Makefile.js
    participant HP as Hyperfine
    participant Git as GitHub
    
    Dev->>MF: npm run test:performance
    MF->>HP: checkHyperfineInstallation()
    MF->>Git: downloadMultifilesTestTarget (eslint v1.10.3)
    MF->>MF: createConfigForPerformanceTest()
    MF->>HP: runPerformanceTest()
    HP-->>Dev: Performance results
```

Sources: [Makefile.js:747-770](Makefile.js#L747-L770)

## Conclusion

Setting up ESLint involves installing the package, satisfying Node.js version requirements, and creating a flat configuration file. For contributors, the project environment relies on a structured layering system and a dedicated `Makefile.js` for executing comprehensive test suites across different environments.

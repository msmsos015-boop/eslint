---
title: "Monorepo Packages and Presets"
wiki_page_id: "packages"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [package.json](package.json)
- [AGENTS.md](AGENTS.md)
- [Makefile.js](Makefile.js)
- [packages/eslint-config-eslint/README.md](packages/eslint-config-eslint/README.md)
- [README.md](README.md)
</details>

# Monorepo Packages and Presets

ESLint manages its ecosystem using a monorepo architecture defined in the root configuration. This structure separates the core linting engine from specialized packages and shared configuration presets, allowing for independent versioning and publication of modular components.

The project utilizes npm workspaces to manage these sub-packages, which are located within the `packages/` directory. These packages include official configurations and internal tools used by the project maintainers.

Sources: [package.json:118](package.json#L118), [AGENTS.md:52-54](AGENTS.md#L52-L54), [README.md:215-218](README.md#L215-L218)

## Monorepo Architecture

The ESLint repository uses a layered architecture where the root directory handles the core engine and CLI, while the `packages/` directory contains auxiliary modules. The root `package.json` identifies all directories under `packages/` as part of the workspace.

Sources: [package.json:117-119](package.json#L117-L119), [AGENTS.md:52-60](AGENTS.md#L52-L60)

### Package Categories
| Package Name | Purpose | Publication Name |
| :--- | :--- | :--- |
| `packages/js` | Contains core JavaScript configurations (`recommended`, `all`). | `@eslint/js` |
| `packages/eslint-config-eslint` | Shared internal configuration used to lint the ESLint codebase. | `eslint-config-eslint` |

Sources: [AGENTS.md:105-107](AGENTS.md#L105-L107), [packages/eslint-config-eslint/README.md:1-5](packages/eslint-config-eslint/README.md#L1-L5)

### Workspace Relationship
The diagram below illustrates the relationship between the core library and the managed packages.

```mermaid
flowchart TD
    Root[Root Workspace] --> Core[lib/ - Core Engine]
    Root --> Packages[packages/ - Sub-packages]
    Packages --> JS[@eslint/js]
    Packages --> Config[eslint-config-eslint]
    Core -- Generates Configs --> JS
    Config -- Lints --> Root
```

The core library generates derived files for sub-packages. Specifically, editing files in `lib/rules/` triggers the regeneration of configuration files within `packages/js/src/configs/`.

Sources: [AGENTS.md:38-40](AGENTS.md#L38-L40), [Makefile.js:683-690](Makefile.js#L683-L690)

## The @eslint/js Package

The `packages/js` directory houses the `@eslint/js` package. This package is responsible for providing the two primary built-in configurations used by most ESLint users: `recommended` and `all`.

Sources: [AGENTS.md:105-106](AGENTS.md#L105-L106)

### Configuration Generation
Configurations in this package are not edited manually. The build system automatically generates them based on the metadata defined in core rules. The `recommended` config specifically includes rules where the `meta.docs.recommended` property is set to `true`.

The build process validates parity between the core rules directory and the contents of `packages/js/src/configs/eslint-recommended.js`. If a rule is marked as recommended in its source but missing from the package config, the validation task fails.

Sources: [AGENTS.md:38-40](AGENTS.md#L38-L40), [Makefile.js:683-695](Makefile.js#L683-L695)

## The eslint-config-eslint Preset

The `eslint-config-eslint` package provides the specific linting rules and environments used by the ESLint Technical Steering Committee (TSC) to maintain the project itself. It includes several presets tailored for different file types and execution environments.

Sources: [packages/eslint-config-eslint/README.md:15-18](packages/eslint-config-eslint/README.md#L15-L18), [AGENTS.md:106-107](AGENTS.md#L106-L107)

### Available Presets
The package exports multiple configuration entries to handle various project requirements:

*  **Default (ESM):** Designed for projects using `"type": "module"`. It targets `.js` files for ESM and `.cjs` for CommonJS.
*  **CJS:** A dedicated entry point for pure CommonJS projects.
*  **Base:** A core configuration for scripts that do not run in Node.js (e.g., browser-based scripts).
*  **Formatting:** An optional addition that enables style-related linting rules.

Sources: [packages/eslint-config-eslint/README.md:54-94](packages/eslint-config-eslint/README.md#L54-L94)

### Preset Usage Flow
The following sequence demonstrates how a developer applies these presets within the monorepo or an external project.

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Config as eslint.config.js
    participant Preset as eslint-config-eslint
    Dev->>Config: Import defineConfig
    Dev->>Config: Import eslintConfigESLint
    Config->>Preset: Request "base" or "cjs"
    Preset-->>Config: Return Rule Objects
    Config->>Dev: Apply rules to files
```

Sources: [packages/eslint-config-eslint/README.md:60-90](packages/eslint-config-eslint/README.md#L60-L90)

## Package Maintenance and Scripts

The project uses `Makefile.js` (powered by ShellJS) to manage lifecycle tasks across the monorepo. This includes linting the sub-packages and ensuring rule consistency.

Sources: [Makefile.js:31-35](Makefile.js#L31-L35), [AGENTS.md:36-37](AGENTS.md#L36-L37)

### Key Build and Validation Tasks
The build system performs several checks on workspace packages:
1.  **Parity Checks:** Ensures rules in `lib/rules/` match those exported by `@eslint/js`.
2.  **Internal Linting:** Uses `eslint-config-eslint` to validate all code in the repository, including other packages.
3.  **Documentation Sync:** Updates links and rule indexes that are consumed by the documentation site and packages.

Sources: [Makefile.js:632-640](Makefile.js#L632-L640), [Makefile.js:683-700](Makefile.js#L683-L700), [AGENTS.md:38-41](AGENTS.md#L38-L41)

### Maintenance Commands
| Command | Action |
| :--- | :--- |
| `npm run lint` | Lints everything, including package configs and rule types. |
| `npm test` | Runs the full suite including rule-file checks and license validation. |
| `lint-staged` | Regenerates `packages/js/src/configs/*.js` when rules are modified. |

Sources: [AGENTS.md:20-30](AGENTS.md#L20-L30), [package.json:61-75](package.json#L61-L75)

## Summary

The ESLint monorepo structure enables the project to provide modular, versioned packages like `@eslint/js` while maintaining strict internal standards through `eslint-config-eslint`. Build automation ensures that rule changes in the core engine are immediately reflected in the distributed configuration packages, maintaining a single source of truth for rule metadata.

---
title: "Command Line Interface Usage"
wiki_page_id: "cli-usage"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [lib/cli.js](lib/cli.js)
- [lib/options.js](lib/options.js)
- [lib/shared/translate-cli-options.js](lib/shared/translate-cli-options.js)
- [README.md](README.md)
- [AGENTS.md](AGENTS.md)
- [tests/lib/cli.js](tests/lib/cli.js)
</details>

# Command Line Interface Usage

The ESLint Command Line Interface (CLI) is the primary entry point for running ESLint to identify and report patterns in JavaScript code. It parses user arguments, translates them into internal configuration objects, and manages the lifecycle of the linting process.

Sources: [README.md:27-31](README.md#L27-L31), [lib/cli.js:1-10](lib/cli.js#L1-L10)

## CLI Architecture and Execution Flow

The CLI operates through a strict layered architecture where `bin/eslint.js` invokes `lib/cli.js`. The CLI component is the only part of the system that reads `process.argv`, writes directly to the console, and determines the final process exit code.

Sources: [AGENTS.md:58-65](AGENTS.md#L58-L65), [lib/cli.js:141-160](lib/cli.js#L141-L160)

### Execution Logic

The `cli.execute()` function manages the high-level workflow of a terminal command. It follows a sequence of parsing, validation, engine initialization, and result output.

```mermaid
flowchart TD
    Start[User Command] --> Parse[Parse ARGS with Optionator]
    Parse --> Validate[Validate Options & Concurrency]
    Validate --> CheckFlags{Misc Flags?}
    CheckFlags -- --help / --version --> Info[Print Info & Exit 0]
    CheckFlags -- --print-config --> Config[Print File Config & Exit 0]
    CheckFlags -- Default --> Engine[Initialize ESLint Engine]
    Engine --> Source{Stdin or Files?}
    Source -- Stdin --> LintText[lintText]
    Source -- Files --> LintFiles[lintFiles]
    LintText --> Fix{--fix?}
    LintFiles --> Fix
    Fix -- Yes --> OutputFix[outputFixes to Disk]
    Fix -- No --> PostProcess[Process Suppressions]
    OutputFix --> PostProcess
    PostProcess --> Format[Format Results]
    Format --> Exit[Return Exit Code]
```

The diagram shows the standard execution path from command input to result formatting.
Sources: [lib/cli.js:141-360](lib/cli.js#L141-L360)

## Configuration Options

ESLint uses the `optionator` library to define and parse command line flags. Options are categorized into configuration, rule management, fixing, and output control.

### Basic Configuration
These options control how ESLint finds and interprets your project files.

| Option | Alias | Type | Description |
| :--- | :--- | :--- | :--- |
| `--config` | `-c` | String | Path to a specific configuration file. |
| `--config-lookup` | N/A | Boolean | Enables or disables searching for `eslint.config.*`. |
| `--ext` | N/A | [String] | Specifies additional file extensions to lint. |
| `--parser` | N/A | String | Specifies the parser to be used (e.g., Espree). |

Sources: [lib/options.js:80-120](lib/options.js#L80-L120)

### Fixing and Rules
The CLI allows users to automatically resolve issues or override rule severities.

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `--fix` | Boolean | `false` | Automatically fix problems and write to disk. |
| `--fix-dry-run` | Boolean | `false` | Fix problems without saving changes. |
| `--fix-type` | Array | N/A | Filter fixes by type (problem, suggestion, etc.). |
| `--rule` | Object | N/A | Override specific rule configurations. |

Sources: [lib/options.js:134-155](lib/options.js#L134-L155), [lib/cli.js:195-210](lib/cli.js#L195-L210)

## Exit Codes

The CLI returns specific numeric codes to indicate the outcome of the linting operation. This enables integration with CI/CD pipelines.

| Code | Meaning | Condition |
| :--- | :--- | :--- |
| `0` | Success | Linting passed with no errors, or only warnings below `--max-warnings`. |
| `1` | Linting Error | One or more rules with "error" severity were triggered. |
| `2` | Fatal Error | A crash occurred, an invalid option was used, or a parsing error was fatal. |

Sources: [lib/cli.js:141-155](lib/cli.js#L141-L155), [README.md:73-77](README.md#L73-L77)

## Input Handling (Files vs. Stdin)

ESLint can process files directly from the filesystem or code piped through standard input.

### Piped Code
Use the `--stdin` flag to lint code provided via pipes. When using Stdin, you should provide a `--stdin-filename` to ensure the correct configuration is applied based on file location.

```bash
cat file.js | npx eslint --stdin --stdin-filename virtual.js
```

Sources: [lib/options.js:180-190](lib/options.js#L180-L190), [lib/cli.js:330-340](lib/cli.js#L330-L340)

### File Patterns
ESLint accepts positional arguments for files or glob patterns. If the `--pass-on-no-patterns` flag is set, ESLint exits with code `0` even if no files match the provided patterns.

Sources: [lib/options.js:296-301](lib/options.js#L296-L301), [tests/lib/cli.js:460-475](tests/lib/cli.js#L460-L475)

## Output and Formatting

The CLI provides several ways to view and save linting results.

### Formatters
The `--format` (or `-f`) option specifies the output style. Common built-in formatters include `stylish` (default), `json`, and `html`. You can also provide a path to a custom formatter file.

Sources: [lib/options.js:218-223](lib/options.js#L218-L223), [lib/cli.js:93-110](lib/cli.js#L93-L110)

### Saving Results
Use the `--output-file` (or `-o`) option to write results to a specific file path instead of printing to the console. The CLI automatically creates any missing directories in the path.

Sources: [lib/options.js:212-217](lib/options.js#L212-L217), [lib/cli.js:115-135](lib/cli.js#L115-L135)

## Suppression Management

ESLint supports a suppressions system to manage violations without using inline comments.

- `--suppress-all`: Suppresses all current violations in the project.
- `--suppress-rule`: Suppresses specific rules across the codebase.
- `--prune-suppressions`: Removes entries from the suppressions file that no longer occur in the code.

Sources: [lib/options.js:255-275](lib/options.js#L255-L275), [lib/cli.js:345-380](lib/cli.js#L345-L380)

## Summary

The ESLint CLI provides a robust interface for both manual development and automated linting. By leveraging `optionator` for argument handling and the `ESLint` class for core logic, it maintains a separation between environment-specific I/O and pure linting logic. Developers can use it to fix code automatically, manage complex configuration overrides, and integrate with external tools via standard exit codes and multiple output formats.

Sources: [AGENTS.md:58-65](AGENTS.md#L58-L65), [lib/cli.js:435-465](lib/cli.js#L435-L465)

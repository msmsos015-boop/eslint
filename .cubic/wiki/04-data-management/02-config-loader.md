---
title: "Configuration Loading and Resolution"
wiki_page_id: "config-loader"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [lib/config/config-loader.js](lib/config/config-loader.js)
- [lib/config/default-config.js](lib/config/default-config.js)
- [tests/lib/config/config-loader.js](tests/lib/config/config-loader.js)
- [lib/options.js](lib/options.js)
- [AGENTS.md](AGENTS.md)
</details>

# Configuration Loading and Resolution

The configuration loading and resolution system manages how ESLint finds, loads, and normalizes settings for linting operations. It implements the "flat config" architecture, which uses `eslint.config.js` (or supported variations) to define rules, language options, and plugin settings. This system ensures that every file being linted is associated with a validated configuration array derived from both user-defined files and internal defaults.

Sources: [AGENTS.md:43-44](AGENTS.md#L43-L44), [lib/config/config-loader.js](lib/config/config-loader.js)

## Configuration Loading Architecture

The configuration loading process centers on the `ConfigLoader` class. This component locates configuration files on the file system and transforms them into an internal `FlatConfigArray` format. The system supports various configuration file formats, primarily `eslint.config.js`, `eslint.config.mjs`, and `eslint.config.cjs`.

### Key Components of ConfigLoader

The `ConfigLoader` identifies the correct configuration file for a given directory or file path. It provides methods to calculate and cache configuration arrays to optimize performance when linting multiple files in the same project structure.

| Method | Description |
| :--- | :--- |
| `findConfigFileForPath(path)` | Searches for the appropriate `eslint.config.*` file starting from the given path. |
| `loadConfigArrayForFile(path)` | Loads and calculates the configuration array specific to a file. |
| `calculateConfigArray(configPath)` | Performs the logic of reading the file and merging it with base values. |

Sources: [tests/lib/config/config-loader.js:33-40](tests/lib/config/config-loader.js#L33-L40), [tests/lib/config/config-loader.js:122-130](tests/lib/config/config-loader.js#L122-L130), [AGENTS.md:43-44](AGENTS.md#L43-L44)

### Configuration Loading Flow

The following diagram illustrates the sequence for resolving a configuration array for a target file.

```mermaid
flowchart TD
    Start[Request Config for File] --> FindConfig[Locate eslint.config.js]
    FindConfig --> CheckCache{Is Config Cached?}
    CheckCache -- Yes --> ReturnCache[Return Cached ConfigArray]
    CheckCache -- No --> ReadFile[Read Config File Content]
    ReadFile --> Normalize[Normalize and Validate Config]
    Normalize --> ApplyDefaults[Merge with Default Config]
    ApplyDefaults --> CacheResult[Store in ConfigLoader Cache]
    CacheResult --> ReturnFinal[Return ConfigArray]
</mermaid>
```

The `ConfigLoader` ensures that `locateConfigFileToUse` is called efficiently. For multiple files in the same directory, it only performs the lookup and calculation once.

Sources: [tests/lib/config/config-loader.js:46-55](tests/lib/config/config-loader.js#L46-L55), [tests/lib/config/config-loader.js:132-140](tests/lib/config/config-loader.js#L132-L140)

## Default Configuration and Normalization

ESLint provides a base configuration that serves as the foundation for all resolved settings. The `default-config.js` file supplies base values that are merged with user configurations.

### Base Values
The default configuration establishes the starting point for:
*  Standard language options.
*  Default rule severities.
*  Internal plugin registrations.

Sources: [lib/config/default-config.js](lib/config/default-config.js), [AGENTS.md:44](AGENTS.md#L44)

### Validation and Schema
The `flat-config-schema.js` and `flat-config-array.js` modules (referenced by the loader) normalize the input. If a configuration file contains invalid structures, such as a null config at a user-defined index or a non-object config, the system throws a descriptive error.

Sources: [tests/lib/config/config-loader.js:216-224](tests/lib/config/config-loader.js#L216-L224), [tests/lib/config/config-loader.js:241-248](tests/lib/config/config-loader.js#L241-L248), [AGENTS.md:43-44](AGENTS.md#L43-L44)

## Command Line Configuration Options

Users can influence the configuration resolution process through CLI arguments. These options allow for overriding file-based configurations or providing supplementary settings.

| CLI Option | Alias | Type | Description |
| :--- | :--- | :--- | :--- |
| `--config` | `-c` | `path::String` | Specifies a specific configuration file, bypassing lookup. |
| `--config-lookup` | N/A | `Boolean` | Enables or disables the automatic search for `eslint.config.*`. |
| `--global` | N/A | `[String]` | Defines global variables to be added to the config. |
| `--parser` | N/A | `String` | Specifies a custom parser for the linting run. |
| `--rule` | N/A | `Object` | Overrides specific rules from the CLI. |

Sources: [lib/options.js:106-118](lib/options.js#L106-L118), [lib/options.js:132-144](lib/options.js#L132-L144)

## Caching and Performance

To maintain high performance, the `ConfigLoader` implements an internal caching mechanism. This prevents redundant file system access and re-calculation of the configuration array when processing hundreds of files in a single execution.

*  **Lookup Caching**: The result of finding a config file for a directory is cached.
*  **Instance Caching**: The calculated `FlatConfigArray` instance is stored.
*  **Race Condition Prevention**: The system throws an error if `getCachedConfigArrayForFile` is called before the asynchronous calculation of the array is complete.

Sources: [tests/lib/config/config-loader.js:33-40](tests/lib/config/config-loader.js#L33-L40), [tests/lib/config/config-loader.js:268-275](tests/lib/config/config-loader.js#L268-L275)

## Conclusion

The configuration loading system provides a robust and efficient way to resolve settings in ESLint. By separating the discovery of files (via `ConfigLoader`) from the normalization of settings (via `FlatConfigArray`) and providing clear CLI overrides, the system allows for flexible project-wide and file-specific linting configurations.

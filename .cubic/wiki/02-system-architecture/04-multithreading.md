---
title: "Multithreaded Linting Workers"
wiki_page_id: "multithreading"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [lib/eslint/worker.js](lib/eslint/worker.js)
- [lib/eslint/eslint-helpers.js](lib/eslint/eslint-helpers.js)
- [lib/linter/timing.js](lib/linter/timing.js)
- [AGENTS.md](AGENTS.md)
- [Makefile.js](Makefile.js)
</details>

# Multithreaded Linting Workers

Multithreaded Linting Workers enable ESLint to parallelize the linting process across multiple CPU cores. This system uses Node.js `worker_threads` to execute computation-intensive linting tasks in parallel, significantly reducing the total time required to analyze large codebases.

Each worker thread operates as an independent instance of the ESLint engine, processing a subset of files provided by the main thread. The workers handle config loading, file reading, and rule execution, while a shared counter ensures no two workers process the same file. Sources: [lib/eslint/worker.js:10-25](lib/eslint/worker.js#L10-L25), [AGENTS.md:50-55](AGENTS.md#L50-L55)

## Worker Architecture

The worker architecture relies on a shared state communication model between the main thread and background workers. The main thread initializes workers with `workerData` containing options and a shared buffer for synchronization. Sources: [lib/eslint/worker.js:46-52](lib/eslint/worker.js#L46-L52)

### Worker Initialization and Data Flow

When a worker starts, it performs several setup steps before entering the linting loop:
1.  **Dependency Loading**: The worker tracks time taken to load required modules.
2.  **Options Processing**: It loads and processes ESLint options, either from raw data or an options module URL.
3.  **Service Setup**: It initializes internal services like the `Linter`, `WarningService`, and `ConfigLoader`.
4.  **Display Suppression**: It disables performance timing displays to prevent console clutter from parallel threads.

Sources: [lib/eslint/worker.js:56-90](lib/eslint/worker.js#L56-L90), [lib/linter/timing.js:141-145](lib/linter/timing.js#L141-L145)

The following sequence diagram illustrates the lifecycle of a linting worker:

```mermaid
sequenceDiagram
    participant Main as "Main Thread"
    participant Worker as "Worker Thread"
    participant FS as "File System"

    Main->>Worker: Spawn with WorkerData (options, filePaths, SharedArrayBuffer)
    activate Worker
    Note over Worker: Load Dependencies
    Worker->>Worker: processOptions(eslintOptions)
    Worker->>Worker: Initialize Linter & ConfigLoader
    
    loop For each file until end
        Worker->>Main: Atomics.add(filePathIndexArray, 0, 1)
        Main-->>Worker: Return next index
        Worker->>FS: loadConfigArrayForFile(filePath)
        Worker->>FS: readFile & lintFile
        Worker->>Worker: Store IndexedLintResult
    end

    Worker->>Main: postMessage(WorkerLintResults + timings)
    deactivate Worker
```

The diagram shows how workers pull work from the shared file list and report results back to the main thread. Sources: [lib/eslint/worker.js:98-146](lib/eslint/worker.js#L98-L146)

## Synchronization and File Processing

Synchronization between workers is managed using a `Uint32Array` backed by a `SharedArrayBuffer`. This array acts as a global index for the `filePaths` array. Sources: [lib/eslint/worker.js:46-52](lib/eslint/worker.js#L46-L52)

### The Linting Loop

Workers execute a continuous loop until all files are processed:
1.  **Atomic Fetch**: The worker uses `Atomics.add` to increment the file index and claim a unique file path.
2.  **Config Resolution**: It loads the specific configuration array applicable to the current file.
3.  **Execution**: It calls `lintFile` to read the content and run the linter rules.
4.  **Duration Tracking**: The worker measures "net linting duration," which excludes I/O and config loading to isolate parallelizable computation time.

Sources: [lib/eslint/worker.js:102-140](lib/eslint/worker.js#L102-L140)

### Worker Data Structure

The `workerData` object contains the following fields required for operation:

| Property | Type | Description |
| :--- | :--- | :--- |
| `eslintOptionsOrURL` | `ESLintOptions \| string` | Raw options or a URL to a module that exports options. |
| `filePathIndexArray` | `Uint32Array<SharedArrayBuffer>` | Shared atomic counter for the current file index. |
| `filePaths` | `string[]` | Complete list of all file paths to be linted. |

Sources: [lib/eslint/worker.js:46-52](lib/eslint/worker.js#L46-L52)

## Performance Tracking and Timings

Workers collect performance data for individual rules during execution. Since multiple threads run simultaneously, the worker-level `timing` module is configured to collect data without printing it. Sources: [lib/linter/timing.js:132-145](lib/linter/timing.js#L132-L145)

### Data Aggregation

At the end of the linting process, the worker sends its results and accumulated timing data back to the main thread via `parentPort.postMessage`. The main thread is then responsible for merging these timings to provide a global view of rule performance. Sources: [lib/eslint/worker.js:151-163](lib/eslint/worker.js#L151-L163), [lib/linter/timing.js:123-130](lib/linter/timing.js#L123-L130)

```mermaid
flowchart TD
    W_Start[Worker Start] --> W_Setup[Initialize Internal Services]
    W_Setup --> W_Loop{Get Next File Index}
    W_Loop -- Index Valid --> W_Lint[Lint File & Record Stats]
    W_Lint --> W_Loop
    W_Loop -- Index Invalid --> W_Finalize[Calculate Net Duration]
    W_Finalize --> W_Send[Send Results & Timings to Main]
    W_Send --> W_End[Worker Exit]
```

The flowchart describes the terminal condition and data reporting of the worker thread. Sources: [lib/eslint/worker.js:98-163](lib/eslint/worker.js#L98-L163)

## Conclusion

Multithreaded Linting Workers leverage atomic operations and shared buffers to distribute the ESLint workload efficiently. By isolating computation-intensive linting tasks into background threads and tracking net linting duration, the system maximizes CPU utilization while maintaining the integrity of configuration and result reporting. Sources: [lib/eslint/worker.js:146-155](lib/eslint/worker.js#L146-L155)

# Language Detection and Server Mapping

<cite>
**Referenced Files in This Document**   
- [language.go](file://internal/lsp/language.go)
- [config.go](file://internal/config/config.go)
- [lsp.go](file://internal/app/lsp.go)
- [watcher.go](file://internal/lsp/watcher/watcher.go)
- [client.go](file://internal/lsp/client.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Language Detection Algorithm](#language-detection-algorithm)
3. [LSP Server Configuration and Mapping](#lsp-server-configuration-and-mapping)
4. [LSP Server Initialization and Auto-Discovery](#lsp-server-initialization-and-auto-discovery)
5. [Configuration Examples for Popular LSP Servers](#configuration-examples-for-popular-lsp-servers)
6. [Fallback Strategies and Error Handling](#fallback-strategies-and-error-handling)
7. [Multi-Language Project Support](#multi-language-project-support)
8. [File System Integration and Workspace Watching](#file-system-integration-and-workspace-watching)
9. [Conclusion](#conclusion)

## Introduction
This document details the language detection and Language Server Protocol (LSP) server mapping system within the Crush application. It explains how programming languages are detected based on file extensions, how detected languages are mapped to configured LSP servers, the initialization and auto-discovery process for LSP executables, and how the system integrates with file system watchers to manage language-specific LSP activation for new files. The system supports multi-language projects and concurrent LSP instances, providing robust IDE-like features across diverse codebases.

## Language Detection Algorithm

The language detection mechanism is implemented in the `DetectLanguageID` function located in `internal/lsp/language.go`. This function determines the programming language of a file based on its file extension extracted from the URI. The algorithm follows a straightforward approach:

1. Extract the file extension from the provided URI using `filepath.Ext(uri)`.
2. Convert the extension to lowercase to ensure case-insensitive matching.
3. Use a switch statement to map the file extension to a corresponding `protocol.LanguageKind` value defined in the LSP protocol.

The function supports a comprehensive list of over 70 programming languages and file types, from common languages like Go (`.go`), Python (`.py`), and Rust (`.rs`) to specialized formats like Dockerfile (`.dockerfile`), LaTeX (`.tex`), and various configuration formats (`.json`, `.yaml`). When a file extension does not match any known type, the function returns an empty `LanguageKind`, indicating an unknown language.

This detection occurs when a file is opened via the `OpenFile` method in the LSP client, where `DetectLanguageID(uri)` is called to determine the appropriate language ID for the `textDocument/didOpen` notification sent to the LSP server.

**Section sources**
- [language.go](file://internal/lsp/language.go#L10-L131)
- [client.go](file://internal/lsp/client.go#L641-L682)

## LSP Server Configuration and Mapping

LSP server configurations are defined in the application's configuration system, primarily through the `LSPConfig` struct in `internal/config/config.go`. This struct contains all necessary parameters to launch and manage an LSP server instance:

- **Command**: The executable name or path to the LSP server binary (e.g., `gopls`, `rust-analyzer`).
- **Args**: Command-line arguments to pass to the LSP server.
- **Env**: Environment variables to set for the LSP server process.
- **Options**: Server-specific configuration options.
- **FileTypes**: An array of file extensions that this LSP server should handle.

The `FileTypes` field is crucial for mapping languages to servers. It explicitly defines which file extensions are associated with a particular LSP server. For example, a TypeScript server configuration would include `js`, `ts`, `jsx`, and `tsx` in its `FileTypes` array. If `FileTypes` is not specified in the configuration, the system applies default file types based on the command name through the `applyDefaultLSPFileTypes` function.

The configuration is stored as a map of named LSP configurations (`LSPs map[string]LSPConfig`), allowing multiple LSP servers to be defined and managed simultaneously. During application initialization, these configurations are processed to create and start corresponding LSP client instances.

```mermaid
classDiagram
class LSPConfig {
+Command string
+Args []string
+Env map[string]string
+Options any
+FileTypes []string
}
class Config {
+LSP LSPs
}
class LSPs {
+Sorted() []LSP
}
Config --> LSPs : "contains"
LSPs --> LSPConfig : "maps to"
```

**Diagram sources **
- [config.go](file://internal/config/config.go#L119-L124)
- [config.go](file://internal/config/config.go#L168-L172)

**Section sources**
- [config.go](file://internal/config/config.go#L118-L125)
- [config.go](file://internal/config/config.go#L168-L188)
- [config.go](file://internal/config/load.go#L364-L373)

## LSP Server Initialization and Auto-Discovery

LSP server initialization is orchestrated by the `App` struct in `internal/app/lsp.go`. The process begins with `initLSPClients`, which iterates through all configured LSP servers and starts them in parallel goroutines via `createAndStartLSPClient`.

The `createAndStartLSPClient` method performs the following steps:
1. Creates a new LSP client using `lsp.NewClient`, which spawns the LSP server process using `exec.CommandContext`.
2. Sets up communication pipes (stdin, stdout, stderr) between the application and the LSP server.
3. Sends an `initialize` request to the server with workspace configuration.
4. Waits for the server to become ready using `WaitForServerReady` with a 30-second timeout.
5. Creates a `WorkspaceWatcher` to monitor file system changes relevant to the server.

Auto-discovery of LSP executables is implicit through the system's PATH environment variable. When only the command name (e.g., `gopls`) is specified in the configuration, the operating system searches for the executable in the directories listed in the PATH. The full environment for the LSP process is constructed by combining the system environment (`os.Environ()`) with any custom environment variables specified in the LSP configuration, resolved through the `ResolvedEnv()` method.

If a server fails to start or initialize, the system logs the error and updates the server state to `StateError`, but continues initializing other servers to ensure partial functionality.

```mermaid
sequenceDiagram
participant App
participant LSPClient
participant Server
participant Watcher
App->>App : initLSPClients()
loop For each LSP config
App->>App : createAndStartLSPClient()
App->>LSPClient : NewClient()
LSPClient->>Server : Start process
LSPClient->>Server : InitializeLSPClient()
Server-->>LSPClient : InitializeResult
LSPClient->>LSPClient : WaitForServerReady()
App->>Watcher : NewWorkspaceWatcher()
App->>App : runWorkspaceWatcher()
end
```

**Diagram sources **
- [lsp.go](file://internal/app/lsp.go#L14-L86)
- [client.go](file://internal/lsp/client.go#L67-L130)

**Section sources**
- [lsp.go](file://internal/app/lsp.go#L14-L86)
- [client.go](file://internal/lsp/client.go#L67-L130)

## Configuration Examples for Popular LSP Servers

The system supports configuration of popular LSP servers through the `lsp` section in the application configuration. Below are examples of how to configure some common servers:

### rust-analyzer Configuration
```json
"lsp": {
  "rust": {
    "command": "rust-analyzer",
    "args": [],
    "filetypes": ["rs", "toml"]
  }
}
```
This configuration launches `rust-analyzer` to handle Rust (`.rs`) and Cargo configuration (`.toml`) files. The server automatically detects project structure through `Cargo.toml` and `Cargo.lock` files.

### tsserver Configuration
```json
"lsp": {
  "typescript": {
    "command": "tsserver",
    "args": [],
    "filetypes": ["js", "ts", "jsx", "tsx", "json"]
  }
}
```
This configuration uses the TypeScript server for JavaScript, TypeScript, and JSON files. The server benefits from preloading key configuration files like `tsconfig.json` and `package.json`.

### pyright Configuration
```json
"lsp": {
  "python": {
    "command": "pyright",
    "args": ["--stdio"],
    "filetypes": ["py"]
  }
}
```
This configuration runs Pyright as the Python language server. The `--stdio` argument ensures it communicates via standard input/output as required by the LSP specification.

These configurations can coexist, allowing the application to manage multiple language servers simultaneously for polyglot projects.

**Section sources**
- [config.go](file://internal/config/config.go#L118-L124)
- [watcher.go](file://internal/lsp/watcher/watcher.go#L208-L329)

## Fallback Strategies and Error Handling

The system implements several fallback strategies and error handling mechanisms to ensure robust operation even when preferred servers are unavailable:

1. **Graceful Initialization Failure**: If an LSP server fails to initialize within the 30-second timeout, the system logs the error but continues operation, setting the server state to `StateError`. This allows other functionality to remain available.

2. **Server Restart on Panic**: The `runWorkspaceWatcher` method uses `log.RecoverPanic` to catch any panics in the message handling loop. When a panic occurs, it triggers `restartLSPClient`, which attempts to recreate and restart the failed LSP client using its original configuration.

3. **Context Cancellation**: Each LSP client and its associated watcher run with a context that can be canceled during application shutdown, ensuring clean termination of all server processes.

4. **Error State Management**: The `updateLSPState` function in `lsp_events.go` maintains the state of each LSP client and publishes state change events, allowing the UI to reflect server status and errors.

When a server cannot be started (e.g., executable not found), the error is logged, and the server remains in an error state. The system does not attempt to automatically substitute alternative servers, as language-specific features require the correct server implementation.

```mermaid
flowchart TD
A[Start LSP Client] --> B{Initialize Success?}
B --> |Yes| C[Set State Ready]
B --> |No| D[Set State Error]
D --> E[Log Error]
E --> F[Continue with other servers]
G[Watcher Panic] --> H[RecoverPanic]
H --> I[restartLSPClient]
I --> A
```

**Diagram sources **
- [lsp.go](file://internal/app/lsp.go#L89-L98)
- [lsp_events.go](file://internal/app/lsp_events.go#L63-L85)

**Section sources**
- [lsp.go](file://internal/app/lsp.go#L101-L128)
- [lsp_events.go](file://internal/app/lsp_events.go#L63-L85)

## Multi-Language Project Support

The architecture inherently supports multi-language projects through concurrent LSP instances. Each configured LSP server runs as an independent process with its own client, message handling loop, and workspace watcher. This design allows:

- **Simultaneous Language Support**: Multiple language servers can be active at the same time, each handling files of their designated types.
- **Isolated Processing**: Errors or crashes in one language server do not affect others.
- **Resource Efficiency**: Servers are only started for languages present in the project based on the configuration.

The `HandlesFile` method in the LSP client determines whether a given file path should be processed by a specific server by checking if the file extension matches any in the server's `fileTypes` list. This ensures that only relevant servers respond to file events.

For projects with complex dependencies (e.g., TypeScript projects with build configurations), the system employs specialized handling. Servers like TypeScript and Java benefit from preloading key configuration files (`tsconfig.json`, `pom.xml`) to establish proper project context before full workspace scanning begins.

**Section sources**
- [client.go](file://internal/lsp/client.go#L359-L368)
- [watcher.go](file://internal/lsp/watcher/watcher.go#L208-L329)

## File System Integration and Workspace Watching

File system integration is managed by the `WorkspaceWatcher` component in `internal/lsp/watcher/watcher.go`. This component provides comprehensive monitoring of the workspace directory and coordinates file events with LSP servers:

1. **Recursive Directory Watching**: The watcher uses `fsnotify` to recursively monitor all directories in the workspace, automatically adding new directories to the watch list when they are created.

2. **Dynamic Registration Handling**: The watcher registers a handler via `lsp.RegisterFileWatchHandler` to receive file watching registrations from LSP servers. This allows servers to express interest in specific file patterns beyond their primary language files.

3. **Event Filtering and Debouncing**: File events are filtered based on server registrations and file type handling. Change events are debounced using a 300ms timer to prevent flooding the server with rapid successive changes.

4. **Smart File Opening**: The system employs different strategies for opening files based on server type. Servers like TypeScript and Java that benefit from preloading have key configuration files opened immediately, while others use on-demand loading.

5. **Exclusion Rules**: Common directories (`.git`, `node_modules`) and file types (binary files, temporary files) are excluded from watching to improve performance and reduce noise.

The watcher translates file system events into appropriate LSP notifications: `textDocument/didOpen` for new files, `textDocument/didChange` for modifications (when the file is already open), and `workspace/didChangeWatchedFiles` for other changes.

```mermaid
flowchart TD
A[File System Event] --> B{HandlesFile?}
B --> |No| C[Ignore]
B --> |Yes| D{isPathWatched?}
D --> |No| C
D --> |Yes| E{Operation Type}
E --> |Create| F[Add to watcher]
E --> |Write| G[debounceHandleFileEvent]
E --> |Remove| H[handleFileEvent]
E --> |Rename| I[Delete then Create]
G --> J[handleFileEvent after delay]
H --> K[Notify LSP Server]
J --> K
I --> K
K --> L[Clear diagnostics or send notification]
```

**Diagram sources **
- [watcher.go](file://internal/lsp/watcher/watcher.go#L332-L471)
- [watcher.go](file://internal/lsp/watcher/watcher.go#L647-L663)

**Section sources**
- [watcher.go](file://internal/lsp/watcher/watcher.go#L332-L471)
- [watcher.go](file://internal/lsp/watcher/watcher.go#L647-L663)
- [watcher.go](file://internal/lsp/watcher/watcher.go#L730-L787)

## Conclusion
The language detection and LSP server mapping system in Crush provides a robust foundation for multi-language development support. By combining file extension-based language detection with flexible LSP server configuration, the system can automatically activate appropriate language servers for different file types within a project. The architecture supports concurrent server instances, intelligent workspace watching, and resilient error handling, enabling rich IDE features across diverse codebases. The configuration-driven approach allows users to customize server mappings and arguments, while the fallback mechanisms ensure continued operation even when individual language servers encounter issues.
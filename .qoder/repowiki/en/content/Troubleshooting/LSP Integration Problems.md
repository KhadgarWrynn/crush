# LSP Integration Problems

<cite>
**Referenced Files in This Document**   
- [lsp.go](file://internal/app/lsp.go)
- [client.go](file://internal/lsp/client.go)
- [transport.go](file://internal/lsp/transport.go)
- [watcher.go](file://internal/lsp/watcher/watcher.go)
- [protocol.go](file://internal/lsp/protocol.go)
- [handlers.go](file://internal/lsp/handlers.go)
- [config.go](file://internal/config/config.go)
- [crush.json](file://crush.json)
- [README.md](file://README.md)
- [ulimit_linux.go](file://internal/lsp/watcher/ulimit_linux.go)
- [ulimit_darwin.go](file://internal/lsp/watcher/ulimit_darwin.go)
- [ulimit_windows.go](file://internal/lsp/watcher/ulimit_windows.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [LSP Server Startup and Connection Issues](#lsp-server-startup-and-connection-issues)
3. [Verifying LSP Server Installation and PATH Accessibility](#verifying-lsp-server-installation-and-path-accessibility)
4. [Diagnosing Missing Diagnostics, Code Completion, and Hover Issues](#diagnosing-missing-diagnostics-code-completion-and-hover-issues)
5. [File Watching Limitations and ulimit Constraints](#file-watching-limitations-and-ulimit-constraints)
6. [Interpreting LSP Trace Logs and JSON-RPC Message Flows](#interpreting-lsp-trace-logs-and-json-rpc-message-flows)
7. [Handling Common LSP Errors](#handling-common-lsp-errors)
8. [Configuring Custom LSP Servers](#configuring-custom-lsp-servers)
9. [Debugging Transport-Level Problems](#debugging-transport-level-problems)

## Introduction
This document provides comprehensive guidance for diagnosing and resolving Language Server Protocol (LSP) integration issues in the Crush application. Crush leverages LSPs to enhance context awareness and improve AI-assisted coding capabilities by integrating with language-specific servers such as `gopls`, `typescript-language-server`, and others. The integration enables features like code completion, diagnostics, hover information, and symbol navigation.

Common LSP integration challenges include server startup failures, connection timeouts, protocol version mismatches, missing diagnostics, broken code completion, and file watching limitations. This guide covers diagnostic procedures, configuration best practices, and troubleshooting strategies for these issues. It also explains how to interpret LSP trace logs, handle common error messages, configure custom LSP servers, and debug transport-level communication problems.

The Crush application manages LSP clients through a structured initialization process, handles JSON-RPC message exchange via stdin/stdout, monitors file system changes using `fsnotify`, and automatically adjusts system limits on different operating systems to prevent file descriptor exhaustion.

**Section sources**
- [README.md](file://README.md#L1-L496)
- [lsp.go](file://internal/app/lsp.go#L1-L130)

## LSP Server Startup and Connection Issues

Language server startup failures and connection timeouts are among the most common LSP integration issues. In Crush, LSP clients are initialized asynchronously during application startup through the `initLSPClients` function in the App struct. Each configured LSP server is started in a separate goroutine via `createAndStartLSPClient`, which handles the complete lifecycle from process creation to workspace initialization.

The initialization process includes creating the LSP process using `exec.CommandContext`, setting up stdin/stdout pipes for JSON-RPC communication, sending the `initialize` request with appropriate parameters, and waiting for the server to become ready. A 30-second timeout is applied during initialization to prevent indefinite blocking. If initialization fails, the client enters an error state and may be automatically restarted if a panic occurs in the message handling loop.

Connection issues can arise from incorrect command paths, missing dependencies, incompatible protocol versions, or network problems (for TCP-based LSPs). Crush uses the `WaitForServerReady` mechanism to verify server readiness by periodically sending lightweight requests such as `workspace/symbol` or `textDocument/documentSymbol` until a successful response is received or the timeout expires.

```mermaid
sequenceDiagram
participant App as Crush App
participant Client as LSP Client
participant Server as LSP Server
App->>Client : createAndStartLSPClient()
Client->>Server : Start process (gopls)
Client->>Server : Send initialize request
Server-->>Client : Return initialize result
Client->>Server : Send initialized notification
loop Poll until ready
Client->>Server : Send workspace/symbol request
alt Server responds
Server-->>Client : Return symbol list
Client->>App : Set state to Ready
break
else Timeout
Client->>App : Set state to Error
end
end
```

**Diagram sources**
- [lsp.go](file://internal/app/lsp.go#L14-L130)
- [client.go](file://internal/lsp/client.go#L67-L247)

**Section sources**
- [lsp.go](file://internal/app/lsp.go#L14-L130)
- [client.go](file://internal/lsp/client.go#L67-L247)

## Verifying LSP Server Installation and PATH Accessibility

Proper verification of LSP server installation and PATH accessibility is critical for successful integration. Crush relies on the operating system's PATH environment variable to locate LSP executables specified in the configuration. The application does not bundle language servers but expects them to be installed and accessible system-wide or within the project environment.

To verify installation, first confirm that the LSP binary exists and is executable. For example, with `gopls` (Go language server), run `which gopls` or `gopls version` in the terminal. The command should return the installation path and version information. If the command is not found, install the server using the appropriate package manager:

- Go: `go install golang.org/x/tools/gopls@latest`
- TypeScript: `npm install -g typescript-language-server`
- Python: `pip install python-lsp-server`
- Rust: `rustup component add rust-analyzer`

Crush reads LSP configurations from `crush.json`, where each server is defined with a command, optional arguments, and environment variables. The configuration supports environment variable expansion, allowing dynamic resolution of paths. For example:

```json
{
  "lsp": {
    "go": {
      "command": "gopls",
      "env": {
        "GOTOOLCHAIN": "go1.24.5"
      }
    }
  }
}
```

The application resolves environment variables using a `ShellVariableResolver` before launching the LSP process, ensuring that commands like `$(which gopls)` are properly expanded. PATH accessibility can be tested by running the exact command specified in the configuration from the same working directory as Crush.

**Section sources**
- [crush.json](file://crush.json#L1-L9)
- [config.go](file://internal/config/config.go#L119-L126)
- [client.go](file://internal/lsp/client.go#L69-L72)

## Diagnosing Missing Diagnostics, Code Completion, and Hover Issues

Missing diagnostics, broken code completion, and incorrect hover information typically stem from incomplete server initialization, improper file handling, or insufficient context loading. Crush addresses these issues through a combination of proactive file opening, server-specific initialization strategies, and workspace monitoring.

The LSP client implementation includes a `WaitForServerReady` function that employs server-type detection to apply specialized initialization sequences. For TypeScript-like servers (`typescript-language-server`, `tsserver`), Crush automatically opens key configuration files such as `tsconfig.json`, `package.json`, and `jsconfig.json` to help the server establish project context. Similarly, Go servers (`gopls`) benefit from having `go.mod` and `go.sum` files opened during initialization.

Code completion and hover functionality depend on the server's ability to parse and analyze source files. The `WorkspaceWatcher` monitors file system changes and notifies the LSP server of file events using `didChangeWatchedFiles`. When a file is opened in the editor, Crush sends a `textDocument/didOpen` notification with the file content. Subsequent changes trigger `textDocument/didChange` notifications with incremental updates.

Diagnostics are received through `textDocument/publishDiagnostics` notifications, which are handled by the `HandleDiagnostics` function. This function updates an internal cache of diagnostics and invokes a callback to notify the UI of changes. Missing diagnostics may indicate that the server is not properly analyzing the file, which can be resolved by ensuring the file extension is correctly registered in the LSP configuration's `filetypes` array.

```mermaid
flowchart TD
A[File Opened] --> B{HandlesFile?}
B --> |Yes| C[Send didOpen Notification]
B --> |No| D[Ignore File]
C --> E[Server Analyzes File]
E --> F[Publish Diagnostics]
F --> G[Update Diagnostic Cache]
G --> H[Notify UI of Changes]
I[File Changed] --> J{Is Open?}
J --> |Yes| K[Send didChange Notification]
J --> |No| L[Ignore Change]
```

**Diagram sources**
- [client.go](file://internal/lsp/client.go#L642-L683)
- [handlers.go](file://internal/lsp/handlers.go#L98-L120)
- [watcher.go](file://internal/lsp/watcher/watcher.go#L427-L464)

**Section sources**
- [client.go](file://internal/lsp/client.go#L642-L683)
- [handlers.go](file://internal/lsp/handlers.go#L98-L120)
- [watcher.go](file://internal/lsp/watcher/watcher.go#L427-L464)

## File Watching Limitations and ulimit Constraints

File watching limitations and ulimit constraints can severely impact LSP functionality, particularly in large projects with thousands of files. Crush addresses these limitations through automatic ulimit adjustment and intelligent file watching strategies.

On Unix-like systems (Linux, macOS, BSD), the number of simultaneously watchable files is limited by the `inotify` watch limit and file descriptor limits. Crush automatically increases the file descriptor limit (`RLIMIT_NOFILE`) during initialization by calling the `Ulimit()` function in the watcher package. This function queries the current limit, sets it to 80% of the maximum, and returns the new value. Platform-specific implementations exist for Linux, Darwin (macOS), BSD variants, and Windows.

```mermaid
graph TB
A[Application Start] --> B[Call Ulimit()]
B --> C{Platform}
C --> |Linux| D[syscall.Getrlimit(RLIMIT_NOFILE)]
C --> |Darwin| E[syscall.Getrlimit(RLIMIT_NOFILE)]
C --> |BSD| F[syscall.Getrlimit(RLIMIT_NOFILE)]
C --> |Windows| G[GetProcessHandleCount()]
D --> H[Set to 80% of max]
E --> H
F --> H
H --> I[Return new limit]
G --> J[Return handle count]
```

**Diagram sources**
- [ulimit_linux.go](file://internal/lsp/watcher/ulimit_linux.go#L7-L25)
- [ulimit_darwin.go](file://internal/lsp/watcher/ulimit_darwin.go#L7-L24)
- [ulimit_windows.go](file://internal/lsp/watcher/ulimit_windows.go#L17-L38)

The `WorkspaceWatcher` uses `fsnotify` to monitor file system events recursively. To prevent overwhelming the system, it excludes common directories like `.git`, `node_modules`, `dist`, and `build` by default. The watcher also implements debouncing for file change events, grouping rapid successive changes into a single notification to reduce server load.

For servers that do not register explicit file watchers, Crush employs a proactive file loading strategy based on server type. TypeScript servers receive high-priority files like `tsconfig.json` and `package.json`, while Go servers get `go.mod` and `main.go`. This ensures critical context is available even without explicit file watching registrations.

**Section sources**
- [watcher.go](file://internal/lsp/watcher/watcher.go#L37-L205)
- [ulimit_linux.go](file://internal/lsp/watcher/ulimit_linux.go#L7-L25)
- [ulimit_darwin.go](file://internal/lsp/watcher/ulimit_darwin.go#L7-L24)

## Interpreting LSP Trace Logs and JSON-RPC Message Flows

Interpreting LSP trace logs and JSON-RPC message flows is essential for diagnosing communication issues between Crush and language servers. The application provides detailed logging through the `debug_lsp` configuration option, which enables verbose output of all LSP messages.

When `debug_lsp` is enabled in the configuration, Crush logs every JSON-RPC message sent and received, including headers and content. The transport layer handles message framing according to the LSP specification: each message is prefixed with `Content-Length: N\r\n\r\n` followed by the JSON payload. The `ReadMessage` and `WriteMessage` functions in `transport.go` implement this protocol, with logging statements that capture headers and content when debugging is enabled.

JSON-RPC messages follow a standard structure with `jsonrpc`, `id`, `method`, `params`, `result`, and `error` fields. Requests from client to server have both `method` and `id`, responses have `id` and either `result` or `error`, and notifications have `method` but no `id`. The message handling loop in `handleMessages` dispatches incoming messages to appropriate handlers based on their type.

Common message flow patterns include:
- Initialization: `initialize` → `initialized`
- File operations: `textDocument/didOpen`, `textDocument/didChange`, `textDocument/didClose`
- Feature requests: `textDocument/completion`, `textDocument/hover`, `textDocument/definition`
- Server notifications: `window/showMessage`, `textDocument/publishDiagnostics`

Error responses contain a `code` and `message` field, with standard JSON-RPC error codes (-32700 to -32000) and LSP-specific codes. For example, method not found errors return code -32601, while internal errors return -32603.

```mermaid
sequenceDiagram
participant C as Crush Client
participant S as LSP Server
C->>S : Content-Length : 123\r\n\r\n{"jsonrpc" : "2.0","id" : 1,"method" : "initialize","params" : {...}}
S-->>C : Content-Length : 456\r\n\r\n{"jsonrpc" : "2.0","id" : 1,"result" : {...}}
C->>S : {"jsonrpc" : "2.0","method" : "initialized","params" : {}}
C->>S : {"jsonrpc" : "2.0","id" : 2,"method" : "textDocument/didOpen","params" : {...}}
S-->>C : Content-Length : 789\r\n\r\n{"jsonrpc" : "2.0","method" : "window/showMessage","params" : {...}}
S-->>C : {"jsonrpc" : "2.0","method" : "textDocument/publishDiagnostics","params" : {...}}
```

**Diagram sources**
- [transport.go](file://internal/lsp/transport.go#L16-L276)
- [client.go](file://internal/lsp/client.go#L123-L128)

**Section sources**
- [transport.go](file://internal/lsp/transport.go#L16-L276)
- [client.go](file://internal/lsp/client.go#L123-L128)

## Handling Common LSP Errors

Common LSP errors such as "server crashed" or "method not supported" require specific handling strategies to maintain application stability and provide meaningful feedback to users. Crush implements robust error handling at multiple levels: process management, message dispatch, and client lifecycle.

When a language server process crashes or exits unexpectedly, the `handleMessages` loop detects the end of stdout and returns, causing the goroutine to terminate. The `recoverPanic` function in the `runWorkspaceWatcher` method catches any panics in the message handler and triggers a client restart via `restartLSPClient`. This function retrieves the original configuration, shuts down the old client gracefully, and creates a new one using the same parameters.

Method not supported errors (JSON-RPC code -32601) occur when the client sends a request that the server does not implement. In Crush, these are handled by the generic request dispatcher in `handleMessages`, which checks the `serverRequestHandlers` map for a registered handler. If no handler is found, it returns a method not found error response. This prevents the client from crashing due to unsupported requests while still informing the server of the failure.

Other common errors include:
- **Initialize failed**: Usually indicates a server startup problem or incompatible protocol version
- **Content-Length header missing**: Indicates a malformed message from the server
- **Failed to start LSP server**: Typically caused by missing executable or permission issues
- **Timeout waiting for server to be ready**: Suggests the server is slow to initialize or stuck

The application logs these errors using structured logging with `slog`, including relevant context such as the client name, method, and error details. Users can enable debug logging via the `--debug` flag or by setting `debug` and `debug_lsp` to `true` in the configuration.

**Section sources**
- [lsp.go](file://internal/app/lsp.go#L101-L128)
- [transport.go](file://internal/lsp/transport.go#L139-L143)
- [client.go](file://internal/lsp/client.go#L31-L35)

## Configuring Custom LSP Servers

Configuring custom LSP servers in Crush is accomplished through the `lsp` section of the `crush.json` configuration file. This allows users to integrate any language server that implements the Language Server Protocol, specifying the command, arguments, environment variables, and file types it handles.

The LSP configuration object supports several key properties:
- **command**: The executable name or path (required)
- **args**: Array of command-line arguments
- **env**: Environment variables to set for the server process
- **filetypes**: Array of file extensions the server should handle
- **disabled**: Boolean to temporarily disable the server

For example, to configure a custom Rust analyzer with specific arguments:

```json
{
  "lsp": {
    "rust": {
      "command": "rust-analyzer",
      "args": ["--no-config", "--watcher=notify-rs"],
      "env": {
        "RA_LOG": "info"
      },
      "filetypes": ["rs", "toml"]
    }
  }
}
```

The configuration is loaded and resolved during application startup, with environment variables expanded using shell variable syntax (`$(command)`). The `ResolvedEnv` method processes these variables before launching the server process. File type handling is determined by the `HandlesFile` method, which checks if a file's extension matches any in the `filetypes` array (or all files if none are specified).

Custom servers can be configured globally (in `~/.config/crush/crush.json`) or locally (in project root `crush.json`), with local configurations taking precedence. This enables project-specific LSP configurations, such as using different `gopls` versions for different Go projects.

**Section sources**
- [crush.json](file://crush.json#L1-L9)
- [config.go](file://internal/config/config.go#L119-L126)
- [client.go](file://internal/lsp/client.go#L621-L640)

## Debugging Transport-Level Problems

Debugging transport-level problems in LSP integration requires understanding the underlying communication mechanism between Crush and language servers. The application uses stdio (stdin/stdout) as the default transport, with JSON-RPC messages framed by `Content-Length` headers as specified in the LSP standard.

Transport issues often manifest as broken message framing, incomplete reads, or encoding errors. The `ReadMessage` function in `transport.go` parses the `Content-Length` header from the input stream, then reads exactly that many bytes for the JSON payload. Errors in this process typically indicate that the server is not adhering to the LSP protocol, such as omitting headers or sending malformed JSON.

Common transport-level problems and their solutions include:
- **Content-Length header missing**: Verify the server outputs proper LSP-compliant messages
- **Invalid Content-Length**: Check for encoding issues or premature message termination
- **JSON unmarshal errors**: Validate that the server returns well-formed JSON
- **Pipe closed errors**: Indicates the server process terminated unexpectedly

The transport layer includes comprehensive error handling and logging, with debug statements that capture headers and content when `debug_lsp` is enabled. The `WriteMessage` function ensures proper message framing by calculating the JSON payload length and writing the header before the content.

For debugging, users can enable trace logging and monitor the message flow to identify where communication breaks down. Comparing the actual message stream against the LSP specification helps pinpoint protocol violations. In cases where stdio transport proves unreliable, alternative transports like TCP or WebSocket could be implemented, though Crush currently only supports stdio.

**Section sources**
- [transport.go](file://internal/lsp/transport.go#L16-L276)
- [client.go](file://internal/lsp/client.go#L107-L109)
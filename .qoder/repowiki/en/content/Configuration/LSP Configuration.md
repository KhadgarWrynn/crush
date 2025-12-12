# LSP Configuration

<cite>
**Referenced Files in This Document**   
- [crush.json](file://crush.json)
- [client.go](file://internal/lsp/client.go)
- [config.go](file://internal/config/config.go)
- [lsp.go](file://internal/app/lsp.go)
- [lsp_events.go](file://internal/app/lsp_events.go)
- [handlers.go](file://internal/lsp/handlers.go)
- [methods.go](file://internal/lsp/methods.go)
- [transport.go](file://internal/lsp/transport.go)
- [lsp.go](file://internal/tui/components/lsp/lsp.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [LSP Configuration in crush.json](#lsp-configuration-in-crushjson)
3. [Server Discovery and Launch Process](#server-discovery-and-launch-process)
4. [Configuration Examples](#configuration-examples)
5. [Server Lifecycle Management](#server-lifecycle-management)
6. [TUI Integration](#tui-integration)
7. [Common Issues and Troubleshooting](#common-issues-and-troubleshooting)
8. [Performance Optimization](#performance-optimization)
9. [Best Practices](#best-practices)

## Introduction
The Language Server Protocol (LSP) integration in Crush provides intelligent code assistance by connecting to language-specific servers that analyze source code. This documentation details how to configure LSP servers through the `crush.json` configuration file, explains the server discovery and launch mechanism, and provides guidance on optimizing LSP integration for various programming languages. The system automatically manages server lifecycle, handles protocol communication, and integrates diagnostics and code intelligence features into the terminal user interface.

## LSP Configuration in crush.json
LSP servers are configured in the `crush.json` file using the `lsp` field, which contains a map of server configurations. Each server configuration specifies the executable command, command-line arguments, environment variables, supported file types, and initialization options.

```json
{
  "$schema": "https://charm.land/crush.json",
  "lsp": {
    "server_name": {
      "command": "executable_name",
      "args": ["arg1", "arg2"],
      "env": {
        "ENV_VAR": "value"
      },
      "filetypes": ["extension1", "extension2"],
      "options": {
        "server_specific": "options"
      }
    }
  }
}
```

The configuration structure is defined by the `LSPConfig` struct in the codebase, which includes the following fields:

- **command**: Required string specifying the executable to launch as the LSP server
- **args**: Optional array of strings containing command-line arguments passed to the server
- **env**: Optional map of environment variables to set for the LSP server process
- **filetypes**: Optional array of file extensions that this server should handle
- **options**: Optional any-type field for server-specific initialization options
- **enabled**: Boolean flag (mapped from "enabled" in JSON) to disable the server

When no file types are specified, the server handles all files by default for backward compatibility. The configuration supports environment variable expansion through shell variable resolution, allowing dynamic values to be injected into the server environment.

**Section sources**
- [config.go](file://internal/config/config.go#L118-L125)
- [crush.json](file://crush.json#L1-L8)

## Server Discovery and Launch Process
Crush discovers and launches LSP servers based on project language needs through an automated initialization process that begins when the application starts. The system iterates through all configured LSP servers and launches them in parallel as background goroutines.

The server launch process follows these steps:
1. Create an LSP client instance using `NewClient` with the configured command and arguments
2. Start the server process and establish bidirectional communication through stdin/stdout pipes
3. Initialize the LSP client by sending an `initialize` request with workspace parameters
4. Register notification handlers for diagnostics and server messages
5. Wait for the server to become ready by polling with appropriate requests
6. Start a workspace watcher to monitor file changes

Server type detection occurs automatically by examining the command path, allowing Crush to apply language-specific initialization strategies. For example, TypeScript servers receive special handling by opening key configuration files like `tsconfig.json` and `package.json` during initialization to ensure proper server setup.

The system maintains server state (starting, ready, error) and provides automatic restart capabilities if a server crashes during operation. This ensures continuous code intelligence availability throughout the development session.

```mermaid
graph TD
A[Application Start] --> B[Iterate LSP Configurations]
B --> C[Launch Server in Background]
C --> D[Create LSP Client]
D --> E[Start Server Process]
E --> F[Initialize LSP Client]
F --> G[Register Notification Handlers]
G --> H[Wait for Server Ready]
H --> I[Start Workspace Watcher]
I --> J[Server Ready for Requests]
style C fill:#f9f,stroke:#333
style J fill:#bbf,stroke:#333
```

**Diagram sources **
- [lsp.go](file://internal/app/lsp.go#L14-L87)
- [client.go](file://internal/lsp/client.go#L67-L130)

**Section sources**
- [lsp.go](file://internal/app/lsp.go#L14-L87)
- [client.go](file://internal/lsp/client.go#L67-L130)

## Configuration Examples
The following examples demonstrate how to configure popular LSP servers for different programming languages in the `crush.json` file.

### Go (gopls)
```json
{
  "lsp": {
    "Go": {
      "command": "gopls",
      "args": ["-v"],
      "env": {
        "GOTOOLCHAIN": "auto"
      },
      "filetypes": ["go", "mod"]
    }
  }
}
```

### Rust (rust-analyzer)
```json
{
  "lsp": {
    "Rust": {
      "command": "rust-analyzer",
      "filetypes": ["rs", "toml"]
    }
  }
}
```

### Python (pyright)
```json
{
  "lsp": {
    "Python": {
      "command": "pyright-langserver",
      "args": ["--stdio"],
      "filetypes": ["py", "pyi"]
    }
  }
}
```

### TypeScript (typescript-language-server)
```json
{
  "lsp": {
    "TypeScript": {
      "command": "typescript-language-server",
      "args": ["--stdio"],
      "filetypes": ["ts", "tsx", "js", "jsx"]
    }
  }
}
```

These configurations can be combined in a single `crush.json` file to support multiple languages in a polyglot project. The server names ("Go", "Rust", etc.) are arbitrary identifiers used internally by Crush to manage the servers.

**Section sources**
- [crush.json](file://crush.json#L1-L8)
- [README.md](file://README.md#L175-L200)

## Server Lifecycle Management
LSP server lifecycle management is implemented in the `internal/lsp/client.go` file, which contains the core `Client` struct responsible for managing the server process and protocol communication. The lifecycle follows the standard LSP initialization sequence with additional error handling and recovery mechanisms.

### Client Initialization
The `NewClient` function creates a new LSP client by:
1. Creating an `exec.Cmd` instance with the specified command and arguments
2. Setting up stdin, stdout, and stderr pipes for communication
3. Starting the server process
4. Launching a message handling loop to process incoming requests and notifications

```mermaid
sequenceDiagram
participant App as Application
participant Client as LSP Client
participant Server as LSP Server
App->>Client : NewClient(config)
Client->>Server : Start Process
Client->>Client : Setup Pipes
Client->>Client : Start Message Handler
Client->>App : Return Client Instance
Note over Client,Server : Bidirectional communication established
```

**Diagram sources **
- [client.go](file://internal/lsp/client.go#L67-L130)

### Initialization Sequence
The `InitializeLSPClient` method performs the LSP initialization sequence:
1. Sends an `initialize` request with workspace parameters and client capabilities
2. Sends an `initialized` notification to signal readiness
3. Registers handlers for server requests and notifications
4. Sets up diagnostics handling

The initialization includes comprehensive client capabilities that enable features like code completion, diagnostics, code lenses, and semantic tokens. The server responds with its capabilities, which determine the available features.

### Readiness Checking
The `WaitForServerReady` method implements a robust readiness checking mechanism that:
1. Uses a ticker to poll the server at 500ms intervals
2. Applies server-type-specific ping strategies (e.g., `workspace/symbol` for Go/Rust, specialized methods for TypeScript)
3. Handles server-specific initialization requirements (e.g., opening config files for TypeScript servers)
4. Times out after 30 seconds if the server doesn't become ready

This approach ensures that servers with different startup characteristics and initialization requirements are handled appropriately.

**Section sources**
- [client.go](file://internal/lsp/client.go#L67-L366)
- [lsp.go](file://internal/app/lsp.go#L44-L65)

## TUI Integration
LSP functionality is integrated into the terminal user interface (TUI) through several components that display server status, diagnostics, and code intelligence features.

### Status Display
The LSP status is rendered in the TUI using the `RenderLSPList` and `RenderLSPBlock` functions in `internal/tui/components/lsp/lsp.go`. These functions display:
- Server name and command
- Connection status (starting, ready, error)
- Diagnostic counts by severity (errors, warnings, hints, information)
- Error messages when initialization fails

The status display uses visual indicators (icons and colors) to convey server state at a glance, allowing users to quickly identify issues with LSP servers.

### Diagnostics Integration
Diagnostics are integrated into the TUI through a callback mechanism. When the LSP server publishes diagnostics via the `textDocument/publishDiagnostics` notification, the `HandleDiagnostics` function updates the client's diagnostic cache and triggers the `onDiagnosticsChanged` callback. This callback updates the global LSP state and publishes events that refresh the TUI display.

The diagnostic information is aggregated across all open files and displayed as summary counts in the LSP status panel, providing an overview of code quality issues in the project.

```mermaid
flowchart TD
A[LSP Server] --> |textDocument/publishDiagnostics| B(HandleDiagnostics)
B --> C[Update Diagnostic Cache]
C --> D[Calculate Total Count]
D --> E[Trigger onDiagnosticsChanged]
E --> F[updateLSPDiagnostics]
F --> G[Update Global State]
G --> H[Publish Event]
H --> I[TUI Refresh]
style A fill:#f96,stroke:#333
style I fill:#6f9,stroke:#333
```

**Diagram sources **
- [handlers.go](file://internal/lsp/handlers.go#L98-L118)
- [lsp_events.go](file://internal/app/lsp_events.go#L87-L102)
- [lsp.go](file://internal/tui/components/lsp/lsp.go#L83-L115)

**Section sources**
- [lsp.go](file://internal/tui/components/lsp/lsp.go#L1-L160)
- [handlers.go](file://internal/lsp/handlers.go#L98-L118)
- [lsp_events.go](file://internal/app/lsp_events.go#L87-L102)

## Common Issues and Troubleshooting
Several common issues can occur with LSP integration, along with specific troubleshooting strategies.

### Server Startup Failures
Server startup failures typically occur due to:
- Missing LSP server executables in the system PATH
- Incompatible server versions
- Insufficient permissions to execute the server
- Missing dependencies required by the server

To troubleshoot startup failures:
1. Verify the server executable is installed and accessible
2. Check the server can be launched manually from the command line
3. Enable debug logging with `"debug_lsp": true` in the configuration
4. Examine stderr output from the server process

The `initCtx, cancel := context.WithTimeout(ctx, 30*time.Second)` in the initialization process provides a 30-second window for server startup before timing out.

### Protocol Version Incompatibility
Protocol version incompatibilities can cause intermittent failures or missing features. Crush implements version tolerance by:
- Requesting a broad set of capabilities during initialization
- Gracefully handling unsupported requests
- Using fallback methods when primary approaches fail

For servers with known compatibility issues, Crush applies server-type-specific initialization strategies to work around protocol differences.

### Performance Issues
Performance issues with LSP servers often manifest as:
- High CPU usage
- Slow response times for code completion
- Delays in diagnostic updates
- Memory leaks in long-running sessions

These issues are typically related to project size, server configuration, or resource constraints.

**Section sources**
- [lsp.go](file://internal/app/lsp.go#L53-L59)
- [client.go](file://internal/lsp/client.go#L313-L366)

## Performance Optimization
Optimizing LSP integration for large codebases requires careful configuration and resource management.

### Configuration Tuning
For large projects, consider these configuration optimizations:
- Limit file types to only those relevant to the project
- Use server-specific options to disable expensive features
- Configure appropriate resource limits through environment variables
- Use incremental initialization strategies

For example, with gopls, you can disable expensive analyses:
```json
{
  "lsp": {
    "Go": {
      "command": "gopls",
      "options": {
        "build.allowModfileModifications": false,
        "ui.diagnostic.staticcheck": false
      }
    }
  }
}
```

### Resource Management
The system implements several resource management strategies:
- Automatic server restart on crashes
- Graceful shutdown with timeout handling
- Efficient message processing with concurrent handlers
- Memory-efficient diagnostic caching

The `Close()` method implements a 5-second timeout for graceful shutdown, falling back to process termination if necessary:
```go
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
```

### Caching Strategies
Crush employs caching at multiple levels:
- Diagnostic results are cached and only updated when files change
- Server capabilities are cached after initialization
- File open/close operations are tracked to minimize redundant notifications
- Response handlers are maintained for active requests

These optimizations reduce unnecessary computation and improve responsiveness, especially in large codebases with many files.

**Section sources**
- [client.go](file://internal/lsp/client.go#L249-L278)
- [client.go](file://internal/lsp/client.go#L763-L792)

## Best Practices
To optimize LSP integration in Crush, follow these best practices:

### Selective Server Configuration
Configure only the LSP servers needed for your project to reduce resource usage:
```json
{
  "lsp": {
    "Go": {
      "command": "gopls",
      "filetypes": ["go", "mod"]
    }
  }
}
```

### Proper Initialization
Ensure servers are properly initialized by:
- Including necessary configuration files in the workspace
- Using appropriate command-line arguments
- Setting required environment variables
- Allowing sufficient time for initialization

### Monitoring and Debugging
Enable debug logging when troubleshooting:
```json
{
  "options": {
    "debug_lsp": true
  }
}
```

This provides detailed logs of LSP communication, helping identify protocol issues.

### Resource Considerations
For large codebases:
- Monitor server resource usage
- Consider disabling non-essential features
- Use incremental analysis when available
- Restart servers periodically to clear memory leaks

By following these practices, you can ensure optimal performance and reliability of LSP integration in Crush.

**Section sources**
- [config.go](file://internal/config/config.go#L142-L143)
- [client.go](file://internal/lsp/client.go#L315-L320)
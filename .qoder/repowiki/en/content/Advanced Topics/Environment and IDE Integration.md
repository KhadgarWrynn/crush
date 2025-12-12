# Environment and IDE Integration

<cite>
**Referenced Files in This Document**   
- [internal/shell/persistent.go](file://internal/shell/persistent.go)
- [internal/lsp/client.go](file://internal/lsp/client.go)
- [internal/app/lsp.go](file://internal/app/lsp.go)
- [internal/lsp/handlers.go](file://internal/lsp/handlers.go)
- [internal/config/config.go](file://internal/config/config.go)
- [Taskfile.yaml](file://Taskfile.yaml)
- [internal/tui/components/lsp/lsp.go](file://internal/tui/components/lsp/lsp.go)
- [internal/llm/tools/bash.go](file://internal/llm/tools/bash.go)
</cite>

## Table of Contents
1. [Shell Environment Integration](#shell-environment-integration)
2. [Persistent Shell Mode](#persistent-shell-mode)
3. [LSP Integration with Editors](#lsp-integration-with-editors)
4. [Taskfile Automation](#taskfile-automation)
5. [IDE Configuration Examples](#ide-configuration-examples)
6. [Common Integration Issues](#common-integration-issues)
7. [Performance Tuning](#performance-tuning)

## Shell Environment Integration

Crush integrates with shell environments such as bash and zsh through profile scripts and aliases. The integration is facilitated by the persistent shell instance, which maintains state across the application lifecycle. Users can configure their shell profiles to include Crush commands and environment variables, enabling seamless interaction between the shell and Crush's internal processes.

The integration leverages environment variable resolution through the `env` package, which provides an interface for accessing and managing environment variables. This allows Crush to inherit and modify environment variables from the host shell, ensuring compatibility with existing shell configurations.

**Section sources**
- [internal/shell/persistent.go](file://internal/shell/persistent.go#L8-L10)
- [internal/env/env.go](file://internal/env/env.go#L5-L23)

## Persistent Shell Mode

The persistent shell mode in Crush is implemented through the `PersistentShell` struct defined in `internal/shell/persistent.go`. This singleton instance maintains state across the application, including command history and environment variables. The persistent shell is initialized with a working directory and logger, and it provides a consistent execution environment for shell commands.

The `GetPersistentShell` function ensures that only one instance of the persistent shell is created, using a sync.Once pattern to guarantee thread-safe initialization. This persistent shell instance is used by various components of Crush, including the bash tool, to execute commands and maintain session state.

The persistent shell also handles command execution with proper timeout management and permission checks. It integrates with Crush's permission system to ensure that potentially dangerous commands are properly authorized before execution.

```mermaid
classDiagram
class PersistentShell {
+*Shell
+GetPersistentShell(cwd string) *PersistentShell
}
class Shell {
+Exec(ctx context.Context, command string) (stdout, stderr string, err error)
+GetWorkingDir() string
+SetBlockFuncs(funcs []BlockFunc)
}
PersistentShell --> Shell : "embeds"
```

**Diagram sources**
- [internal/shell/persistent.go](file://internal/shell/persistent.go#L8-L10)
- [internal/llm/tools/bash.go](file://internal/llm/tools/bash.go#L339-L448)

**Section sources**
- [internal/shell/persistent.go](file://internal/shell/persistent.go#L8-L29)
- [internal/llm/tools/bash.go](file://internal/llm/tools/bash.go#L306-L315)

## LSP Integration with Editors

Crush provides Language Server Protocol (LSP) integration for popular editors such as VS Code and Neovim. The LSP client implementation in `internal/lsp/client.go` manages connections to LSP servers, handling diagnostics, code completion, and refactoring requests.

The LSP client is configured through the `LSPConfig` struct, which specifies the command to start the LSP server, command-line arguments, environment variables, and file types the server handles. Multiple LSP servers can be configured simultaneously, allowing Crush to support multiple programming languages.

When an LSP client is created, it establishes a bidirectional communication channel with the LSP server using stdin/stdout pipes. The client handles JSON-RPC messages, routing notifications and responses to appropriate handlers. Diagnostic information is cached and made available to the UI components through callback mechanisms.

The LSP integration includes specialized handling for different server types (Go, TypeScript, Rust, Python), with server-specific initialization sequences and readiness checks. For example, TypeScript servers may require opening configuration files like `tsconfig.json` before becoming fully operational.

```mermaid
sequenceDiagram
participant Editor as "Editor (VS Code/Neovim)"
participant Crush as "Crush LSP Client"
participant Server as "LSP Server (gopls, etc.)"
Editor->>Crush : Initialize LSP session
Crush->>Server : Start LSP server process
Crush->>Server : initialize request
Server-->>Crush : initialize response
Crush->>Server : initialized notification
loop Periodic checks
Crush->>Server : Workspace readiness check
Server-->>Crush : Response
end
Crush->>Editor : LSP server ready
Editor->>Crush : Open file
Crush->>Server : textDocument/didOpen
Server->>Crush : Publish diagnostics
Crush->>Editor : Display diagnostics
```

**Diagram sources**
- [internal/lsp/client.go](file://internal/lsp/client.go#L24-L64)
- [internal/app/lsp.go](file://internal/app/lsp.go#L22-L86)

**Section sources**
- [internal/lsp/client.go](file://internal/lsp/client.go#L24-L130)
- [internal/app/lsp.go](file://internal/app/lsp.go#L14-L20)

## Taskfile Automation

Crush uses Taskfile.yaml to define development workflows and automation tasks. The Taskfile follows the Task runner format, providing a declarative way to specify commands and their execution parameters. The root Taskfile.yaml in the repository defines various tasks for linting, building, testing, and profiling the application.

Each task in the Taskfile can specify commands to execute, environment variables, dependencies, and generated files. For example, the `lint` task runs golangci-lint with specific configuration, while the `dev` task runs the application with profiling enabled.

The Taskfile integration allows users to execute common development tasks directly from within Crush, without switching to a separate terminal. Tasks can be triggered through the UI or command interface, and their output is captured and displayed in the application.

```mermaid
flowchart TD
Start([Task Execution]) --> ParseTask["Parse Taskfile.yaml"]
ParseTask --> SelectTask["Select Task"]
SelectTask --> SetupEnv["Set Environment Variables"]
SetupEnv --> ExecuteCmd["Execute Command"]
ExecuteCmd --> MonitorOutput["Monitor Output"]
MonitorOutput --> HandleResult{"Success?"}
HandleResult --> |Yes| ShowSuccess["Show Success"]
HandleResult --> |No| ShowError["Show Error"]
ShowSuccess --> End([Task Complete])
ShowError --> End
```

**Diagram sources**
- [Taskfile.yaml](file://Taskfile.yaml#L1-L82)

**Section sources**
- [Taskfile.yaml](file://Taskfile.yaml#L1-L82)

## IDE Configuration Examples

Crush can be configured as a language server client in various IDEs. For VS Code, users can configure the LSP settings in their workspace configuration to connect to Crush's LSP endpoints. Neovim users can integrate Crush through the native LSP client or plugins like nvim-lspconfig.

IDE-specific configurations include setting up keybindings for Crush commands, configuring status indicators to show LSP server status, and customizing the display of diagnostics and code actions. The TUI components in Crush provide visual feedback about LSP server states, including readiness, error conditions, and diagnostic counts.

The LSP status component renders information about configured LSP servers, showing their current state (starting, ready, error) and diagnostic information. This allows users to quickly identify issues with language server integration and take appropriate action.

**Section sources**
- [internal/tui/components/lsp/lsp.go](file://internal/tui/components/lsp/lsp.go#L17-L160)

## Common Integration Issues

Several common issues may arise when integrating Crush with shell environments and IDEs:

1. **PATH Resolution**: Ensure that the LSP server executables are available in the system PATH or specify the full path in the LSP configuration.

2. **Shell Startup Delays**: The persistent shell initialization may cause delays. This can be mitigated by lazy initialization or pre-warming the shell instance.

3. **Concurrent LSP Connections**: Running multiple LSP clients simultaneously may consume significant system resources. Configure only the necessary LSP servers for the current project.

4. **Environment Variable Conflicts**: Ensure that environment variables set in Crush do not conflict with those required by LSP servers or other tools.

5. **File Watching Limits**: Some systems have limits on the number of files that can be watched. Adjust system limits or configure LSP servers to watch only necessary directories.

**Section sources**
- [internal/lsp/client.go](file://internal/lsp/client.go#L368-L462)
- [internal/config/config.go](file://internal/config/config.go#L190-L192)

## Performance Tuning

To ensure smooth editor integration, several performance optimizations can be applied:

1. **Connection Pooling**: Reuse LSP client connections when possible, rather than creating new ones for each operation.

2. **Message Batching**: Batch multiple LSP requests to reduce the overhead of JSON-RPC message processing.

3. **Lazy Initialization**: Initialize LSP servers only when needed, rather than at application startup.

4. **Selective File Opening**: Open files in LSP servers only when they are actively being edited, not all files in the workspace.

5. **Diagnostic Throttling**: Limit the frequency of diagnostic updates to prevent UI thrashing.

6. **Resource Monitoring**: Monitor CPU and memory usage of LSP servers and restart them if they exceed thresholds.

The LSP client implementation includes built-in mechanisms for connection management, error recovery, and performance monitoring. The workspace watcher automatically handles file change notifications, ensuring that LSP servers are kept in sync with the file system.

**Section sources**
- [internal/lsp/client.go](file://internal/lsp/client.go#L24-L64)
- [internal/app/lsp.go](file://internal/app/lsp.go#L22-L86)
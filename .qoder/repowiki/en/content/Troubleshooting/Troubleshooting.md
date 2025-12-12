# Troubleshooting

<cite>
**Referenced Files in This Document**   
- [main.go](file://main.go)
- [log.go](file://internal/log/log.go)
- [config.go](file://internal/config/config.go)
- [connect.go](file://internal/db/connect.go)
- [client.go](file://internal/lsp/client.go)
- [transport.go](file://internal/lsp/transport.go)
- [lsp_events.go](file://internal/app/lsp_events.go)
- [bash.go](file://internal/llm/tools/bash.go)
- [permission.go](file://internal/permission/permission.go)
- [crush.json](file://crush.json)
</cite>

## Table of Contents
1. [Startup Failures](#startup-failures)
2. [AI Provider Connectivity Issues](#ai-provider-connectivity-issues)
3. [LSP Connection Problems](#lsp-connection-problems)
4. [Database Corruption and Migration Issues](#database-corruption-and-migration-issues)
5. [Tool Execution Failures](#tool-execution-failures)
6. [Log Output Interpretation](#log-output-interpretation)
7. [Performance Issues](#performance-issues)
8. [TUI Rendering Problems](#tui-rendering-problems)
9. [Debugging Workflows](#debugging-workflows)
10. [Platform-Specific Issues](#platform-specific-issues)

## Startup Failures

Startup failures in Crush can stem from missing dependencies, configuration errors, or environment issues. The application entry point in `main.go` initializes logging and command execution, and any failure in this process will prevent the application from starting.

Common startup issues include:
- Missing or corrupted configuration files
- Invalid JSON syntax in configuration
- Missing required dependencies like `gopls` for Go language support
- Insufficient file permissions for the working directory

The application uses `cobra` for command-line interface management, and the setup process in `setupApp` function validates the current working directory and initializes configuration. If the configuration cannot be loaded or the data directory cannot be created, startup will fail.

```mermaid
flowchart TD
Start([Application Start]) --> InitializeLogging["Initialize Logging System"]
InitializeLogging --> SetupApp["Execute setupApp()"]
SetupApp --> ResolveCWD["Resolve Current Working Directory"]
ResolveCWD --> LoadConfig["Load Configuration"]
LoadConfig --> CreateDataDir["Create .crush Directory"]
CreateDataDir --> ConnectDB["Connect to Database"]
ConnectDB --> CreateAppInstance["Create App Instance"]
CreateAppInstance --> StartTUI["Start TUI Interface"]
StartTUI --> End([Application Running])
ResolveCWD --> |Error| HandleError["Log Error and Exit"]
LoadConfig --> |Error| HandleError
CreateDataDir --> |Error| HandleError
ConnectDB --> |Error| HandleError
CreateAppInstance --> |Error| HandleError
```

**Diagram sources**
- [main.go](file://main.go#L1-L30)
- [root.go](file://internal/cmd/root.go#L97-L155)

**Section sources**
- [main.go](file://main.go#L1-L30)
- [root.go](file://internal/cmd/root.go#L97-L155)

## AI Provider Connectivity Issues

AI provider connectivity issues typically involve authentication errors, network problems, or misconfigured endpoints. Crush supports multiple AI providers including OpenAI, Anthropic, Gemini, and custom OpenAI-compatible APIs.

Authentication errors occur when API keys are missing or invalid. The system checks for environment variables like `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, and others as specified in the README. Configuration can also be set in `crush.json` with the `api_key` field, which supports environment variable references like `$OPENAI_API_KEY`.

Network connectivity issues can arise from:
- Firewalls blocking outbound connections
- Incorrect base URLs in provider configuration
- Provider-specific endpoint requirements

The `TestConnection` method in `ProviderConfig` attempts to validate connectivity by making a test request to the provider's models endpoint. For OpenAI-compatible providers, it sends a GET request to `/models` with proper authorization headers.

```mermaid
sequenceDiagram
participant User as "User"
participant App as "Crush Application"
participant Provider as "AI Provider"
User->>App : Start Crush
App->>App : Load Provider Configuration
App->>App : Resolve API Key from Environment
App->>Provider : GET /models (with auth)
alt Connection Successful
Provider-->>App : 200 OK with models list
App->>App : Mark provider as available
App->>User : Ready for use
else Connection Failed
Provider-->>App : Error response
App->>App : Log error details
App->>User : Display connection error
end
```

**Diagram sources**
- [config.go](file://internal/config/config.go#L452-L501)
- [models.go](file://internal/tui/components/dialogs/models/models.go#L135-L164)

**Section sources**
- [config.go](file://internal/config/config.go#L452-L501)
- [models.go](file://internal/tui/components/dialogs/models/models.go#L135-L164)

## LSP Connection Problems

Language Server Protocol (LSP) connection problems can prevent Crush from accessing language-specific context and features. LSP servers are configured in `crush.json` under the `lsp` key, specifying the command to start the server and any required arguments or environment variables.

Common LSP issues include:
- Missing LSP server binaries (e.g., `gopls` for Go)
- Server startup failures due to incompatible versions
- Communication protocol errors between Crush and the LSP server
- Timeout waiting for server readiness

The LSP client implementation in `client.go` starts the server process and establishes bidirectional communication through stdin/stdout. It uses JSON-RPC 2.0 protocol with content-length headers for message framing. The `WaitForServerReady` method polls the server with ping requests until it responds successfully or times out after 30 seconds.

```mermaid
sequenceDiagram
participant Crush as "Crush"
participant LSP as "LSP Server"
participant OS as "Operating System"
Crush->>OS : Start LSP process (gopls)
OS-->>Crush : Process handle
Crush->>LSP : Write "initialize" request
LSP-->>Crush : Send initialization response
Crush->>LSP : Write "initialized" notification
Crush->>LSP : Register notification handlers
loop Heartbeat Check
Crush->>LSP : Send ping request
alt Server Responsive
LSP-->>Crush : Return ping response
Crush->>Crush : Set StateReady
else Server Unresponsive
Crush->>Crush : Wait for next interval
end
end
```

**Diagram sources**
- [client.go](file://internal/lsp/client.go#L105-L153)
- [client.go](file://internal/lsp/client.go#L316-L369)
- [transport.go](file://internal/lsp/transport.go#L0-L65)

**Section sources**
- [client.go](file://internal/lsp/client.go#L105-L153)
- [client.go](file://internal/lsp/client.go#L316-L369)
- [transport.go](file://internal/lsp/transport.go#L0-L65)

## Database Corruption and Migration Issues

Database issues in Crush typically involve SQLite database corruption or migration failures. The application uses SQLite as its primary database, stored in the user's data directory as `crush.db`. Database connection and migration are handled by the `db.Connect` function.

Common database problems include:
- Permission issues preventing database file creation
- Disk space exhaustion
- Database corruption from improper shutdowns
- Migration script failures

The database initialization process:
1. Connects to the SQLite database file
2. Sets performance-related pragmas (WAL mode, foreign keys, etc.)
3. Applies migrations from the embedded `migrations` directory using goose
4. Returns the connected database instance

Migration scripts are stored in `internal/db/migrations/` and are applied in filename order. Each migration is a SQL file with a timestamp prefix. The system uses `goose` for migration management, which tracks applied migrations in a separate table.

```mermaid
flowchart TD
Start([Start Database Connection]) --> CheckDataDir["Validate Data Directory"]
CheckDataDir --> CreatePath["Build DB Path"]
CreatePath --> OpenDB["Open SQLite Connection"]
OpenDB --> SetPragmas["Configure Pragmas"]
SetPragmas --> ApplyMigrations["Run Goose Migrations"]
ApplyMigrations --> ReturnDB["Return DB Instance"]
OpenDB --> |Failure| HandleError["Log Error and Return"]
SetPragmas --> |Failure| LogPragma["Log Warning and Continue"]
ApplyMigrations --> |Failure| MigrationError["Log Error and Return"]
style HandleError fill:#f8b7bd,stroke:#333
style MigrationError fill:#f8b7bd,stroke:#333
```

**Diagram sources**
- [connect.go](file://internal/db/connect.go#L0-L61)
- [embed.go](file://internal/db/embed.go#L0-L5)

**Section sources**
- [connect.go](file://internal/db/connect.go#L0-L61)
- [embed.go](file://internal/db/embed.go#L0-L5)

## Tool Execution Failures

Tool execution failures occur when Crush attempts to run system commands or external tools but encounters permission issues or command restrictions. The system implements a permission model that requires user approval for potentially dangerous operations.

Common tool execution issues:
- Permission denied for shell commands
- Blocked package manager installations
- Restricted file system operations
- Command timeout or interruption

The bash tool implementation in `bash.go` includes safety mechanisms that block certain dangerous commands, particularly package manager installations that could modify the system. Commands like `npm install -g`, `pip install --user`, and `brew install` are blocked by default.

Permission handling is managed by the `permission.Service` which evaluates:
- Whether the tool is in the allowed tools list
- Whether the session is in skip mode (via `--yolo` flag)
- Whether the user has granted persistent permissions

```mermaid
flowchart TD
Start([Tool Execution Request]) --> CheckSkipMode["Check Skip Mode (YOLO)"]
CheckSkipMode --> |Enabled| Allow["Auto-allow execution"]
CheckSkipMode --> |Disabled| CheckAllowlist["Check Allowed Tools List"]
CheckAllowlist --> |Match Found| Allow
CheckAllowlist --> |No Match| ShowPrompt["Show Permission Prompt"]
ShowPrompt --> UserDecision["Wait for User Decision"]
UserDecision --> |Granted| Allow
UserDecision --> |Denied| Deny["Return Permission Denied"]
Allow --> ExecuteCommand["Execute Command"]
ExecuteCommand --> CheckTimeout["Monitor for Timeout"]
CheckTimeout --> |Exceeded| KillProcess["Terminate Command"]
CheckTimeout --> |Completed| CaptureOutput["Capture stdout/stderr"]
style Deny fill:#f8b7bd,stroke:#333
style KillProcess fill:#f8b7bd,stroke:#333
```

**Diagram sources**
- [bash.go](file://internal/llm/tools/bash.go#L367-L413)
- [bash.go](file://internal/llm/tools/bash.go#L311-L365)
- [permission.go](file://internal/permission/permission.go#L103-L158)

**Section sources**
- [bash.go](file://internal/llm/tools/bash.go#L311-L413)
- [permission.go](file://internal/permission/permission.go#L103-L158)

## Log Output Interpretation

Interpreting Crush log output is essential for diagnosing issues. Logs are stored in `./.crush/logs/crush.log` and can be accessed using the `crush logs` command. The logging system uses structured JSON output with severity levels, timestamps, and source information.

Log verbosity can be controlled through:
- `--debug` command line flag
- `"debug": true` in configuration file
- Specific debugging flags like `"debug_lsp": true`

Key log indicators:
- **Error logs**: Indicate failures in critical operations
- **Debug logs**: Provide detailed information about internal processes
- **Warning logs**: Highlight potential issues that don't prevent operation

The `log.Setup` function configures a rotating log handler that keeps logs manageable in size. Each log entry includes the source file and line number when available, making it easier to trace issues to their origin.

Common log patterns:
- `"Failed to"` indicates a recoverable or unrecoverable error
- `"Serving pprof"` appears when profiling is enabled
- `"LSP Server"` messages show LSP communication
- `"error"` field in JSON indicates an error object

Use the following commands to analyze logs:
```bash
# View last 1000 lines
crush logs

# Follow logs in real-time
crush logs --follow

# View with higher verbosity
crush --debug run
```

**Section sources**
- [log.go](file://internal/log/log.go#L0-L69)
- [README.md](file://README.md#L0-L495)

## Performance Issues

Performance issues in Crush can manifest as slow responses, high memory usage, or unresponsive interface. These issues can stem from various sources including AI provider latency, inefficient LSP communication, or resource-intensive operations.

Common performance problems:
- Slow AI responses due to provider latency or large context windows
- High memory usage from maintaining multiple sessions
- LSP server resource consumption
- Terminal rendering performance

The application includes profiling support when the `CRUSH_PROFILE` environment variable is set, which enables pprof on localhost:6060. This allows for detailed performance analysis of CPU and memory usage.

Optimization strategies:
- Limit context size when possible
- Close unused sessions
- Disable unnecessary LSP servers
- Use faster AI providers when available

For LSP performance, ensure that only necessary language servers are configured. Each active LSP server consumes system resources and may scan project files, contributing to overall resource usage.

**Section sources**
- [main.go](file://main.go#L1-L30)
- [README.md](file://README.md#L0-L495)

## TUI Rendering Problems

Terminal User Interface (TUI) rendering problems can occur due to terminal compatibility issues or display configuration problems. Crush uses a custom TUI framework built on top of standard terminal capabilities.

Common rendering issues:
- Incorrect display in certain terminal emulators
- Color display problems
- Layout corruption
- Input handling issues

The application supports a wide range of terminals including those on macOS, Linux, Windows (PowerShell and WSL), FreeBSD, OpenBSD, and NetBSD. However, some terminals may not fully support the required ANSI escape sequences or Unicode characters.

Troubleshooting steps:
1. Ensure your terminal supports 256 colors
2. Verify UTF-8 encoding is enabled
3. Try different terminal emulators
4. Check for conflicting terminal configurations

The TUI components are located in the `internal/tui` directory, with rendering logic in various component files. The system uses standard ANSI escape codes for styling and layout, which should be compatible with most modern terminals.

**Section sources**
- [tui.go](file://internal/tui/tui.go)
- [components](file://internal/tui/components)
- [README.md](file://README.md#L0-L495)

## Debugging Workflows

Effective debugging in Crush involves using log tracing, verbose output, and diagnostic commands to identify and resolve issues. The system provides multiple tools for diagnosing problems at different levels.

Recommended debugging workflow:
1. Enable debug logging via `--debug` flag or configuration
2. Reproduce the issue
3. Examine log output for error messages
4. Use specific diagnostic commands if available
5. Check configuration files for errors
6. Verify external dependencies

Diagnostic commands:
- `crush logs` - View application logs
- `crush logs --follow` - Monitor logs in real-time
- `crush --debug run` - Run with maximum verbosity

For AI provider issues, check the connection test functionality in the configuration UI, which attempts to validate provider connectivity. For LSP issues, monitor the LSP state through the application interface or logs.

When reporting issues, include:
- Relevant log excerpts
- Version information (`crush version`)
- Operating system and terminal details
- Steps to reproduce

**Section sources**
- [log.go](file://internal/log/log.go#L0-L69)
- [README.md](file://README.md#L0-L495)
- [cmd](file://internal/cmd)

## Platform-Specific Issues

Platform-specific issues can arise on Windows, macOS, and Linux due to differences in file systems, command availability, and system configurations.

### Windows Issues
- Path separator differences (backslash vs. forward slash)
- PowerShell vs. Command Prompt compatibility
- File permission model differences
- Antivirus software interfering with process execution

### macOS Issues
- Gatekeeper restrictions on downloaded binaries
- Homebrew installation location differences
- Case-sensitive vs. case-insensitive file systems
- Security & Privacy settings affecting process execution

### Linux Issues
- Distribution-specific package manager differences
- SELinux or AppArmor restrictions
- Different default shells (bash vs. zsh)
- File system permission models

Configuration paths vary by platform:
- **Unix**: `$HOME/.config/crush/crush.json`
- **Windows**: `%USERPROFILE%\AppData\Local\crush\crush.json`

The application handles platform differences through conditional compilation and runtime detection. For example, file ownership checks have separate implementations for Windows and other platforms.

**Section sources**
- [owner_windows.go](file://internal/fsext/owner_windows.go)
- [owner_others.go](file://internal/fsext/owner_others.go)
- [home.go](file://internal/fsext/home.go)
- [README.md](file://README.md#L0-L495)
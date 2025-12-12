# Debugging and Logging

<cite>
**Referenced Files in This Document**   
- [internal/log/log.go](file://internal/log/log.go)
- [internal/log/http.go](file://internal/log/http.go)
- [internal/config/config.go](file://internal/config/config.go)
- [internal/app/lsp.go](file://internal/app/lsp.go)
- [internal/lsp/client.go](file://internal/lsp/client.go)
- [internal/lsp/watcher/watcher.go](file://internal/lsp/watcher/watcher.go)
- [internal/tui/components/lsp/lsp.go](file://internal/tui/components/lsp/lsp.go)
- [internal/cmd/logs.go](file://internal/cmd/logs.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Logging System Architecture](#logging-system-architecture)
3. [Enabling Verbose Tracing](#enabling-verbose-tracing)
4. [Debug Endpoints and HTTP Logging](#debug-endpoints-and-http-logging)
5. [Tracing Message Flows](#tracing-message-flows)
6. [Common Debugging Scenarios](#common-debugging-scenarios)
7. [Analyzing Log Output](#analyzing-log-output)
8. [Best Practices](#best-practices)
9. [Conclusion](#conclusion)

## Introduction
This document provides comprehensive guidance on debugging techniques and logging infrastructure in Crush. It covers the logging system architecture, configuration of verbose tracing for various subsystems, use of debug endpoints, message flow tracing, and troubleshooting common issues. The documentation is designed to help developers effectively diagnose problems, understand system behavior, and maintain application stability.

## Logging System Architecture

The logging infrastructure in Crush is built around the `slog` package with structured JSON logging. The core logging functionality is implemented in `internal/log/log.go`, which provides a centralized logging system with log rotation and panic recovery capabilities.

The logging system uses `lumberjack.Logger` for automatic log file rotation based on size (10MB maximum) and retention (30 days). Logs are written in JSON format to ensure structured data that can be easily parsed and analyzed. The system supports different log levels, with INFO as the default and DEBUG available for more detailed tracing.

```mermaid
classDiagram
class Setup {
+Setup(logFile string, debug bool)
+Initialized() bool
+RecoverPanic(name string, cleanup func())
}
class Logger {
-logRotator *lumberjack.Logger
-level slog.Level
-logger *slog.JSONHandler
}
Setup --> Logger : "configures"
```

**Diagram sources**
- [internal/log/log.go](file://internal/log/log.go#L20-L43)

**Section sources**
- [internal/log/log.go](file://internal/log/log.go#L1-L70)

## Enabling Verbose Tracing

Crush provides granular control over debugging output through configuration flags. The primary mechanism for enabling verbose tracing is through the `Debug` and `DebugLSP` options in the configuration.

The `Debug` flag enables general debug logging across the application, while `DebugLSP` specifically enables detailed tracing for Language Server Protocol (LSP) servers. These options are defined in the `Options` struct within `internal/config/config.go`.

```mermaid
classDiagram
class Options {
+Debug bool
+DebugLSP bool
+DisableAutoSummarize bool
+DataDirectory string
}
class Config {
+Models map[SelectedModelType]SelectedModel
+Providers *csync.Map[string, ProviderConfig]
+MCP MCPs
+LSP LSPs
+Options *Options
+Permissions *Permissions
}
Config --> Options : "contains"
```

**Diagram sources**
- [internal/config/config.go](file://internal/config/config.go#L138-L145)

**Section sources**
- [internal/config/config.go](file://internal/config/config.go#L138-L145)

To enable verbose tracing for different subsystems:

1. **General Debugging**: Set `debug: true` in the configuration to enable DEBUG level logging across all components.

2. **LSP Debugging**: Set `debug_lsp: true` to enable detailed tracing of LSP server interactions, including file watcher registrations and server readiness checks.

3. **HTTP Debugging**: When debug mode is enabled, HTTP client requests and responses are automatically logged with full details.

4. **Agent Execution**: Debug output for agent tool execution can be enabled through the general debug flag, providing insights into tool calls and results.

## Debug Endpoints and HTTP Logging

The HTTP logging middleware in `internal/log/http.go` provides comprehensive inspection of API traffic. This middleware wraps HTTP clients and logs all requests and responses when debug mode is active.

The `NewHTTPClient` function creates an HTTP client that uses `HTTPRoundTripLogger` as its transport when debug mode is enabled. This logger intercepts all HTTP requests and responses, capturing method, URL, headers, body content, and timing information.

```mermaid
sequenceDiagram
participant Client as "HTTP Client"
participant Logger as "HTTPRoundTripLogger"
participant Transport as "DefaultTransport"
participant Server as "Remote Server"
Client->>Logger : RoundTrip(request)
Logger->>Logger : Log request details
Logger->>Transport : RoundTrip(request)
Transport->>Server : Send request
Server-->>Transport : Response
Transport-->>Logger : Response
Logger->>Logger : Log response details
Logger-->>Client : Response
```

**Diagram sources**
- [internal/log/http.go](file://internal/log/http.go#L15-L23)

**Section sources**
- [internal/log/http.go](file://internal/log/http.go#L1-L129)

Key features of the HTTP logging system:

- **Request Logging**: Logs HTTP method, URL, headers, and body content
- **Response Logging**: Logs status code, headers, body content, and duration
- **Sensitive Data Protection**: Automatically redacts sensitive headers like Authorization, API keys, tokens, and secrets
- **JSON Formatting**: Attempts to compact JSON bodies for cleaner log output
- **Error Handling**: Logs errors during request processing and body reading

The `formatHeaders` function specifically filters out sensitive information from logged headers, replacing values of headers containing "authorization", "api-key", "token", or "secret" with "[REDACTED]".

## Tracing Message Flows

Crush implements comprehensive message flow tracing between agents, tools, and the TUI interface. This tracing capability is essential for understanding the interaction between different components and diagnosing issues in the agent execution pipeline.

The LSP subsystem provides detailed tracing of server initialization and file operations. When `DebugLSP` is enabled, the system logs detailed information about:
- LSP server startup and initialization
- File watcher registrations
- Server readiness checks
- Diagnostic updates
- File open/close operations

```mermaid
sequenceDiagram
participant TUI as "TUI Interface"
participant Agent as "Agent"
participant Tool as "Tool"
participant LSP as "LSP Server"
TUI->>Agent : User request
Agent->>Tool : Execute tool call
Tool->>LSP : Request diagnostics
LSP-->>Tool : Return diagnostics
Tool-->>Agent : Return result
Agent-->>TUI : Display result
```

**Diagram sources**
- [internal/lsp/client.go](file://internal/lsp/client.go#L112-L127)
- [internal/llm/tools/diagnostics.go](file://internal/llm/tools/diagnostics.go#L72-L92)

**Section sources**
- [internal/lsp/client.go](file://internal/lsp/client.go#L1-L800)
- [internal/lsp/watcher/watcher.go](file://internal/lsp/watcher/watcher.go#L1-L978)

The TUI interface visualizes LSP server states and diagnostic information, providing real-time feedback on server status and error counts. This visualization helps users quickly identify issues with language servers.

## Common Debugging Scenarios

### Failed Tool Execution
When a tool fails to execute, follow these steps:

1. Check the log level and ensure debug mode is enabled to get detailed output
2. Look for error messages related to the specific tool in the logs
3. Verify that the tool is properly configured in the permissions system
4. Check for any file permission or access issues
5. Examine the tool's input parameters for correctness

The system logs detailed information about tool execution, including the command being executed, arguments, and any error output.

### LSP Connection Errors
For LSP connection issues:

1. Enable `debug_lsp` in the configuration
2. Check the logs for LSP server startup messages
3. Verify that the LSP server command and arguments are correct
4. Ensure required configuration files are present (e.g., tsconfig.json for TypeScript servers)
5. Check file permissions and workspace directory access

The LSP client automatically attempts to restart failed servers, with restart attempts logged for troubleshooting.

### Configuration Loading Problems
When configuration fails to load:

1. Verify the configuration file path and permissions
2. Check for JSON syntax errors in the configuration file
3. Ensure all required fields are present
4. Validate that environment variables are properly resolved
5. Check for circular dependencies in configuration references

The configuration system logs detailed error messages when configuration loading fails, including the specific error and file location.

## Analyzing Log Output

Effective log analysis is crucial for diagnosing issues in Crush. The structured JSON format allows for easy parsing and filtering of log entries.

### Permission Issues
Look for log entries containing "permission" or "access denied" messages. These typically indicate:
- Missing file or directory permissions
- Insufficient system privileges
- Security policy restrictions
- Incorrect ownership of files

Example log pattern:
```
{"level":"ERROR","msg":"Failed to read file","error":"permission denied","file":"/path/to/file"}
```

### Network Timeouts
Network timeout issues are indicated by:
- "context deadline exceeded" errors
- "connection timeout" messages
- HTTP 5xx status codes
- Retry attempts in logs

Check for:
- Network connectivity issues
- Server availability
- Firewall restrictions
- DNS resolution problems

### Database Errors
Database errors typically show:
- Connection failures
- Query timeouts
- Schema mismatch errors
- Constraint violations

Look for SQL-related error messages and check database connectivity and configuration.

## Best Practices

### Securing Sensitive Information
The logging system automatically redacts sensitive information from HTTP headers, but additional precautions should be taken:

1. Never log complete API keys, passwords, or tokens
2. Use environment variables for sensitive configuration
3. Implement proper access controls for log files
4. Regularly rotate and archive log files
5. Use encrypted storage for log files when possible

### Using Log Filtering
Effective log filtering helps focus troubleshooting efforts:

1. Use log levels appropriately (INFO for normal operation, DEBUG for detailed tracing)
2. Filter logs by component (LSP, HTTP, agent) when investigating specific issues
3. Use timestamp-based filtering to isolate events during specific time periods
4. Search for specific error codes or message patterns
5. Combine multiple filters to narrow down issues

### Performance Considerations
When using verbose logging:

1. Enable debug logging only when needed for troubleshooting
2. Be aware that excessive logging can impact performance
3. Use log rotation to prevent disk space issues
4. Monitor log file sizes in production environments
5. Consider sampling or rate-limiting debug logs in high-traffic scenarios

## Conclusion
The debugging and logging infrastructure in Crush provides comprehensive tools for monitoring, troubleshooting, and maintaining the application. By understanding the logging architecture, enabling appropriate tracing levels, and effectively analyzing log output, developers can quickly diagnose and resolve issues. The combination of structured logging, detailed subsystem tracing, and secure information handling creates a robust foundation for maintaining application reliability and performance.
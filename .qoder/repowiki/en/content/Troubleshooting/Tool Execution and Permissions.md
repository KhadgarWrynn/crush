# Tool Execution and Permissions

<cite>
**Referenced Files in This Document**   
- [permission.go](file://internal/permission/permission.go)
- [bash.go](file://internal/llm/tools/bash.go)
- [edit.go](file://internal/llm/tools/edit.go)
- [grep.go](file://internal/llm/tools/grep.go)
- [shell.go](file://internal/shell/shell.go)
- [persistent.go](file://internal/shell/persistent.go)
- [README.md](file://README.md)
- [crush.json](file://crush.json)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Permission System Architecture](#permission-system-architecture)
3. [Tool Execution Flow](#tool-execution-flow)
4. [Common Execution Errors](#common-execution-errors)
5. [Debugging and Logging](#debugging-and-logging)
6. [Platform-Specific Considerations](#platform-specific-considerations)
7. [Configuration and Auto-Approval](#configuration-and-auto-approval)
8. [Security and Command Restrictions](#security-and-command-restrictions)

## Introduction

This document provides comprehensive guidance on diagnosing and resolving tool execution failures and permission system issues in the Crush application. It covers scenarios where tools like 'edit', 'bash', or 'grep' are blocked due to permission settings, explains how to interpret permission prompts, and details configuration options for auto-approval in YOLO mode. The document also addresses common execution errors, tool output capturing, exit code handling, and platform-specific behavior differences.

**Section sources**
- [README.md](file://README.md#L1-L496)

## Permission System Architecture

The permission system in Crush is designed to provide secure execution of tools while maintaining user control over potentially dangerous operations. The system is implemented through the `permissionService` struct which manages permission requests, grants, and denials.

The permission service operates on several key principles:
- **Session-based permissions**: Permissions can be granted for specific sessions
- **Persistent permissions**: Users can grant persistent permissions for specific tool actions
- **Skip mode**: The system can be configured to skip all permission requests
- **Allowed tools list**: Specific tools can be pre-approved through configuration

The service uses a pub/sub pattern to communicate permission requests and notifications between components. Each permission request contains detailed information about the tool call, including the session ID, tool name, action, and parameters.

```mermaid
classDiagram
class PermissionRequest {
+string ID
+string SessionID
+string ToolCallID
+string ToolName
+string Description
+string Action
+any Params
+string Path
}
class PermissionNotification {
+string ToolCallID
+bool Granted
+bool Denied
}
class Service {
+Subscribe(ctx context.Context) <-chan PermissionRequest
+GrantPersistent(permission PermissionRequest)
+Grant(permission PermissionRequest)
+Deny(permission PermissionRequest)
+Request(opts CreatePermissionRequest) bool
+AutoApproveSession(sessionID string)
+SetSkipRequests(skip bool)
+SkipRequests() bool
}
class permissionService {
-Broker[PermissionRequest]
-notificationBroker Broker[PermissionNotification]
-workingDir string
-sessionPermissions []PermissionRequest
-pendingRequests Map[string, chan bool]
-autoApproveSessions map[string]bool
-skip bool
-allowedTools []string
}
Service <|-- permissionService
```

**Diagram sources**
- [permission.go](file://internal/permission/permission.go#L45-L53)

**Section sources**
- [permission.go](file://internal/permission/permission.go#L1-L235)

## Tool Execution Flow

The tool execution flow in Crush follows a consistent pattern across different tools, with specific implementations for each tool type. The flow begins with a tool call from the LLM, proceeds through permission validation, and ends with command execution and response generation.

For the bash tool, the execution flow includes:
1. Parameter validation and timeout configuration
2. Permission request for non-read-only commands
3. Command execution through the persistent shell
4. Output processing and truncation
5. Response generation with metadata

The edit tool follows a similar flow but with additional file system operations:
1. File path validation and absolute path resolution
2. Permission request for write operations
3. File content modification with context verification
4. LSP diagnostics update after modification
5. Response generation with diff information

```mermaid
sequenceDiagram
participant LLM as LLM Agent
participant Tool as Tool
participant Permission as Permission Service
participant Shell as Persistent Shell
participant FS as File System
LLM->>Tool : ToolCall with parameters
Tool->>Permission : Request permission
alt Permission required
Permission-->>LLM : Prompt user
LLM->>Permission : Grant/Deny
end
Permission-->>Tool : Permission granted
Tool->>Shell : Execute command
Shell->>FS : File operations
FS-->>Shell : Results
Shell-->>Tool : Command output
Tool-->>LLM : ToolResponse with metadata
```

**Diagram sources**
- [bash.go](file://internal/llm/tools/bash.go#L307-L470)
- [edit.go](file://internal/llm/tools/edit.go#L146-L538)

**Section sources**
- [bash.go](file://internal/llm/tools/bash.go#L1-L470)
- [edit.go](file://internal/llm/tools/edit.go#L1-L538)

## Common Execution Errors

Tool execution failures can occur due to various reasons, including command not found, file access denied, and shell execution failures. Understanding these errors and their root causes is essential for effective debugging.

### Command Not Found Errors

When a command is not found, the error typically originates from the shell execution layer. This can happen when:
- The command is not installed on the system
- The command is not in the system PATH
- The command is blocked by security restrictions

The bash tool handles these errors by capturing both stdout and stderr, with specific error messages indicating the nature of the failure.

### File Access Denied Errors

File access issues occur when the application lacks sufficient permissions to read or write files. The edit tool specifically checks for:
- File existence before modification
- Directory permissions for new file creation
- File modification time vs. last read time to prevent overwriting changes

### Shell Execution Failures

Shell execution failures can result from:
- Context cancellation or timeout
- Invalid command syntax
- Blocked commands due to security policies

The shell package provides specific functions to handle these cases:
- `IsInterrupt()` to detect context cancellation
- `ExitCode()` to extract the exit code from execution errors
- Command blocking mechanisms to prevent dangerous operations

```mermaid
flowchart TD
Start([Tool Execution]) --> ValidateInput["Validate Input Parameters"]
ValidateInput --> CheckPermission["Check Permission Status"]
CheckPermission --> PermissionRequired{"Permission Required?"}
PermissionRequired --> |Yes| RequestPermission["Request User Permission"]
PermissionRequired --> |No| ExecuteCommand["Execute Command"]
RequestPermission --> UserResponse{"User Grants Permission?"}
UserResponse --> |No| ReturnError["Return Permission Denied"]
UserResponse --> |Yes| ExecuteCommand
ExecuteCommand --> CommandSuccess{"Command Successful?"}
CommandSuccess --> |No| HandleExecutionError["Handle Execution Error"]
CommandSuccess --> |Yes| ProcessOutput["Process Command Output"]
HandleExecutionError --> CheckErrorType["Check Error Type"]
CheckErrorType --> |Context Cancelled| ReturnTimeout["Return Timeout Error"]
CheckErrorType --> |Exit Code != 0| ReturnExitCode["Return with Exit Code"]
CheckErrorType --> |Blocked Command| ReturnBlocked["Return Blocked Command Error"]
ProcessOutput --> TruncateOutput["Truncate Output if Necessary"]
TruncateOutput --> ReturnSuccess["Return Success Response"]
ReturnError --> End([Function Exit])
ReturnTimeout --> End
ReturnExitCode --> End
ReturnBlocked --> End
ReturnSuccess --> End
```

**Diagram sources**
- [bash.go](file://internal/llm/tools/bash.go#L340-L470)
- [shell.go](file://internal/shell/shell.go#L99-L277)

**Section sources**
- [bash.go](file://internal/llm/tools/bash.go#L340-L470)
- [shell.go](file://internal/shell/shell.go#L99-L277)

## Debugging and Logging

Effective debugging of tool execution issues requires understanding the available logging mechanisms and how to enable verbose output.

### Log Configuration

Crush provides several ways to access logs:
- CLI commands to view recent logs
- Debug flag for increased verbosity
- Configuration file options for persistent debug settings

The logs are stored in `./.crush/logs/crush.log` relative to the project directory and can be accessed using the `crush logs` command with various options:
- `--tail N` to show the last N lines
- `--follow` to stream logs in real-time

### Verbose Logging

To enable verbose logging, users can:
1. Run Crush with the `--debug` flag
2. Set `"debug": true` in the configuration file
3. Enable LSP-specific debugging with `"debug_lsp": true`

This increases the detail level of logs, including shell command execution details and permission request flows.

**Section sources**
- [README.md](file://README.md#L442-L471)

## Platform-Specific Considerations

Crush supports multiple platforms including macOS, Linux, Windows (PowerShell and WSL), FreeBSD, OpenBSD, and NetBSD. This requires special considerations for path resolution, line endings, and shell compatibility.

### Path Resolution

The application handles path resolution differences across platforms:
- Forward slashes (/) are used as path separators even on Windows
- Absolute paths are required for file operations
- Working directory is tracked and updated after shell commands

### Line Ending Handling

The edit tool automatically handles line ending differences:
- Files are converted to Unix line endings (\n) for processing
- Windows line endings (\r\n) are restored when writing files
- This ensures consistent behavior across platforms

### Shell Compatibility

The shell package provides cross-platform compatibility by:
- Using POSIX shell emulation (mvdan/sh) on all platforms
- Maintaining a persistent shell session across commands
- Preserving shell state (environment variables, current directory)

```mermaid
classDiagram
class Shell {
+string cwd
+[]string env
+SetWorkingDir(dir string) error
+GetWorkingDir() string
+SetEnv(key, value string)
+GetEnv() []string
+Exec(ctx context.Context, command string) (stdout, stderr string, err error)
}
class PersistentShell {
+GetPersistentShell(workingDir string) *Shell
+SetBlockFuncs(blockFuncs []BlockFunc)
}
class BlockFunc {
+CommandsBlocker(cmds []string) BlockFunc
+ArgumentsBlocker(cmd string, args []string, flags []string) BlockFunc
}
Shell <|-- PersistentShell
PersistentShell --> BlockFunc
```

**Diagram sources**
- [shell.go](file://internal/shell/shell.go#L52-L277)
- [persistent.go](file://internal/shell/persistent.go)

**Section sources**
- [shell.go](file://internal/shell/shell.go#L1-L277)
- [edit.go](file://internal/llm/tools/edit.go#L98-L102)

## Configuration and Auto-Approval

The permission system can be configured to reduce friction during development while maintaining security.

### Allowed Tools Configuration

Users can pre-approve specific tools by adding them to the `allowed_tools` list in the configuration file:

```json
{
  "permissions": {
    "allowed_tools": [
      "view",
      "ls",
      "grep",
      "edit",
      "mcp_context7_get-library-doc"
    ]
  }
}
```

This allows the specified tools to execute without prompting for permission.

### YOLO Mode

For development purposes, users can skip all permission prompts by:
1. Running Crush with the `--yolo` flag
2. Setting `skip: true` when creating the permission service

This mode should be used with extreme caution as it bypasses all security checks.

### Session Auto-Approval

The system supports auto-approving all tools for a specific session:
- Call `AutoApproveSession(sessionID)` to enable auto-approval
- All subsequent tool calls in that session will be automatically approved
- This is useful for automated workflows or trusted sessions

**Section sources**
- [README.md](file://README.md#L249-L270)
- [permission.go](file://internal/permission/permission.go#L222-L233)

## Security and Command Restrictions

Crush implements multiple layers of security to prevent potentially dangerous operations.

### Banned Commands

The bash tool maintains a list of banned commands that are blocked for security reasons:
- Network/download tools (curl, wget, scp, ssh)
- System administration commands (sudo, su, systemctl)
- Package managers (apt, yum, pacman, npm)
- System modification tools (fdisk, mkfs, mount)

These commands are blocked to prevent:
- Unauthorized network access
- System modification
- Package installation
- Privilege escalation

### Command Blocking Mechanisms

The system uses multiple blocking mechanisms:
- `CommandsBlocker` - Blocks exact command matches
- `ArgumentsBlocker` - Blocks specific command arguments or flags
- Context-based blocking - Prevents dangerous operations based on context

For example, package manager installations are blocked even if the base command is allowed:
- `npm install --global` is blocked
- `apt install` is blocked
- `go install` is blocked

### Read-Only Command Detection

The system distinguishes between read-only and write operations:
- Safe read-only commands are automatically approved
- Commands like `ls`, `grep`, `cat` are considered safe
- Other commands require explicit permission

This reduces friction for common read operations while maintaining security for potentially dangerous operations.

```mermaid
flowchart TD
Command["Command Execution"] --> CheckType["Check Command Type"]
CheckType --> |Read-only| AutoApprove["Auto-approve"]
CheckType --> |Write operation| CheckAllowed["Check Allowed Tools"]
CheckAllowed --> |In allowed list| AutoApprove
CheckAllowed --> |Not allowed| CheckSession["Check Session Approval"]
CheckSession --> |Session auto-approved| AutoApprove
CheckSession --> |Not approved| PromptUser["Prompt User for Permission"]
PromptUser --> UserDecision{"User Grants Permission?"}
UserDecision --> |Yes| Execute["Execute Command"]
UserDecision --> |No| Deny["Deny Execution"]
AutoApprove --> Execute
Execute --> Complete["Command Complete"]
Deny --> Complete
```

**Diagram sources**
- [bash.go](file://internal/llm/tools/bash.go#L44-L115)
- [shell.go](file://internal/shell/shell.go#L160-L193)

**Section sources**
- [bash.go](file://internal/llm/tools/bash.go#L44-L115)
- [shell.go](file://internal/shell/shell.go#L160-L193)
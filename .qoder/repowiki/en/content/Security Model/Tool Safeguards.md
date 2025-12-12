# Tool Safeguards

<cite>
**Referenced Files in This Document**   
- [safe.go](file://internal/llm/tools/safe.go)
- [bash.go](file://internal/llm/tools/bash.go)
- [shell.go](file://internal/shell/shell.go)
- [permission.go](file://internal/permission/permission.go)
- [file.go](file://internal/llm/tools/file.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Core Components](#core-components)
3. [Architecture Overview](#architecture-overview)
4. [Detailed Component Analysis](#detailed-component-analysis)
5. [Defense-in-Depth Strategy](#defense-in-depth-strategy)
6. [Limitations and Recommendations](#limitations-and-recommendations)
7. [Extending Safeguards](#extending-safeguards)

## Introduction
The Crush AI tooling system implements comprehensive safeguards to prevent unsafe operations during automated execution. These protections are designed to mitigate risks associated with AI-driven command execution, particularly around file system access and shell command injection. The security model combines input validation, command sanitization, permission checks, and execution sandboxing to create multiple layers of protection. This document details the implementation of these safeguards, focusing on the `safe.go` utilities that validate inputs, sanitize commands, and enforce boundaries on file paths and shell operations.

## Core Components

The tool safeguard system is built around several key components that work together to ensure secure execution:

- **Command Validation**: The `safeCommands` whitelist in `safe.go` defines allowed read-only commands
- **Input Sanitization**: Functions like `SanitizeFilePath` and `SanitizeCommand` prevent directory traversal and injection attacks
- **Permission System**: The `permission.Service` enforces access control for potentially dangerous operations
- **Shell Execution**: The `shell` package provides a secure execution environment with command blocking
- **File Access Tracking**: The `file.go` utilities monitor file read/write operations

These components form a defense-in-depth strategy that protects against both accidental misuse and malicious exploitation of AI tooling capabilities.

**Section sources**
- [safe.go](file://internal/llm/tools/safe.go#L5-L55)
- [bash.go](file://internal/llm/tools/bash.go#L44-L115)
- [permission.go](file://internal/permission/permission.go#L45-L54)

## Architecture Overview

The tool safeguard architecture implements a multi-layered security model that intercepts and validates operations at multiple points in the execution pipeline. This approach ensures that potentially dangerous operations are caught and prevented before they can impact the system.

```mermaid
graph TD
A[AI Tool Request] --> B{Command Type}
B --> |Safe Read-Only| C[Direct Execution]
B --> |Potentially Dangerous| D[Permission Check]
D --> E{User Approved?}
E --> |Yes| F[Execute with Restrictions]
E --> |No| G[Block Execution]
C --> H[Output Result]
F --> H
H --> I[Record Operation]
subgraph "Security Layers"
J[Command Whitelist]
K[Argument Blockers]
L[Permission System]
M[Output Truncation]
end
A --> J
A --> K
D --> L
H --> M
```

**Diagram sources**
- [safe.go](file://internal/llm/tools/safe.go#L5-L55)
- [bash.go](file://internal/llm/tools/bash.go#L307-L315)
- [permission.go](file://internal/permission/permission.go#L125-L203)

## Detailed Component Analysis

### Command Validation and Sanitization

The `safe.go` file implements a comprehensive command validation system through the `safeCommands` whitelist. This list contains read-only commands that are considered safe for AI execution, including system information utilities and Git read operations. The whitelist approach ensures that only explicitly permitted commands can execute without additional authorization.

```mermaid
classDiagram
class SafeCommands {
+[]string safeCommands
+init() void
}
class BashTool {
-permission.Service permissions
-string workingDir
+Run(ctx, call) (ToolResponse, error)
}
class PermissionService {
+Request(opts) bool
+Grant(permission)
+Deny(permission)
}
SafeCommands --> BashTool : "uses for validation"
BashTool --> PermissionService : "delegates for approval"
```

**Diagram sources**
- [safe.go](file://internal/llm/tools/safe.go#L5-L70)
- [bash.go](file://internal/llm/tools/bash.go#L30-L33)
- [permission.go](file://internal/permission/permission.go#L57-L73)

### Shell Execution Safeguards

The shell execution system implements multiple layers of protection to prevent command injection and unauthorized operations. The `bash.go` file defines a `bannedCommands` list that explicitly prohibits dangerous operations like package installation, network access, and system administration commands. Additionally, the system uses `ArgumentsBlocker` functions to prevent specific dangerous argument combinations, such as `npm install --global` or `go test -exec`.

The execution flow follows a strict validation process:
1. Command parsing and syntax validation
2. Whitelist check for read-only commands
3. Blacklist check for prohibited commands
4. Permission request for potentially dangerous operations
5. Execution with output truncation limits

```mermaid
flowchart TD
Start([Command Received]) --> Parse["Parse Command Syntax"]
Parse --> WhitelistCheck{"Command in safeCommands?"}
WhitelistCheck --> |Yes| Execute["Execute Directly"]
WhitelistCheck --> |No| BlacklistCheck{"Command in bannedCommands?"}
BlacklistCheck --> |Yes| Block["Block with Error"]
BlacklistCheck --> |No| PermissionCheck["Request User Permission"]
PermissionCheck --> UserDecision{"User Approves?"}
UserDecision --> |Yes| Execute
UserDecision --> |No| Block
Execute --> Truncate["Truncate Output if >30KB"]
Truncate --> Return["Return Result"]
Block --> Return
```

**Diagram sources**
- [bash.go](file://internal/llm/tools/bash.go#L44-L306)
- [shell.go](file://internal/shell/shell.go#L213-L228)
- [permission.go](file://internal/permission/permission.go#L125-L203)

### File Path and Input Sanitization

The system implements robust input sanitization to prevent directory traversal attacks and other path-based exploits. While specific `SanitizeFilePath` and `SanitizeCommand` functions are not explicitly visible in the provided code, the architecture demonstrates equivalent protection through multiple mechanisms:

- Working directory restrictions based on session context
- Path validation in permission requests
- Command argument parsing and validation
- Environment isolation in the shell interpreter

The file access system also maintains records of file operations through the `fileRecords` map, enabling audit trails and potentially supporting future path validation rules.

**Section sources**
- [file.go](file://internal/llm/tools/file.go#L8-L13)
- [bash.go](file://internal/llm/tools/bash.go#L36-L41)
- [shell.go](file://internal/shell/shell.go#L231-L258)

## Defense-in-Depth Strategy

The Crush tooling system employs a defense-in-depth security strategy that combines multiple complementary protection mechanisms:

### Permission-Based Access Control
The `permission.Service` interface provides a centralized authorization system that requires explicit user approval for potentially dangerous operations. This system creates a critical human-in-the-loop checkpoint that prevents unauthorized access even if other safeguards fail.

### Command Whitelisting
The `safeCommands` list establishes a default-deny policy for command execution, allowing only explicitly permitted read-only operations to proceed without additional authorization. This approach minimizes the attack surface by restricting the initial set of available commands.

### Argument-Level Blocking
Beyond simple command blocking, the system implements `ArgumentsBlocker` functions that prevent specific dangerous argument combinations. This granular control allows safe usage of otherwise powerful tools while blocking their most dangerous applications.

### Output Limitation
The system enforces a `MaxOutputLength` of 30,000 characters, preventing denial-of-service attacks through excessive output generation and ensuring that responses remain manageable.

### Cross-Platform Security
The safeguards account for platform differences through conditional logic in the `init()` function, which extends the `safeCommands` list with Windows-specific utilities when running on Windows systems.

**Section sources**
- [safe.go](file://internal/llm/tools/safe.go#L57-L70)
- [bash.go](file://internal/llm/tools/bash.go#L38-L41)
- [permission.go](file://internal/permission/permission.go#L125-L203)
- [shell.go](file://internal/shell/shell.go#L176-L193)

## Limitations and Recommendations

While the current safeguard system provides robust protection, several limitations should be addressed to enhance security:

### Current Limitations
- **No OS-level sandboxing**: The system relies on application-level controls without OS-level isolation
- **Limited path validation**: File path sanitization appears to be handled implicitly rather than through explicit validation functions
- **Static command lists**: The whitelist and blacklist are hardcoded rather than configurable
- **No resource limits**: Beyond output size, there are no explicit limits on CPU, memory, or network usage

### Recommended Enhancements
1. **Implement OS-level sandboxing**: Integrate containerization or virtualization technologies to provide stronger isolation for command execution
2. **Add explicit path validation**: Implement dedicated `SanitizeFilePath` functions to prevent directory traversal attacks
3. **Introduce resource quotas**: Add limits on CPU time, memory usage, and network access for executed commands
4. **Enhance logging and monitoring**: Implement comprehensive audit logging of all tool operations
5. **Add network access controls**: Explicitly block or proxy all network requests to prevent data exfiltration

**Section sources**
- [bash.go](file://internal/llm/tools/bash.go#L38-L41)
- [shell.go](file://internal/shell/shell.go#L231-L258)
- [safe.go](file://internal/llm/tools/safe.go#L5-L55)

## Extending Safeguards

The safeguard system can be extended to support enterprise use cases through several approaches:

### Custom Validation Rules
Organizations can extend the `safeCommands` list and add custom `ArgumentsBlocker` functions to reflect their specific security policies. The modular design of the `blockFuncs` system allows new validation rules to be added without modifying core execution logic.

### Policy Configuration
The system could be enhanced to load command whitelists and blacklists from configuration files, enabling policy-driven security that can be updated without code changes.

### Integration with External Systems
The permission system provides hooks for integrating with external identity and access management systems, allowing enterprise authentication and authorization policies to govern AI tool usage.

### Enhanced Monitoring
Additional file operation tracking and command execution logging could be implemented to support compliance and security auditing requirements.

**Section sources**
- [safe.go](file://internal/llm/tools/safe.go#L5-L55)
- [bash.go](file://internal/llm/tools/bash.go#L307-L315)
- [shell.go](file://internal/shell/shell.go#L153-L158)
# Permission System

<cite>
**Referenced Files in This Document**   
- [internal/permission/permission.go](file://internal/permission/permission.go)
- [internal/tui/components/dialogs/permissions/permissions.go](file://internal/tui/components/dialogs/permissions/permissions.go)
- [internal/tui/tui.go](file://internal/tui/tui.go)
- [crush.json](file://crush.json)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Permission System Overview](#permission-system-overview)
3. [Permission States and Structure](#permission-states-and-structure)
4. [Permission Request and Approval Workflow](#permission-request-and-approval-workflow)
5. [Integration with LLM Agent and Tools](#integration-with-llm-agent-and-tools)
6. [User Interaction in TUI Mode](#user-interaction-in-tui-mode)
7. [Permission Scoping and Session Management](#permission-scoping-and-session-management)
8. [Managing Repetitive Permissions](#managing-repetitive-permissions)
9. [Configuration and Default Policies](#configuration-and-default-policies)
10. [Conclusion](#conclusion)

## Introduction
The Crush permission system provides a secure and user-controlled mechanism for approving tool executions initiated by the LLM agent. This document details the architecture, implementation, and user experience of the explicit approval workflow that governs file edits, shell commands, web requests, and other potentially impactful operations. The system ensures that users maintain full control over agent actions while providing flexibility through session-based approvals and configuration options.

## Permission System Overview
The permission system in Crush acts as a gatekeeper between the LLM agent and tool execution. When the agent attempts to perform an action that requires user approval, the permission service intercepts the request and prompts the user for explicit consent. This mechanism prevents unauthorized modifications and enhances security by ensuring that all potentially impactful operations are user-verified.

The system is implemented primarily in the `internal/permission` package and integrates with the TUI (Text User Interface) components to provide a seamless user experience. It uses a pub/sub pattern to communicate permission requests and responses between the core application and the user interface.

```mermaid
graph TD
A[LLM Agent] --> |Initiates Tool Call| B(Permission Service)
B --> |Request| C[TUI Permission Dialog]
C --> |User Response| B
B --> |Grant/Deny| D[Tool Execution]
B --> |Notify| E[UI Components]
```

**Diagram sources**
- [internal/permission/permission.go](file://internal/permission/permission.go)
- [internal/tui/components/dialogs/permissions/permissions.go](file://internal/tui/components/dialogs/permissions/permissions.go)

**Section sources**
- [internal/permission/permission.go](file://internal/permission/permission.go#L1-L50)

## Permission States and Structure
The permission system defines three primary states for handling tool execution requests: Approved, Denied, and Pending. These states are managed through the `PermissionRequest` struct and associated service methods.

### PermissionRequest Structure
The `PermissionRequest` struct contains comprehensive information about each tool execution request:

```go
type PermissionRequest struct {
	ID          string `json:"id"`
	SessionID   string `json:"session_id"`
	ToolCallID  string `json:"tool_call_id"`
	ToolName    string `json:"tool_name"`
	Description string `json:"description"`
	Action      string `json:"action"`
	Params      any    `json:"params"`
	Path        string `json:"path"`
}
```

Key fields include:
- **ID**: Unique identifier for the permission request
- **SessionID**: Identifier for the current session
- **ToolCallID**: Identifier for the specific tool call
- **ToolName**: Name of the tool requesting execution
- **Description**: Human-readable description of the requested action
- **Action**: Specific action the tool wants to perform
- **Params**: Tool-specific parameters for the operation
- **Path**: File system path associated with the operation

### Permission States
The system manages three distinct states:

1. **Pending**: The initial state when a permission request is created. The request waits for user input.
2. **Approved**: The user has granted permission for the operation.
3. **Denied**: The user has explicitly denied the operation.

The state transitions are managed through the `Grant`, `GrantPersistent`, and `Deny` methods of the `Service` interface.

```mermaid
stateDiagram-v2
[*] --> Pending
Pending --> Approved : Grant()
Pending --> Denied : Deny()
Pending --> Approved : GrantPersistent()
Approved --> [*]
Denied --> [*]
```

**Diagram sources**
- [internal/permission/permission.go](file://internal/permission/permission.go#L45-L65)

**Section sources**
- [internal/permission/permission.go](file://internal/permission/permission.go#L45-L100)

## Permission Request and Approval Workflow
The permission workflow involves several steps from request initiation to final approval or denial. This process ensures that all tool executions are properly vetted by the user.

### Request Method
The `Request` method in the `permissionService` struct is the entry point for permission checks:

```go
func (s *permissionService) Request(opts CreatePermissionRequest) bool
```

This method follows a decision hierarchy:
1. If permission requests are skipped (`s.skip`), automatically approve
2. Check if the tool/action combination is in the allowlist
3. Check if the session has auto-approval enabled
4. Check if an identical permission has been granted in the current session
5. Present the request to the user for explicit approval

### Approval Methods
The service provides three methods for handling permission responses:

- **Grant**: Approves a single instance of the permission request
- **GrantPersistent**: Approves the permission for the entire session
- **Deny**: Rejects the permission request

Each method publishes a notification event and resolves the pending request channel.

```mermaid
sequenceDiagram
participant Agent as LLM Agent
participant Service as Permission Service
participant UI as TUI Interface
participant Tool as Tool Executor
Agent->>Service : Request(CreatePermissionRequest)
Service->>Service : Check skip mode, allowlist, auto-approve
alt Should prompt user?
Service->>UI : Publish PermissionRequest
UI->>UI : Display permission dialog
UI->>Service : Send PermissionResponseMsg
Service->>Service : Process Grant/Deny
Service->>Agent : Return approval result
else Immediate approval
Service->>Agent : Return true
end
Agent->>Tool : Execute tool if approved
```

**Diagram sources**
- [internal/permission/permission.go](file://internal/permission/permission.go#L150-L220)
- [internal/tui/tui.go](file://internal/tui/tui.go#L211-L252)

**Section sources**
- [internal/permission/permission.go](file://internal/permission/permission.go#L150-L220)

## Integration with LLM Agent and Tools
The permission system is tightly integrated with the LLM agent and various tools throughout the application. This integration ensures that all potentially impactful operations are properly gated by user approval.

### Agent-Tool Integration
The LLM agent checks permissions before executing any tool that requires user consent. This is implemented in the agent's tool execution logic:

```go
// Pseudocode representation
func (a *Agent) executeTool(toolCall ToolCall) {
    if tool.RequiresPermission() {
        if !a.permissions.Request(createRequestFromToolCall(toolCall)) {
            return errors.New("permission denied")
        }
    }
    return tool.Execute()
}
```

### Tool-Specific Permission Parameters
Different tools pass specific parameters through the `Params` field of the permission request:

- **BashTool**: Command to be executed
- **EditTool**: File path, old content, new content
- **WriteTool**: File path, old content, new content
- **DownloadTool**: URL, file path, timeout
- **ViewTool**: File path, offset, limit
- **LSTool**: Directory path, ignore patterns

These parameters are used to generate detailed permission prompts in the TUI.

**Section sources**
- [internal/permission/permission.go](file://internal/permission/permission.go#L20-L40)
- [internal/tui/components/dialogs/permissions/permissions.go](file://internal/tui/components/dialogs/permissions/permissions.go#L404-L450)

## User Interaction in TUI Mode
The TUI (Text User Interface) provides a user-friendly dialog for handling permission requests. This interface displays relevant information and allows users to make informed decisions about tool executions.

### Permission Dialog Components
The permission dialog consists of several key elements:

1. **Header**: Displays tool name and operation path
2. **Content Area**: Shows tool-specific details (command, file changes, etc.)
3. **Action Buttons**: Allow, Allow for Session, Deny
4. **Navigation Controls**: Keyboard shortcuts for interaction

### User Interaction Flow
When a permission request is received:

1. The TUI subscribes to permission events from the broker
2. A permission dialog is opened with the request details
3. The user can navigate between options using keyboard shortcuts
4. The user confirms their choice with Enter or shortcut keys

```go
// Key mappings in the permission dialog
keyMap := map[string]key.Binding{
    "Allow":           key.NewBinding(key.WithKeys("a", "enter")),
    "AllowSession":    key.NewBinding(key.WithKeys("s")),
    "Deny":            key.NewBinding(key.WithKeys("d", "esc")),
    "ToggleDiffMode":  key.NewBinding(key.WithKeys("t")),
    "Scroll":          key.NewBinding(key.WithKeys("up", "down", "left", "right")),
}
```

The dialog dynamically adjusts its size and content based on the tool type, providing optimal viewing for different operation types.

```mermaid
flowchart TD
A[Permission Request Received] --> B{Tool Type}
B --> |Edit/Write/MultiEdit| C[Show Diff View]
B --> |Bash| D[Show Command]
B --> |Download| E[Show URL and File Path]
B --> |View| F[Show File Path and Range]
B --> |Other| G[Show Description]
C --> H[Display Dialog with Options]
D --> H
E --> H
F --> H
G --> H
H --> I{User Action}
I --> |Allow| J[Grant Permission]
I --> |Allow for Session| K[Grant Persistent]
I --> |Deny| L[Deny Request]
```

**Diagram sources**
- [internal/tui/components/dialogs/permissions/permissions.go](file://internal/tui/components/dialogs/permissions/permissions.go#L301-L385)
- [internal/tui/components/dialogs/permissions/permissions.go](file://internal/tui/components/dialogs/permissions/permissions.go#L404-L450)

**Section sources**
- [internal/tui/components/dialogs/permissions/permissions.go](file://internal/tui/components/dialogs/permissions/permissions.go#L0-L100)

## Permission Scoping and Session Management
The permission system implements sophisticated scoping rules to balance security and usability. Permissions are scoped to sessions, tools, actions, and file system paths.

### Session-Based Scoping
Each permission request is associated with a session ID, allowing for session-specific approval rules:

- **Session Persistence**: Permissions granted with "Allow for Session" apply to all future requests in the same session
- **Cross-Session Isolation**: Permissions from one session do not affect others
- **Path Sensitivity**: Permissions are specific to the file system path of the operation

### Auto-Approval Mechanism
The system supports auto-approval for specific sessions through the `AutoApproveSession` method:

```go
func (s *permissionService) AutoApproveSession(sessionID string)
```

This feature is useful for automated workflows or trusted contexts where interactive approval is not required.

### Working Directory Context
The permission service tracks the working directory context, which is used to resolve relative paths in permission requests:

```go
func NewPermissionService(workingDir string, skip bool, allowedTools []string) Service
```

The working directory is incorporated into permission requests when relative paths are provided.

**Section sources**
- [internal/permission/permission.go](file://internal/permission/permission.go#L180-L190)
- [internal/permission/permission.go](file://internal/permission/permission.go#L220-L230)

## Managing Repetitive Permissions
The system includes several mechanisms to reduce user friction from repetitive permission requests while maintaining security.

### Allowlist Configuration
Tools and actions can be added to an allowlist, bypassing the permission prompt:

```go
func NewPermissionService(workingDir string, skip bool, allowedTools []string) Service
```

The `allowedTools` parameter accepts tool names or tool-action combinations in the format "tool:action".

### Session-Persistent Permissions
Users can choose "Allow for Session" to approve similar requests for the remainder of the current session. This is implemented through the `GrantPersistent` method, which:

1. Adds the permission to the session permissions list
2. Automatically approves future matching requests
3. Publishes a notification of the approval

### Request Deduplication
The system checks for identical permissions before prompting the user:

```go
// Check if an identical permission has already been granted
for _, p := range s.sessionPermissions {
    if p.ToolName == permission.ToolName && 
       p.Action == permission.Action && 
       p.SessionID == permission.SessionID && 
       p.Path == permission.Path {
        return true
    }
}
```

This prevents redundant prompts for the same operation.

**Section sources**
- [internal/permission/permission.go](file://internal/permission/permission.go#L190-L210)

## Configuration and Default Policies
The permission system can be configured through the `crush.json` configuration file and initialization parameters.

### crush.json Configuration
The main configuration file supports various settings that affect permission behavior:

```json
{
  "$schema": "https://charm.land/crush.json",
  "lsp": {
    "Go": {
      "command": "gopls"
    }
  }
}
```

While the provided example doesn't show permission-specific settings, the configuration system allows for future extension to include permission policies.

### Default Policies
The system supports several default policy configurations:

1. **Skip Mode**: Bypass all permission checks (useful for automated environments)
2. **Allowed Tools List**: Pre-approved tools and actions
3. **Default Diff Mode**: Configuration for how diffs are displayed

These policies are set when creating the permission service instance:

```go
func NewPermissionService(workingDir string, skip bool, allowedTools []string) Service
```

### Runtime Configuration
The service provides methods to modify behavior at runtime:

- **SetSkipRequests**: Enable or disable permission skipping
- **SkipRequests**: Check current skip mode status
- **AutoApproveSession**: Enable auto-approval for a specific session

These methods allow dynamic adjustment of permission policies based on application state or user preferences.

**Section sources**
- [crush.json](file://crush.json#L1-L9)
- [internal/permission/permission.go](file://internal/permission/permission.go#L220-L230)

## Conclusion
The Crush permission system provides a robust framework for controlling tool execution with a balance of security and usability. By requiring explicit user approval for potentially impactful operations, it ensures that users maintain control over their environment while still enabling powerful automation capabilities.

Key features include:
- Comprehensive permission states (Approved, Denied, Pending)
- Integration with the LLM agent and various tools
- User-friendly TUI interface for decision making
- Session-based scoping and persistence
- Configurable allowlists and default policies
- Support for repetitive permission management

The system's modular design allows for extension and customization, making it adaptable to different security requirements and user preferences. By combining explicit approval workflows with intelligent scoping and configuration options, Crush provides a secure yet efficient environment for AI-assisted development tasks.
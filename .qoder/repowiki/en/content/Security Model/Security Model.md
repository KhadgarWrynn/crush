# Security Model

<cite>
**Referenced Files in This Document**   
- [internal/permission/permission.go](file://internal/permission/permission.go)
- [internal/llm/tools/safe.go](file://internal/llm/tools/safe.go)
- [internal/llm/tools/bash.go](file://internal/llm/tools/bash.go)
- [internal/llm/tools/edit.go](file://internal/llm/tools/edit.go)
- [internal/config/config.go](file://internal/config/config.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Permission Workflow](#permission-workflow)
3. [YOLO Mode and Auto-Approval](#yolo-mode-and-auto-approval)
4. [Permission Registry and Approval States](#permission-registry-and-approval-states)
5. [Input Validation and Command Sanitization](#input-validation-and-command-sanitization)
6. [API Key Security Practices](#api-key-security-practices)
7. [Sandboxing and Execution Controls](#sandboxing-and-execution-controls)
8. [Code Generation and Execution Risks](#code-generation-and-execution-risks)
9. [Security Best Practices](#security-best-practices)
10. [Threat Model and Mitigation](#threat-model-and-mitigation)

## Introduction
The Crush security model implements a comprehensive permission and safety system to protect users from potentially harmful AI-generated actions. This document details the explicit permission workflow, YOLO mode, permission registry, input validation mechanisms, API key security, sandboxing measures, and threat mitigation strategies. The system is designed to balance usability with security, requiring user approval for sensitive operations while allowing automation through configurable safety modes.

**Section sources**
- [internal/permission/permission.go](file://internal/permission/permission.go#L1-L235)
- [internal/llm/tools/safe.go](file://internal/llm/tools/safe.go#L1-L71)

## Permission Workflow
Crush implements an explicit permission workflow that requires user approval before executing potentially dangerous tool operations. When an AI agent requests to execute a tool, the system creates a permission request that must be approved by the user through the interface.

The permission workflow is managed by the `permission.Service` interface, which handles permission requests, grants, and denials. When a tool execution is requested, the system calls the `Request` method with a `CreatePermissionRequest` containing details about the operation:

```go
func (s *permissionService) Request(opts CreatePermissionRequest) bool {
    // Check if requests should be skipped (YOLO mode)
    if s.skip {
        return true
    }
    
    // Check allowlist for specific tool/action combinations
    commandKey := opts.ToolName + ":" + opts.Action
    if slices.Contains(s.allowedTools, commandKey) || slices.Contains(s.allowedTools, opts.ToolName) {
        return true
    }
    
    // Check if session is auto-approved
    s.autoApproveSessionsMu.RLock()
    autoApprove := s.autoApproveSessions[opts.SessionID]
    s.autoApproveSessionsMu.RUnlock()
    
    if autoApprove {
        return true
    }
    
    // Create permission request with unique ID
    permission := PermissionRequest{
        ID:          uuid.New().String(),
        SessionID:   opts.SessionID,
        ToolCallID:  opts.ToolCallID,
        ToolName:    opts.ToolName,
        Description: opts.Description,
        Action:      opts.Action,
        Params:      opts.Params,
    }
    
    // Check if permission was previously granted persistently
    s.sessionPermissionsMu.RLock()
    for _, p := range s.sessionPermissions {
        if p.ToolName == permission.ToolName && p.Action == permission.Action && 
           p.SessionID == permission.SessionID && p.Path == permission.Path {
            s.sessionPermissionsMu.RUnlock()
            return true
        }
    }
    s.sessionPermissionsMu.RUnlock()
    
    // Publish request to UI and wait for user response
    s.activeRequest = &permission
    respCh := make(chan bool, 1)
    s.pendingRequests.Set(permission.ID, respCh)
    defer s.pendingRequests.Del(permission.ID)
    
    s.Publish(pubsub.CreatedEvent, permission)
    return <-respCh
}
```

This workflow ensures that all tool executions are vetted through multiple security layers: explicit user approval, allowlist checks, session-based auto-approval, and persistent permission grants.

**Section sources**
- [internal/permission/permission.go](file://internal/permission/permission.go#L100-L200)

## YOLO Mode and Auto-Approval
Crush provides a "YOLO mode" (You Only Live Once) that allows automated tool acceptance for users who prefer reduced friction at the cost of security oversight. This mode is controlled by the `SkipRequests` flag in the permission service and the `SkipRequests` field in the configuration's `Permissions` struct.

```mermaid
flowchart TD
Start([Tool Execution Request]) --> CheckYOLO["Check YOLO Mode (SkipRequests)"]
CheckYOLO --> |Enabled| AutoApprove["Auto-Approve Request"]
CheckYOLO --> |Disabled| CheckAllowlist["Check Allowed Tools"]
CheckAllowlist --> |Match| AutoApprove
CheckAllowlist --> |No Match| CheckSession["Check Session Auto-Approval"]
CheckSession --> |Auto-Approved| AutoApprove
CheckSession --> |Not Approved| ShowUI["Show Permission Dialog in UI"]
ShowUI --> WaitForUser["Wait for User Response"]
WaitForUser --> |Granted| Approve["Approve Request"]
WaitForUser --> |Denied| Deny["Deny Request"]
AutoApprove --> Success["Execution Proceeds"]
Approve --> Success
Deny --> Fail["Execution Blocked"]
```

**Diagram sources**
- [internal/permission/permission.go](file://internal/permission/permission.go#L150-L180)
- [internal/config/config.go](file://internal/config/config.go#L150-L170)

**Section sources**
- [internal/permission/permission.go](file://internal/permission/permission.go#L150-L200)
- [internal/config/config.go](file://internal/config/config.go#L150-L170)

The YOLO mode can be enabled programmatically through the `SetSkipRequests` method:

```go
func (s *permissionService) SetSkipRequests(skip bool) {
    s.skip = skip
}
```

Additionally, specific sessions can be auto-approved using the `AutoApproveSession` method, which is useful for trusted workflows or automated testing scenarios:

```go
func (s *permissionService) AutoApproveSession(sessionID string) {
    s.autoApproveSessionsMu.Lock()
    s.autoApproveSessions[sessionID] = true
    s.autoApproveSessionsMu.Unlock()
}
```

## Permission Registry and Approval States
The permission system maintains a registry of approved permissions through the `sessionPermissions` slice in the `permissionService` struct. This registry stores permissions that have been granted persistently, allowing repeated execution of the same tool operations without repeated prompts.

```go
type permissionService struct {
    // ... other fields
    sessionPermissions    []PermissionRequest
    sessionPermissionsMu  sync.RWMutex
    // ... other fields
}
```

When a user grants persistent permission using `GrantPersistent`, the request is added to this registry:

```go
func (s *permissionService) GrantPersistent(permission PermissionRequest) {
    s.notificationBroker.Publish(pubsub.CreatedEvent, PermissionNotification{
        ToolCallID: permission.ToolCallID,
        Granted:    true,
    })
    respCh, ok := s.pendingRequests.Get(permission.ID)
    if ok {
        respCh <- true
    }

    s.sessionPermissionsMu.Lock()
    s.sessionPermissions = append(s.sessionPermissions, permission)
    s.sessionPermissionsMu.Unlock()

    if s.activeRequest != nil && s.activeRequest.ID == permission.ID {
        s.activeRequest = nil
    }
}
```

The system also supports non-persistent grants through the `Grant` method, which approves the current request without adding it to the persistent registry. This allows fine-grained control over permission duration and scope.

Permission states are tracked through three primary mechanisms:
1. **Active Request**: The currently pending permission request
2. **Pending Requests**: A map of request IDs to response channels
3. **Session Permissions**: A registry of persistently granted permissions

This multi-layered approach ensures that permissions are properly tracked and enforced across different contexts and timeframes.

**Section sources**
- [internal/permission/permission.go](file://internal/permission/permission.go#L50-L100)

## Input Validation and Command Sanitization
Crush implements robust input validation and command sanitization through the `safe.go` utilities and tool-specific validation logic. The system maintains a whitelist of safe commands that can be executed without explicit permission prompts.

```go
var safeCommands = []string{
    // Bash builtins and core utils
    "cal", "date", "df", "du", "echo", "env", "free", "groups", "hostname",
    "id", "kill", "killall", "ls", "nice", "nohup", "printenv", "ps", "pwd",
    "set", "time", "timeout", "top", "type", "uname", "unset", "uptime",
    "whatis", "whereis", "which", "whoami",
    
    // Git read-only commands
    "git blame", "git branch", "git config --get", "git config --list",
    "git describe", "git diff", "git grep", "git log", "git ls-files",
    "git ls-remote", "git remote", "git rev-parse", "git shortlog",
    "git show", "git status", "git tag",
}
```

The system also maintains a blacklist of banned commands that are considered high-risk:

```go
var bannedCommands = []string{
    // Network/Download tools
    "curl", "wget", "scp", "ssh", "aria2c", "axel", "httpie", "xh",
    
    // System administration
    "su", "sudo", "doas",
    
    // Package managers
    "apt", "apt-get", "yum", "dnf", "pacman", "zypper", "brew", "npm",
    
    // System modification
    "mount", "umount", "fdisk", "mkfs", "crontab", "systemctl",
    
    // Network configuration
    "iptables", "ufw", "firewall-cmd", "ifconfig", "ip", "route",
}
```

Command execution is further protected by block functions that prevent dangerous argument patterns:

```go
func blockFuncs() []shell.BlockFunc {
    return []shell.BlockFunc{
        shell.CommandsBlocker(bannedCommands),
        
        // System package managers
        shell.ArgumentsBlocker("apk", []string{"add"}, nil),
        shell.ArgumentsBlocker("apt", []string{"install"}, nil),
        shell.ArgumentsBlocker("apt-get", []string{"install"}, nil),
        shell.ArgumentsBlocker("dnf", []string{"install"}, nil),
        shell.ArgumentsBlocker("pacman", nil, []string{"-S"}),
        shell.ArgumentsBlocker("yum", []string{"install"}, nil),
        
        // Language-specific package managers
        shell.ArgumentsBlocker("brew", []string{"install"}, nil),
        shell.ArgumentsBlocker("npm", []string{"install"}, []string{"--global", "-g"}),
        shell.ArgumentsBlocker("pip", []string{"install"}, []string{"--user"}),
        shell.ArgumentsBlocker("go", []string{"test"}, []string{"-exec"}),
    }
}
```

These validation mechanisms work together to prevent dangerous command execution while allowing safe operations to proceed with minimal friction.

**Section sources**
- [internal/llm/tools/safe.go](file://internal/llm/tools/safe.go#L1-L71)
- [internal/llm/tools/bash.go](file://internal/llm/tools/bash.go#L100-L150)

## API Key Security Practices
Crush implements secure API key management through environment variables and configuration file permissions. The system uses the `config.Config` struct to manage provider configurations, including API keys:

```go
type ProviderConfig struct {
    ID       string `json:"id,omitempty"`
    Name     string `json:"name,omitempty"`
    BaseURL  string `json:"base_url,omitempty"`
    Type     catwalk.Type `json:"type,omitempty"`
    APIKey   string `json:"api_key,omitempty"`
    Disable  bool   `json:"disable,omitempty"`
    // ... other fields
}
```

API keys are stored in the configuration file with restricted permissions (0o600) to prevent unauthorized access:

```go
func (c *Config) SetConfigField(key string, value any) error {
    data, err := os.ReadFile(c.dataConfigDir)
    if err != nil {
        if os.IsNotExist(err) {
            data = []byte("{}")
        } else {
            return fmt.Errorf("failed to read config file: %w", err)
        }
    }

    newValue, err := sjson.Set(string(data), key, value)
    if err != nil {
        return fmt.Errorf("failed to set config field %s: %w", key, err)
    }
    if err := os.WriteFile(c.dataConfigDir, []byte(newValue), 0o600); err != nil {
        return fmt.Errorf("failed to write config file: %w", err)
    }
    return nil
}
```

The system also supports environment variable resolution for API keys, allowing users to keep sensitive credentials out of configuration files:

```go
func (c *ProviderConfig) TestConnection(resolver VariableResolver) error {
    apiKey, _ := resolver.ResolveValue(c.APIKey)
    // ... use resolved API key
}
```

This approach follows security best practices by:
1. Using restrictive file permissions (0o600) for configuration files
2. Supporting environment variable references to keep secrets out of files
3. Providing a secure API for setting configuration values
4. Validating connections before using API keys

**Section sources**
- [internal/config/config.go](file://internal/config/config.go#L300-L350)

## Sandboxing and Execution Controls
Crush implements comprehensive sandboxing measures for shell commands and file operations to prevent unauthorized system access. The system uses a persistent shell with command blocking capabilities to restrict dangerous operations.

### Shell Command Sandboxing
The `bashTool` uses a persistent shell with configured block functions to prevent execution of banned commands and dangerous argument patterns:

```go
func NewBashTool(permission permission.Service, workingDir string) BaseTool {
    persistentShell := shell.GetPersistentShell(workingDir)
    persistentShell.SetBlockFuncs(blockFuncs())
    
    return &bashTool{
        permissions: permission,
        workingDir:  workingDir,
    }
}
```

Each command execution is subject to permission checks and output truncation to prevent information disclosure:

```go
func truncateOutput(content string) string {
    if len(content) <= MaxOutputLength {
        return content
    }
    
    halfLength := MaxOutputLength / 2
    start := content[:halfLength]
    end := content[len(content)-halfLength:]
    
    truncatedLinesCount := countLines(content[halfLength : len(content)-halfLength])
    return fmt.Sprintf("%s\n\n... [%d lines truncated] ...\n\n%s", start, truncatedLinesCount, end)
}
```

### File Operation Safety
The `editTool` implements multiple safety checks before modifying files:

1. **File existence verification**: Ensures the file exists before attempting to modify it
2. **Directory validation**: Prevents operations on directories when a file is expected
3. **Read-before-write requirement**: Requires files to be read before editing to ensure context awareness
4. **Modification time checking**: Prevents overwriting files modified since last read

```go
func (e *editTool) replaceContent(ctx context.Context, filePath, oldString, newString string, replaceAll bool, call ToolCall) (ToolResponse, error) {
    // ... file existence and type checks
    
    if getLastReadTime(filePath).IsZero() {
        return NewTextErrorResponse("you must read the file before editing it. Use the View tool first"), nil
    }
    
    modTime := fileInfo.ModTime()
    lastRead := getLastReadTime(filePath)
    if modTime.After(lastRead) {
        return NewTextErrorResponse(
            fmt.Sprintf("file %s has been modified since it was last read"), nil
        )
    }
    
    // ... permission check and content replacement
}
```

These sandboxing measures ensure that file operations are performed safely and with proper user awareness.

**Section sources**
- [internal/llm/tools/bash.go](file://internal/llm/tools/bash.go#L200-L300)
- [internal/llm/tools/edit.go](file://internal/llm/tools/edit.go#L300-L400)

## Code Generation and Execution Risks
Crush addresses the inherent risks associated with AI-generated code through multiple mitigation strategies. The system recognizes that code generation can lead to security vulnerabilities, unintended behavior, and system compromise if not properly controlled.

### Risk Mitigation Strategies
1. **Command Whitelisting**: Only approved commands can be executed without explicit permission
2. **Contextual Awareness**: Tools require file reading before editing to ensure proper context
3. **Output Truncation**: Limits information disclosure from command output
4. **Timeout Enforcement**: Prevents long-running or infinite processes
5. **Permission Granularity**: Different actions (read, write, execute) require different permissions

### Example Permission Check in Tool Execution
The following sequence diagram illustrates the permission check process for a bash command execution:

```mermaid
sequenceDiagram
participant AI as "AI Agent"
participant Tool as "Bash Tool"
participant Permission as "Permission Service"
participant Shell as "Persistent Shell"
participant User as "User Interface"
AI->>Tool : Request command execution
Tool->>Permission : CreatePermissionRequest
Permission->>Permission : Check YOLO mode
alt YOLO mode enabled
Permission-->>Tool : Auto-approve
else
Permission->>User : Show permission dialog
User->>Permission : User approval/denial
Permission-->>Tool : Approval status
end
alt Permission granted
Tool->>Shell : Execute command
Shell-->>Tool : Command output
Tool-->>AI : Return result
else
Tool-->>AI : Permission denied error
end
```

**Diagram sources**
- [internal/llm/tools/bash.go](file://internal/llm/tools/bash.go#L250-L300)
- [internal/permission/permission.go](file://internal/permission/permission.go#L150-L200)

The system also prevents common security pitfalls:
- **Prompt Injection**: By validating command syntax and context
- **Path Traversal**: By using absolute paths and proper directory validation
- **Resource Exhaustion**: Through command timeouts and output limits
- **Privilege Escalation**: By blocking sudo, su, and other elevation commands

These measures collectively reduce the risk of malicious or harmful code execution while maintaining the utility of AI-assisted development.

**Section sources**
- [internal/llm/tools/bash.go](file://internal/llm/tools/bash.go#L250-L300)
- [internal/llm/tools/edit.go](file://internal/llm/tools/edit.go#L250-L300)

## Security Best Practices
For production use and team environments, Crush recommends the following security best practices:

### Configuration Recommendations
1. **Disable YOLO mode in production**: Set `SkipRequests` to false to ensure all operations are reviewed
2. **Use environment variables for API keys**: Store sensitive credentials outside configuration files
3. **Restrict allowed tools**: Configure `allowed_tools` to limit available functionality to what's needed
4. **Set appropriate file permissions**: Ensure configuration files have restrictive permissions (0o600)

### Team Environment Guidelines
1. **Standardize configuration**: Use version-controlled configuration templates
2. **Implement role-based access**: Configure different permission profiles for different team members
3. **Audit permission grants**: Regularly review persistent permissions and remove unnecessary ones
4. **Monitor command execution**: Enable debug logging to track tool usage patterns

### Production Deployment Checklist
- [ ] YOLO mode disabled
- [ ] API keys stored in environment variables
- [ ] Configuration file permissions set to 0o600
- [ ] Allowed tools restricted to minimum required set
- [ ] Regular permission audits scheduled
- [ ] Debug logging enabled for security monitoring

These best practices help organizations maintain a secure development environment while leveraging the productivity benefits of AI assistance.

**Section sources**
- [internal/config/config.go](file://internal/config/config.go#L150-L170)
- [internal/permission/permission.go](file://internal/permission/permission.go#L150-L200)

## Threat Model and Mitigation
Crush's security model addresses several potential threats from malicious AI output through layered mitigation strategies.

### Threat Model
| Threat | Likelihood | Impact | Mitigation |
|-------|-----------|--------|-----------|
| Malicious command execution | Medium | High | Command whitelisting, permission prompts, banned command blocking |
| Sensitive data exfiltration | Low | Critical | Output truncation, network command blocking, permission controls |
| Privilege escalation | Medium | High | Blocking sudo/su commands, restricted shell environment |
| Resource exhaustion | High | Medium | Command timeouts, output limits, process monitoring |
| Configuration tampering | Low | High | File permission controls, configuration validation |
| Prompt injection | Medium | Medium | Input validation, context verification, command syntax checking |

### Mitigation Strategies
The system employs a defense-in-depth approach with multiple overlapping security controls:

```mermaid
graph TD
A[AI Output] --> B[Command Validation]
B --> C[Whitelist Check]
C --> D[Banned Command Check]
D --> E[Permission Prompt]
E --> F[User Approval]
F --> G[Execution Sandbox]
G --> H[Output Truncation]
H --> I[Result Delivery]
style B fill:#f9f,stroke:#333
style C fill:#f9f,stroke:#333
style D fill:#f9f,stroke:#333
style E fill:#f9f,stroke:#333
style F fill:#f9f,stroke:#333
style G fill:#f9f,stroke:#333
style H fill:#f9f,stroke:#333
classDef security fill:#f9f,stroke:#333;
class B,C,D,E,F,G,H security;
```

**Diagram sources**
- [internal/llm/tools/bash.go](file://internal/llm/tools/bash.go#L200-L300)
- [internal/permission/permission.go](file://internal/permission/permission.go#L150-L200)

Key mitigation techniques include:
1. **Pre-execution validation**: Commands are validated against whitelists and blacklists before permission prompts
2. **Contextual awareness**: Tools require proper context (file reading) before modification
3. **Granular permissions**: Different actions require different permission levels
4. **Execution sandboxing**: Commands run in a restricted shell environment
5. **Output control**: Results are truncated to prevent information overload
6. **Persistent monitoring**: All operations are logged and can be audited

This comprehensive threat model and mitigation strategy ensures that Crush provides a secure environment for AI-assisted development while minimizing the risks associated with autonomous tool execution.

**Section sources**
- [internal/permission/permission.go](file://internal/permission/permission.go#L1-L235)
- [internal/llm/tools/safe.go](file://internal/llm/tools/safe.go#L1-L71)
- [internal/llm/tools/bash.go](file://internal/llm/tools/bash.go#L1-L470)
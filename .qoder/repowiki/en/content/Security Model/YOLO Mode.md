# YOLO Mode

<cite>
**Referenced Files in This Document**   
- [config.go](file://internal/config/config.go)
- [agent.go](file://internal/llm/agent/agent.go)
- [permission.go](file://internal/permission/permission.go)
- [root.go](file://internal/cmd/root.go)
- [app.go](file://internal/app/app.go)
- [tui.go](file://internal/tui/tui.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Configuration Flag](#configuration-flag)
3. [Permission Bypass Mechanism](#permission-bypass-mechanism)
4. [Agent Tool Invocation](#agent-tool-invocation)
5. [Usage Methods](#usage-methods)
6. [Security Implications](#security-implications)
7. [Best Practices](#best-practices)
8. [Conclusion](#conclusion)

## Introduction

YOLO (You Only Let Once) mode is a configuration feature that enables automatic acceptance of all tool permissions within the application. This mode bypasses the interactive approval workflow that normally requires user confirmation before executing potentially sensitive operations. YOLO mode is designed to streamline automation workflows by eliminating manual intervention requirements, but it comes with significant security implications that must be carefully considered.

The primary purpose of YOLO mode is to facilitate scripting, CI/CD pipeline integration, and other automated scenarios where human interaction is impractical or undesirable. When enabled, the system automatically grants all permission requests without prompting the user, allowing for uninterrupted execution of AI-generated actions.

This document provides a comprehensive analysis of YOLO mode implementation, including its configuration mechanism, propagation through the agent system, and the security considerations associated with its use. The analysis covers how the mode is enabled through both command-line flags and configuration files, how it affects the permission service, and how agent components check YOLO status before invoking tools.

**Section sources**
- [config.go](file://internal/config/config.go#L133-L136)
- [root.go](file://internal/cmd/root.go#L27-L28)

## Configuration Flag

YOLO mode is controlled by a boolean flag within the `Permissions` struct in the application's configuration system. The flag is defined as `SkipRequests` and is explicitly marked with JSON tag `json:"-"` to prevent it from being serialized to configuration files, indicating that it should be managed through runtime parameters rather than persistent configuration.

```go
type Permissions struct {
	AllowedTools []string `json:"allowed_tools,omitempty" jsonschema:"description=List of tools that don't require permission prompts,example=bash,example=view"`
	SkipRequests bool     `json:"-"`                                                                                                                              // Automatically accept all permissions (YOLO mode)
}
```

The `SkipRequests` field serves as the central configuration point for YOLO mode. When set to `true`, it instructs the permission service to automatically approve all permission requests without user interaction. This design allows for fine-grained control over which permissions require approval and which are automatically granted, with YOLO mode representing the most permissive setting.

The configuration is initialized during application startup, where the `Permissions` struct is either created or accessed from the existing configuration. If no permissions configuration exists, a new instance is created with default values, including `SkipRequests` set to `false` (disabled) by default.

**Section sources**
- [config.go](file://internal/config/config.go#L133-L136)
- [app.go](file://internal/app/app.go#L61-L62)

## Permission Bypass Mechanism

The permission bypass mechanism is implemented in the `permissionService` struct, which contains a `skip` field that directly corresponds to the `SkipRequests` configuration flag. This field is initialized during service creation and determines whether permission requests should be automatically approved.

```mermaid
classDiagram
class permissionService {
-skip bool
+Request(opts CreatePermissionRequest) bool
+SetSkipRequests(skip bool)
+SkipRequests() bool
}
permissionService --> Permissions : "uses SkipRequests flag"
permissionService --> permissionService : "bypasses interactive approval when skip=true"
```

**Diagram sources**
- [permission.go](file://internal/permission/permission.go#L67)
- [config.go](file://internal/config/config.go#L135)

The core of the bypass mechanism is the `Request` method in the `permissionService`:

```go
func (s *permissionService) Request(opts CreatePermissionRequest) bool {
	if s.skip {
		return true
	}
	// ... rest of permission logic
}
```

When YOLO mode is enabled (i.e., `s.skip` is `true`), the `Request` method immediately returns `true` without any further processing, effectively bypassing all interactive approval workflows. This short-circuit behavior ensures that no permission dialogs are displayed and no user input is required.

The `SetSkipRequests` and `SkipRequests` methods provide the interface for controlling and querying the YOLO mode state:

```go
func (s *permissionService) SetSkipRequests(skip bool) {
	s.skip = skip
}

func (s *permissionService) SkipRequests() bool {
	return s.skip
}
```

These methods allow external components to toggle YOLO mode at runtime and check its current status, enabling dynamic control over the permission system.

**Section sources**
- [permission.go](file://internal/permission/permission.go#L125-L127)
- [permission.go](file://internal/permission/permission.go#L214-L220)

## Agent Tool Invocation

The agent system checks the YOLO status before invoking tools through the permission service interface. The `agent` component interacts with the permission system when processing tool calls, ensuring that appropriate permission checks are performed based on the current configuration.

In the agent's event processing flow, when a tool use event is detected, the system checks whether permission is granted before executing the tool:

```go
// In streamAndHandleEvents method
if toolErr != nil {
	slog.Error("Tool execution error", "toolCall", toolCall.ID, "error", toolErr)
	if errors.Is(toolErr, permission.ErrorPermissionDenied) {
		// Handle permission denied
	}
}
```

The agent relies on the permission service to determine whether a tool call should proceed. When YOLO mode is enabled, the permission service automatically grants all requests, allowing the agent to invoke tools without interruption. This creates a seamless execution flow where AI-generated actions are automatically executed without requiring user confirmation.

The propagation of YOLO mode from configuration to agent operation follows this path:
1. Command-line flag or configuration sets `SkipRequests`
2. Application initialization passes this value to `NewPermissionService`
3. Agent components receive the permission service instance
4. Agent checks permission status before tool invocation
5. Permission service bypasses checks when YOLO mode is enabled

```mermaid
flowchart TD
A[Command-line Flag] --> B[Config.Permissions.SkipRequests]
B --> C[NewPermissionService]
C --> D[App.Permissions]
D --> E[Agent Tool Invocation]
E --> F{Permission Check}
F --> |SkipRequests=true| G[Auto-approve]
F --> |SkipRequests=false| H[Interactive Approval]
```

**Diagram sources**
- [agent.go](file://internal/llm/agent/agent.go#L510-L512)
- [app.go](file://internal/app/app.go#L71-L72)

## Usage Methods

YOLO mode can be enabled through multiple methods, providing flexibility for different use cases and deployment scenarios.

### Command-line Flag

The primary method for enabling YOLO mode is through the command-line interface using the `-y` or `--yolo` flag:

```bash
crush -y
crush --yolo
```

This flag is defined in the root command configuration:

```go
rootCmd.Flags().BoolP("yolo", "y", false, "Automatically accept all permissions (dangerous mode)")
```

When the application processes command-line arguments, it reads this flag and applies it to the configuration:

```go
yolo, _ := cmd.Flags().GetBool("yolo")
// ...
cfg.Permissions.SkipRequests = yolo
```

### Configuration Initialization

The flag value is applied during application setup in the `setupApp` function, where it directly sets the `SkipRequests` field on the permissions configuration. This ensures that YOLO mode is active for the entire application session.

### Runtime Toggle

YOLO mode can also be toggled at runtime through the application's user interface. The TUI (Terminal User Interface) includes a command binding that allows users to toggle YOLO mode on and off:

```go
case commands.ToggleYoloModeMsg:
	a.app.Permissions.SetSkipRequests(!a.app.Permissions.SkipRequests())
```

This implementation allows users to dynamically enable or disable YOLO mode during an active session, providing flexibility to switch between interactive and automated modes as needed.

**Section sources**
- [root.go](file://internal/cmd/root.go#L27-L28)
- [root.go](file://internal/cmd/root.go#L118-L119)
- [tui.go](file://internal/tui/tui.go#L188-L189)

## Security Implications

Enabling YOLO mode carries significant security risks that must be carefully considered before use. The primary risk is the complete bypass of interactive approval workflows, which means that any AI-generated action will be executed without user confirmation.

### Risks with Untrusted AI Output

When YOLO mode is enabled with untrusted AI models or outputs, there is a substantial risk of malicious code execution. An AI system could potentially generate commands that:
- Modify or delete critical files
- Exfiltrate sensitive data
- Install malicious software
- Compromise system security

Since YOLO mode automatically approves all permissions, there is no opportunity for human intervention to prevent potentially harmful actions.

### Production System Risks

Using YOLO mode in production systems is strongly discouraged due to the following risks:
- **Lack of audit trail**: Automated actions without approval make it difficult to track changes and identify the source of issues
- **Increased attack surface**: Malicious actors could potentially exploit the system to execute unauthorized commands
- **Data integrity risks**: Unchecked modifications could corrupt data or configuration files
- **Compliance violations**: Many regulatory frameworks require approval workflows for system changes

The codebase explicitly acknowledges these risks by labeling YOLO mode as "dangerous mode" in the command-line help text, emphasizing the potential security implications of its use.

**Section sources**
- [root.go](file://internal/cmd/root.go#L27)
- [root.go](file://internal/cmd/root.go#L57)

## Best Practices

To safely use YOLO mode while minimizing security risks, the following best practices should be followed:

### Limit Usage to Trusted Environments

YOLO mode should only be enabled in trusted environments where the AI output is reliable and the system is isolated from critical production resources. Suitable environments include:
- Local development machines
- Isolated test environments
- CI/CD pipelines with strict access controls

### Combine with Other Security Controls

When YOLO mode is necessary, it should be combined with additional security controls:
- **Input validation**: Implement strict validation of AI-generated commands
- **Sandboxing**: Execute commands in isolated environments with limited privileges
- **Monitoring**: Implement comprehensive logging and monitoring of all automated actions
- **Rate limiting**: Restrict the frequency and volume of automated operations

### Use in Automation Scenarios

YOLO mode is most appropriate for specific automation scenarios:
- **Scripting**: When integrating the tool into automated scripts
- **CI/CD pipelines**: For automated testing and deployment workflows
- **Batch processing**: When processing large volumes of non-sensitive data

In these scenarios, the benefits of automation outweigh the risks, especially when combined with appropriate safeguards.

### Temporary Enablement

Rather than running with YOLO mode permanently enabled, consider enabling it only when needed and disabling it immediately afterward. The runtime toggle functionality supports this approach, allowing users to temporarily enable YOLO mode for specific tasks and then return to interactive mode.

### Regular Security Reviews

When YOLO mode is used regularly, implement regular security reviews to:
- Audit automated actions
- Verify system integrity
- Update security controls
- Assess ongoing risk levels

**Section sources**
- [root.go](file://internal/cmd/root.go#L27-L28)
- [tui.go](file://internal/tui/tui.go#L188-L189)

## Conclusion

YOLO mode provides a powerful mechanism for automating tool permissions in the application, enabling seamless execution of AI-generated actions without interactive approval. The mode is controlled by the `SkipRequests` flag in the `Permissions` configuration and propagates through the system via the permission service, which bypasses all interactive checks when YOLO mode is enabled.

While YOLO mode offers significant benefits for automation, scripting, and CI/CD integration, it comes with substantial security risks that must be carefully managed. The automatic approval of all permissions eliminates human oversight, creating potential vulnerabilities when used with untrusted AI output or in production systems.

The recommended approach is to use YOLO mode judiciously, limiting its use to trusted environments and combining it with additional security controls. By following best practices such as restricting usage to specific automation scenarios, implementing monitoring and logging, and regularly reviewing security posture, organizations can leverage the benefits of YOLO mode while minimizing associated risks.

Ultimately, YOLO mode represents a trade-off between convenience and security, and its use should be carefully evaluated based on the specific requirements and risk tolerance of each deployment scenario.

**Section sources**
- [config.go](file://internal/config/config.go#L135)
- [permission.go](file://internal/permission/permission.go#L125-L127)
- [root.go](file://internal/cmd/root.go#L27)
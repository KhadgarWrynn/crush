# Permission Model

<cite>
**Referenced Files in This Document**   
- [permission.go](file://internal/permission/permission.go)
- [permissions.go](file://internal/tui/components/dialogs/permissions/permissions.go)
- [config.go](file://internal/config/config.go)
- [edit.go](file://internal/llm/tools/edit.go)
- [write.go](file://internal/llm/tools/write.go)
- [bash.go](file://internal/llm/tools/bash.go)
- [chat.go](file://internal/tui/components/chat/chat.go)
- [app.go](file://internal/app/app.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Core Components](#core-components)
3. [Permission Request Flow](#permission-request-flow)
4. [Configuration Options](#configuration-options)
5. [User Experience and TUI Integration](#user-experience-and-tui-integration)
6. [Security and Usability Balance](#security-and-usability-balance)
7. [Common Issues and Best Practices](#common-issues-and-best-practices)
8. [Conclusion](#conclusion)

## Introduction
The Permission Model in Crush is a critical security mechanism designed to ensure safe execution of AI tool operations. It operates by requiring explicit user approval for any potentially dangerous actions, such as modifying files or executing shell commands. This model prevents unauthorized changes to the user's environment while maintaining the flexibility needed for productive AI-assisted development. The system is implemented through a centralized permission service that intercepts tool execution requests, presents them to the user via the TUI for decision-making, and logs all actions for audit purposes. This document details the implementation, configuration, and operational aspects of the permission system, providing a comprehensive guide for developers and users.

## Core Components

The permission system in Crush is built around several key components that work together to manage and enforce security policies. The core is the `permission.Service` interface, which defines the contract for handling permission requests, grants, and denials. This service is implemented by the `permissionService` struct, which manages the state of pending and approved permissions, handles concurrency through mutexes, and communicates with the TUI via pub/sub brokers. The `PermissionRequest` struct contains all necessary information about a permission request, including the tool name, action, description, parameters, and path. The system also includes a YOLO (You Only Live Once) mode, which can be enabled to automatically approve all permissions, useful for non-interactive scenarios or trusted environments. The permission service is initialized with the working directory, skip mode flag, and a list of allowed tools, which are used to determine whether a request should be automatically approved.

**Section sources**
- [permission.go](file://internal/permission/permission.go#L1-L235)

## Permission Request Flow

The permission request flow in Crush is a well-defined process that ensures secure execution of AI tools. When a tool requires permission to perform an action, it calls the `Request` method on the permission service with a `CreatePermissionRequest` struct. This struct includes details such as the session ID, tool call ID, tool name, description, action, parameters, and path. The permission service first checks if YOLO mode is enabled or if the tool/action combination is in the allowlist; if so, the request is automatically approved. Otherwise, the service creates a `PermissionRequest` with a unique ID and publishes it to the UI via the `notificationBroker`. The TUI displays this request in a dialog, allowing the user to grant, deny, or grant for the session. The user's response is sent back to the permission service, which updates the internal state and unblocks the waiting tool execution. If the permission is granted, the tool proceeds with its operation; if denied, the tool returns an error. This flow ensures that all potentially dangerous operations are explicitly approved by the user, providing a strong security boundary.

```mermaid
sequenceDiagram
participant Tool as "AI Tool"
participant PermissionService as "Permission Service"
participant TUI as "Terminal UI"
Tool->>PermissionService : Request(CreatePermissionRequest)
alt YOLO Mode or Allowlisted
PermissionService-->>Tool : true
else Requires Approval
PermissionService->>TUI : Publish PermissionRequest
TUI->>TUI : Display Permission Dialog
TUI->>User : Wait for User Decision
User->>TUI : Grant/Deny/Allow for Session
TUI->>PermissionService : Send PermissionResponse
PermissionService->>PermissionService : Update State
PermissionService-->>Tool : true/false
end
```

**Diagram sources **
- [permission.go](file://internal/permission/permission.go#L125-L203)
- [permissions.go](file://internal/tui/components/dialogs/permissions/permissions.go#L72-L86)

**Section sources**
- [permission.go](file://internal/permission/permission.go#L125-L203)
- [permissions.go](file://internal/tui/components/dialogs/permissions/permissions.go#L72-L86)

## Configuration Options

The permission system in Crush offers several configuration options to tailor its behavior to different use cases and environments. These options are defined in the `Permissions` struct within the `config.Config` struct and can be set in the configuration file. The `AllowedTools` field is a slice of strings that specifies which tools or tool-action combinations do not require permission prompts. This allowlist can include full tool-action keys (e.g., "bash:execute") or just tool names (e.g., "bash") to allow all actions for that tool. The `SkipRequests` field is a boolean that enables YOLO mode, automatically approving all permission requests. This mode is useful for non-interactive scenarios or when running in a trusted environment. The configuration is loaded from the `crush.json` file or environment variables and is used to initialize the permission service when the application starts. These options provide a flexible way to balance security and usability, allowing users to customize the permission model to their specific needs.

```mermaid
classDiagram
class Config {
+Permissions *Permissions
}
class Permissions {
+AllowedTools []string
+SkipRequests bool
}
class PermissionService {
+allowedTools []string
+skip bool
}
Config --> Permissions : "contains"
Permissions --> PermissionService : "configures"
```

**Diagram sources **
- [config.go](file://internal/config/config.go#L134-L137)
- [permission.go](file://internal/permission/permission.go#L223-L233)

**Section sources**
- [config.go](file://internal/config/config.go#L134-L137)
- [permission.go](file://internal/permission/permission.go#L223-L233)

## User Experience and TUI Integration

The user experience of the permission system in Crush is designed to be intuitive and non-intrusive while maintaining security. When a permission request is made, the TUI displays a dialog that presents the user with all relevant information about the request, including the tool name, action, description, and parameters. The dialog is implemented by the `permissionDialogCmp` struct, which provides a clean and consistent interface for user interaction. The dialog includes buttons for granting, denying, or granting for the session, with keyboard shortcuts for quick decisions. For certain tools like `edit` and `write`, the dialog also shows a diff of the changes to be made, allowing the user to review the exact modifications before approving. The dialog size and layout are dynamically adjusted based on the tool and window size, ensuring a good user experience across different environments. The TUI also provides visual feedback when a permission is requested or granted, helping the user understand the state of the system.

```mermaid
flowchart TD
A[Permission Request] --> B{Tool Type}
B --> |Edit, Write, MultiEdit| C[Show Diff View]
B --> |Bash| D[Show Command]
B --> |Download| E[Show URL and File]
B --> |Other| F[Show Description]
C --> G[Display Dialog]
D --> G
E --> G
F --> G
G --> H[User Decision]
H --> I[Grant, Deny, or Allow for Session]
I --> J[Update Tool State]
```

**Diagram sources **
- [permissions.go](file://internal/tui/components/dialogs/permissions/permissions.go#L44-L70)
- [chat.go](file://internal/tui/components/chat/chat.go#L245-L255)

**Section sources**
- [permissions.go](file://internal/tui/components/dialogs/permissions/permissions.go#L44-L70)
- [chat.go](file://internal/tui/components/chat/chat.go#L245-L255)

## Security and Usability Balance

The permission model in Crush strikes a careful balance between security and usability, ensuring that the system is both safe and productive. On the security side, the model requires explicit user approval for all potentially dangerous operations, preventing unauthorized changes to the user's environment. The system also includes safeguards such as banned commands in the `bash` tool and checks for file modifications since the last read, reducing the risk of conflicts and errors. On the usability side, the model provides several features to reduce friction and improve the user experience. The allowlist feature allows frequently used tools to bypass permission prompts, reducing the number of interruptions. The "Allow for Session" option lets users approve a tool for the duration of a session, avoiding repeated prompts for the same tool. The YOLO mode provides a way to disable all permission prompts for non-interactive scenarios or trusted environments. The system also includes audit logging of all permission decisions, providing a record of actions for security and debugging purposes. This balance ensures that the system is secure without being overly restrictive, allowing users to work efficiently while maintaining control over their environment.

## Common Issues and Best Practices

While the permission model in Crush is designed to be robust and user-friendly, there are several common issues and best practices to consider. One common issue is permission spam, where users are overwhelmed with permission requests, especially when using tools that make frequent calls. To mitigate this, users should configure the `AllowedTools` list to include frequently used tools or actions that are deemed safe. Another issue is bypass attempts, where malicious tools try to circumvent the permission system. The system includes safeguards such as banned commands and parameter validation to prevent this, but users should still be cautious when granting permissions. Configuration errors, such as incorrect allowlist entries or misconfigured YOLO mode, can also lead to security issues or usability problems. Best practices include regularly reviewing the permission log, using the allowlist judiciously, and disabling YOLO mode in production environments. For team environments, it is recommended to standardize the configuration and use version control to manage changes. In production, it is best to keep the permission system enabled and use the allowlist to reduce friction, rather than disabling it entirely.

## Conclusion
The Permission Model in Crush provides a robust and flexible security framework for AI tool execution. By requiring explicit user approval for potentially dangerous operations, it ensures that the user maintains control over their environment while allowing the AI to perform useful tasks. The system is implemented through a well-designed service that integrates seamlessly with the TUI, providing a smooth user experience. Configuration options such as the allowlist and YOLO mode allow users to tailor the system to their specific needs, balancing security and usability. The model also includes features such as audit logging and visual feedback to enhance security and usability. By following best practices and being aware of common issues, users can make the most of the permission system while maintaining a high level of security. Overall, the permission model is a key component of Crush's security architecture, providing a strong foundation for safe and productive AI-assisted development.
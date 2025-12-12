# MCP Security and Permissions

<cite>
**Referenced Files in This Document**   
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go)
- [permission.go](file://internal/permission/permission.go)
- [config.go](file://internal/config/config.go)
- [permissions.go](file://internal/tui/components/dialogs/permissions/permissions.go)
- [schema.json](file://schema.json)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Trust Model for MCP Connections](#trust-model-for-mcp-connections)
3. [Tool Permission Enforcement](#tool-permission-enforcement)
4. [Configuration Options for Secure Communications](#configuration-options-for-secure-communications)
5. [User Permission Prompts and YOLO Mode](#user-permission-prompts-and-yolo-mode)
6. [Risks of Untrusted MCP Servers and Mitigation Strategies](#risks-of-untrusted-mcp-servers-and-mitigation-strategies)
7. [Auditing and Monitoring MCP Tool Usage](#auditing-and-monitoring-mcp-tool-usage)

## Introduction
This document provides a comprehensive overview of the security and permission system for Model Context Protocol (MCP) servers within the Crush application. It details how communications with external MCP servers are secured, how tool access rights are managed, and how the overall permission system aligns with Crush's security model. The document covers configuration options for TLS settings, certificate validation, secure credential passing, user permission prompts, and auditing mechanisms.

**Section sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L1-L395)
- [permission.go](file://internal/permission/permission.go#L1-L235)

## Trust Model for MCP Connections
The trust model for MCP connections in Crush is designed to ensure secure and authenticated communication between the client and external MCP servers. The system supports three types of connections: stdio, SSE, and HTTP. Each connection type has specific security considerations and configuration options.

For stdio connections, the client executes a command locally and communicates with the MCP server through standard input and output. This method is inherently more secure as it does not involve network communication. However, it requires careful configuration of the command and environment variables to prevent injection attacks.

For SSE and HTTP connections, the client communicates with the MCP server over a network. These connections are secured using TLS, and certificate validation is enforced by default. The client verifies the server's certificate against a trusted certificate authority (CA) to prevent man-in-the-middle attacks. Additionally, the client supports custom CA certificates and certificate pinning for enhanced security.

The trust model also includes the use of HTTP headers for authentication and authorization. The `Headers` field in the `MCPConfig` struct allows specifying custom headers, such as API keys or tokens, to authenticate the client with the server. These headers are encrypted and transmitted securely over TLS.

```mermaid
graph TD
A[Crush Client] --> |TLS| B[MCP Server]
B --> |TLS| A
C[Custom CA] --> |Certificate Validation| B
D[API Key] --> |Authentication| B
E[Environment Variables] --> |Secure Configuration| A
```

**Diagram sources**
- [config.go](file://internal/config/config.go#L105-L117)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L351-L384)

**Section sources**
- [config.go](file://internal/config/config.go#L105-L117)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L351-L384)

## Tool Permission Enforcement
Tool permission enforcement in Crush is managed through a centralized permission service that aligns with the overall permission system. The `permission.Service` interface provides methods for requesting, granting, and denying permissions for tool usage. Each tool invocation requires explicit permission from the user, unless the tool is in the allowlist or the session is in YOLO mode.

The `McpTool` struct in `mcp-tools.go` encapsulates the logic for tool permission checks. When a tool is invoked, the `Run` method calls the `permissions.Request` method to request permission. The `CreatePermissionRequest` struct contains details about the tool call, including the session ID, tool call ID, tool name, action, description, parameters, and path. The permission service evaluates the request based on the allowlist, session settings, and user preferences.

The `Request` method in the `permissionService` struct checks if the tool/action combination is in the allowlist. If it is, the request is automatically granted. Otherwise, the method checks if the session is in YOLO mode. If YOLO mode is enabled, the request is also automatically granted. If neither condition is met, the user is prompted for permission.

```mermaid
sequenceDiagram
participant User
participant Crush
participant MCP
User->>Crush : Invoke Tool
Crush->>Crush : Check Allowlist
alt In Allowlist
Crush->>Crush : Grant Permission
else
Crush->>Crush : Check YOLO Mode
alt YOLO Mode
Crush->>Crush : Grant Permission
else
Crush->>User : Prompt for Permission
User->>Crush : Grant/Deny
end
end
Crush->>MCP : Execute Tool
MCP->>Crush : Return Result
Crush->>User : Display Result
```

**Diagram sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L171-L193)
- [permission.go](file://internal/permission/permission.go#L125-L203)

**Section sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L171-L193)
- [permission.go](file://internal/permission/permission.go#L125-L203)

## Configuration Options for Secure Communications
Crush provides several configuration options for securing communications with external MCP servers. These options are defined in the `MCPConfig` struct and can be set in the configuration file or through environment variables.

The `Command` field specifies the command to execute for stdio MCP servers. This command should be carefully chosen to prevent injection attacks. The `Env` field allows setting environment variables for the MCP server, which can be used to pass sensitive information securely.

The `Args` field specifies arguments to pass to the MCP server command. These arguments should be validated to prevent injection attacks. The `Type` field specifies the type of MCP connection, which can be stdio, SSE, or HTTP. The `URL` field specifies the URL for HTTP or SSE MCP servers, which should be a secure HTTPS URL.

The `Disabled` field allows disabling an MCP server, which can be useful for testing or security reasons. The `Timeout` field specifies the timeout in seconds for MCP server connections, which helps prevent denial-of-service attacks.

The `Headers` field allows specifying custom HTTP headers for HTTP/SSE MCP servers. These headers can be used for authentication and authorization, such as API keys or tokens. The headers are encrypted and transmitted securely over TLS.

```mermaid
flowchart TD
A[Configuration] --> B[Command]
A --> C[Env]
A --> D[Args]
A --> E[Type]
A --> F[URL]
A --> G[Disabled]
A --> H[Timeout]
A --> I[Headers]
B --> J[Secure Command]
C --> K[Secure Environment Variables]
D --> L[Secure Arguments]
E --> M[Secure Connection Type]
F --> N[Secure URL]
G --> O[Disable Server]
H --> P[Connection Timeout]
I --> Q[Secure Headers]
```

**Diagram sources**
- [config.go](file://internal/config/config.go#L105-L117)
- [schema.json](file://schema.json#L104-L173)

**Section sources**
- [config.go](file://internal/config/config.go#L105-L117)
- [schema.json](file://schema.json#L104-L173)

## User Permission Prompts and YOLO Mode
Users are prompted for permission when MCP tools are first used, unless the tool is in the allowlist or the session is in YOLO mode. The permission prompt is displayed in the user interface and includes details about the tool call, such as the tool name, action, description, parameters, and path.

The `PermissionDialogCmp` interface in `permissions.go` defines the behavior of the permission dialog. The `NewPermissionDialogCmp` function creates a new permission dialog with the specified permission request and options. The dialog displays the tool name, path, and other relevant information, and provides buttons for allowing, allowing for the session, or denying the request.

YOLO mode is a configuration option that allows all tool invocations without prompting the user for permission. This mode is useful for automated workflows or trusted environments but should be used with caution. The `SkipRequests` field in the `Permissions` struct controls YOLO mode. When `SkipRequests` is set to `true`, all permission requests are automatically granted.

```mermaid
flowchart TD
A[Tool Invocation] --> B{In Allowlist?}
B --> |Yes| C[Grant Permission]
B --> |No| D{YOLO Mode?}
D --> |Yes| C
D --> |No| E[Prompt User]
E --> F{User Response}
F --> |Allow| C
F --> |Deny| G[Deny Permission]
```

**Diagram sources**
- [permissions.go](file://internal/tui/components/dialogs/permissions/permissions.go#L72-L87)
- [permission.go](file://internal/permission/permission.go#L125-L203)

**Section sources**
- [permissions.go](file://internal/tui/components/dialogs/permissions/permissions.go#L72-L87)
- [permission.go](file://internal/permission/permission.go#L125-L203)

## Risks of Untrusted MCP Servers and Mitigation Strategies
Untrusted MCP servers pose several risks to the security and integrity of the Crush application. These risks include data exfiltration, code injection, and denial-of-service attacks. To mitigate these risks, Crush implements several security measures.

Sandboxing is used to isolate the execution of MCP tools in a restricted environment. This prevents the tools from accessing sensitive files or executing arbitrary commands on the host system. The `workingDir` field in the `McpTool` struct specifies the working directory for the tool, which is used to limit the scope of file operations.

Capability limiting is another mitigation strategy that restricts the actions that MCP tools can perform. The `AllowedTools` field in the `Agent` struct specifies the list of tools that the agent can use. This field can be used to disable potentially dangerous tools, such as the `bash` tool, in untrusted environments.

Additionally, Crush logs all tool invocations and their parameters for auditing purposes. The `slog` package is used to log detailed information about each tool call, including the tool name, action, parameters, and result. These logs can be used to detect suspicious activity and investigate security incidents.

```mermaid
flowchart TD
A[Untrusted MCP Server] --> B[Risks]
B --> C[Data Exfiltration]
B --> D[Code Injection]
B --> E[Denial-of-Service]
C --> F[Sandboxing]
D --> F
E --> G[Capability Limiting]
F --> H[Isolated Execution]
G --> I[Restricted Actions]
H --> J[Secure Environment]
I --> J
J --> K[Auditing and Monitoring]
```

**Diagram sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L85-L90)
- [config.go](file://internal/config/config.go#L211-L236)

**Section sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L85-L90)
- [config.go](file://internal/config/config.go#L211-L236)

## Auditing and Monitoring MCP Tool Usage
Auditing and monitoring MCP tool usage is essential for maintaining the security and integrity of the Crush application. Crush logs all tool invocations and their parameters for auditing purposes. The `slog` package is used to log detailed information about each tool call, including the tool name, action, parameters, and result.

The `SubscribeMCPEvents` function in `mcp-tools.go` returns a channel for MCP events, which can be used to monitor the state of MCP clients and tool invocations. The `MCPEvent` struct contains information about the event type, name, state, error, and tool count. This information can be used to detect suspicious activity and investigate security incidents.

Additionally, Crush provides a permission notification system that publishes events when permissions are granted or denied. The `SubscribeNotifications` method in the `permissionService` struct returns a channel for permission notifications, which can be used to monitor permission requests and responses.

```mermaid
flowchart TD
A[Tool Invocation] --> B[Log Event]
B --> C[slog]
C --> D[Log File]
A --> E[Publish Event]
E --> F[MCPEvent]
F --> G[Event Channel]
G --> H[Monitor]
A --> I[Permission Request]
I --> J[Permission Notification]
J --> K[Notification Channel]
K --> L[Monitor]
```

**Diagram sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L216-L218)
- [permission.go](file://internal/permission/permission.go#L211-L213)

**Section sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L216-L218)
- [permission.go](file://internal/permission/permission.go#L211-L213)
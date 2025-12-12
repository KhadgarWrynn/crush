# Tool Configuration

<cite>
**Referenced Files in This Document**   
- [crush.json](file://crush.json)
- [tools.go](file://internal/llm/tools/tools.go)
- [permission.go](file://internal/permission/permission.go)
- [bash.go](file://internal/llm/tools/bash.go)
- [edit.go](file://internal/llm/tools/edit.go)
- [view.go](file://internal/llm/tools/view.go)
- [grep.go](file://internal/llm/tools/grep.go)
- [agent-tool.go](file://internal/llm/agent/agent-tool.go)
- [agent.go](file://internal/llm/agent/agent.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Tool Configuration in crush.json](#tool-configuration-in-crushjson)
3. [Built-in Tools Overview](#built-in-tools-overview)
4. [Tool Registration and Execution Flow](#tool-registration-and-execution-flow)
5. [Tool Permissions System](#tool-permissions-system)
6. [Tool-Specific Settings](#tool-specific-settings)
7. [YOLO Mode and Security Considerations](#yolo-mode-and-security-considerations)
8. [Common Configuration Pitfalls](#common-configuration-pitfalls)
9. [Best Practices](#best-practices)
10. [Conclusion](#conclusion)

## Introduction
This document provides comprehensive guidance on configuring tools in Crush, an AI-powered development environment. It covers how to enable, disable, and customize built-in tools through the tools field in crush.json, explains the permission system that governs tool access, and details how tools are registered, executed, and exposed to AI agents. The document also addresses security considerations, common configuration pitfalls, and best practices for managing tool execution safely.

**Section sources**
- [crush.json](file://crush.json#L1-L9)

## Tool Configuration in crush.json
The crush.json configuration file serves as the primary mechanism for customizing tool behavior in Crush. This JSON file allows users to define various settings that control how tools are accessed and executed within the environment. The configuration supports multiple levels of customization, from enabling or disabling specific tools to defining complex permission rules.

The crush.json file follows a hierarchical structure where tool-related configurations are defined under specific keys. Users can specify tool availability, set execution parameters, and define permission policies that govern how tools interact with the system. The configuration is loaded at startup and applies to all tool operations throughout the session.

Configuration options in crush.json are designed to be intuitive and flexible, allowing both simple and advanced use cases. The file supports environment variable expansion, enabling dynamic configuration based on the runtime environment. Additionally, Crush respects configuration precedence, with local project configurations taking priority over global settings.

```mermaid
flowchart TD
A[crush.json Configuration] --> B[Load Configuration]
B --> C{Configuration Type}
C --> D[Local Project]
C --> E[Global]
C --> F[Ephemeral]
D --> G[Apply Settings]
E --> G
F --> G
G --> H[Initialize Tools]
H --> I[Start Crush Environment]
```

**Diagram sources**
- [crush.json](file://crush.json#L1-L9)
- [config.go](file://internal/config/config.go#L1-L50)

**Section sources**
- [crush.json](file://crush.json#L1-L9)
- [config.go](file://internal/config/config.go#L1-L50)

## Built-in Tools Overview
Crush provides a comprehensive suite of built-in tools designed to enhance AI agent capabilities in development environments. These tools include view, edit, write, bash, grep, and others, each serving specific purposes in code manipulation and system interaction. The tools are implemented as Go structs that conform to the BaseTool interface, ensuring consistent behavior across the tool ecosystem.

The view tool enables file reading with line numbers and context, while the edit tool facilitates precise text replacement in files. The write tool provides functionality for overwriting entire files, and the bash tool allows execution of shell commands in a persistent session. The grep tool offers fast content search capabilities, finding files containing specific text or patterns. Additional tools like glob, ls, and fetch extend the functionality to directory listing, file discovery, and web resource retrieval.

Each tool is designed with specific use cases in mind and includes detailed descriptions that guide AI agents on proper usage. The tools incorporate safety measures and limitations to prevent misuse, such as banned commands in the bash tool and output truncation in various tools to prevent overwhelming responses.

```mermaid
classDiagram
class BaseTool {
<<interface>>
+Info() ToolInfo
+Name() string
+Run(ctx context.Context, params ToolCall) (ToolResponse, error)
}
class ViewTool {
-lspClients map[string]*lsp.Client
-workingDir string
-permissions permission.Service
+Name() string
+Info() ToolInfo
+Run(ctx context.Context, call ToolCall) (ToolResponse, error)
}
class EditTool {
-lspClients map[string]*lsp.Client
-permissions permission.Service
-files history.Service
-workingDir string
+Name() string
+Info() ToolInfo
+Run(ctx context.Context, call ToolCall) (ToolResponse, error)
}
class BashTool {
-permissions permission.Service
-workingDir string
+Name() string
+Info() ToolInfo
+Run(ctx context.Context, call ToolCall) (ToolResponse, error)
}
class GrepTool {
-workingDir string
+Name() string
+Info() ToolInfo
+Run(ctx context.Context, call ToolCall) (ToolResponse, error)
}
BaseTool <|-- ViewTool
BaseTool <|-- EditTool
BaseTool <|-- BashTool
BaseTool <|-- GrepTool
```

**Diagram sources**
- [tools.go](file://internal/llm/tools/tools.go#L68-L72)
- [view.go](file://internal/llm/tools/view.go#L30-L34)
- [edit.go](file://internal/llm/tools/edit.go#L40-L45)
- [bash.go](file://internal/llm/tools/bash.go#L29-L32)
- [grep.go](file://internal/llm/tools/grep.go#L91-L93)

**Section sources**
- [tools.go](file://internal/llm/tools/tools.go#L68-L72)
- [view.go](file://internal/llm/tools/view.go#L30-L34)
- [edit.go](file://internal/llm/tools/edit.go#L40-L45)
- [bash.go](file://internal/llm/tools/bash.go#L29-L32)
- [grep.go](file://internal/llm/tools/grep.go#L91-L93)

## Tool Registration and Execution Flow
The tool registration and execution flow in Crush follows a systematic process that begins with agent initialization and culminates in tool invocation by AI agents. When an agent is created, the NewAgent function initializes all available tools based on the current configuration and required services. This initialization occurs through the toolFn function, which creates instances of each tool with appropriate dependencies.

During registration, tools are instantiated with necessary services such as permission management, LSP clients, and file history tracking. The NewBashTool, NewEditTool, NewViewTool, and other New*Tool functions handle the creation of specific tool instances, injecting required dependencies like the permission service and working directory path. These tools are then collected into a slice and made available to the agent.

When an AI agent needs to perform an action, it selects the appropriate tool and prepares a ToolCall with specific parameters. The execution flow begins when the agent calls streamAndHandleEvents, which processes the tool call through the provider interface. The system then locates the appropriate tool implementation and invokes its Run method within the execution context.

The execution context includes session and message identifiers, allowing tools to track their operations within the broader conversation flow. Each tool's Run method performs the requested operation, enforces permissions, and returns a ToolResponse that is processed back through the agent system.

```mermaid
sequenceDiagram
participant Agent as AI Agent
participant AgentService as Agent Service
participant Tool as Tool Implementation
participant Permission as Permission Service
Agent->>AgentService : Request action
AgentService->>AgentService : Determine appropriate tool
AgentService->>AgentService : Prepare ToolCall
AgentService->>Tool : Invoke Run() method
Tool->>Permission : Request permission (if needed)
Permission-->>Tool : Permission granted/denied
alt Permission granted
Tool->>Tool : Execute operation
Tool-->>AgentService : Return ToolResponse
AgentService-->>Agent : Process result
else Permission denied
Tool-->>AgentService : Return error
AgentService-->>Agent : Handle error
end
```

**Diagram sources**
- [agent.go](file://internal/llm/agent/agent.go#L92-L236)
- [tools.go](file://internal/llm/tools/tools.go#L71-L71)
- [permission.go](file://internal/permission/permission.go#L125-L203)

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L92-L236)
- [tools.go](file://internal/llm/tools/tools.go#L71-L71)
- [permission.go](file://internal/permission/permission.go#L125-L203)

## Tool Permissions System
The tool permissions system in Crush provides a robust security framework that governs access to potentially sensitive operations. This system is implemented through the permission.Service interface and its concrete implementation, permissionService, which manages permission requests, grants, and denials. The permission system acts as a gatekeeper for tools that perform file modifications, shell command execution, or access to external resources.

When a tool requires elevated privileges, it calls the Request method on the permission service, passing a CreatePermissionRequest with details about the operation. The permission service evaluates the request against several criteria, including explicit allowlists, session auto-approval status, and previously granted persistent permissions. The system checks if the tool/action combination exists in the allowedTools list or if the session has been marked for auto-approval.

For file operations, the permission system verifies the file path and ensures it falls within acceptable boundaries. When accessing files outside the working directory, explicit permission is required. The system maintains a record of granted permissions within the session, allowing repeated operations of the same type without additional prompts.

The permission service also supports persistent permissions, which are stored for the duration of the session and applied to subsequent similar requests. This reduces friction for repetitive operations while maintaining security. The system broadcasts permission events through a pubsub broker, enabling UI components to display permission requests and outcomes.

```mermaid
flowchart TD
A[Tool Request] --> B{Requires Permission?}
B --> |Yes| C[Create Permission Request]
C --> D[Check Allowlist]
D --> E{In Allowlist?}
E --> |Yes| F[Auto-Grant]
E --> |No| G[Check Auto-Approve Session]
G --> H{Auto-Approved?}
H --> |Yes| F
H --> |No| I[Check Persistent Permissions]
I --> J{Previously Granted?}
J --> |Yes| F
J --> |No| K[User Prompt]
K --> L{User Grants?}
L --> |Yes| M[Grant Permission]
L --> |No| N[Deny Request]
M --> O[Execute Tool]
N --> P[Return Error]
F --> O
B --> |No| O
```

**Diagram sources**
- [permission.go](file://internal/permission/permission.go#L45-L234)
- [bash.go](file://internal/llm/tools/bash.go#L372-L386)
- [edit.go](file://internal/llm/tools/edit.go#L220-L235)

**Section sources**
- [permission.go](file://internal/permission/permission.go#L45-L234)
- [bash.go](file://internal/llm/tools/bash.go#L372-L386)
- [edit.go](file://internal/llm/tools/edit.go#L220-L235)

## Tool-Specific Settings
Each built-in tool in Crush supports specific configuration settings that control its behavior and execution parameters. These settings are defined in the tool's Info method, which returns a ToolInfo struct containing the tool's name, description, parameters, and required fields. The parameters field defines the configurable options available for each tool, including execution timeouts, sandboxing options, and argument validation rules.

The bash tool, for example, supports a timeout parameter that specifies the maximum execution time in milliseconds, with a default of 1 minute and a maximum of 10 minutes. It also includes a command parameter that specifies the shell command to execute. The edit tool provides parameters for file_path, old_string, new_string, and replace_all, enabling precise text replacement operations with configurable scope.

The grep tool includes parameters for pattern, path, include, and literal_text, allowing users to control search behavior and scope. The view tool supports offset and limit parameters to control which portion of a file is read. These parameters are validated before execution, ensuring that tools receive properly formatted input.

Tool-specific settings are enforced through the tool's Run method, which parses the input parameters and applies appropriate defaults or restrictions. For example, the bash tool enforces a maximum output length of 30,000 characters and automatically truncates longer outputs. The system also validates that required parameters are present and properly formatted before executing any tool operation.

```mermaid
erDiagram
TOOL ||--o{ PARAMETER : has
TOOL {
string name
string description
}
PARAMETER {
string name
string type
string description
boolean required
}
TOOL ||--o{ VALIDATION_RULE : enforces
VALIDATION_RULE {
string rule_type
string rule_value
}
TOOL ||--o{ EXECUTION_SETTING : configures
EXECUTION_SETTING {
string setting_name
string default_value
string max_value
string min_value
}
class TOOL {
BashTool
EditTool
ViewTool
GrepTool
}
class PARAMETER {
command: string
timeout: number
file_path: string
old_string: string
new_string: string
replace_all: boolean
pattern: string
path: string
include: string
literal_text: boolean
offset: integer
limit: integer
}
class EXECUTION_SETTING {
DefaultTimeout: 60000
MaxTimeout: 600000
MaxOutputLength: 30000
DefaultReadLimit: 2000
MaxLineLength: 2000
}
```

**Diagram sources**
- [bash.go](file://internal/llm/tools/bash.go#L322-L337)
- [edit.go](file://internal/llm/tools/edit.go#L120-L143)
- [view.go](file://internal/llm/tools/view.go#L96-L115)
- [grep.go](file://internal/llm/tools/grep.go#L155-L178)

**Section sources**
- [bash.go](file://internal/llm/tools/bash.go#L322-L337)
- [edit.go](file://internal/llm/tools/edit.go#L120-L143)
- [view.go](file://internal/llm/tools/view.go#L96-L115)
- [grep.go](file://internal/llm/tools/grep.go#L155-L178)

## YOLO Mode and Security Considerations
YOLO (You Only Live Once) mode in Crush represents a configuration state where security restrictions are minimized for increased productivity. While this mode can accelerate development by reducing permission prompts, it introduces significant security risks that must be carefully managed. The system provides several safeguards to mitigate these risks while maintaining functionality.

The bash tool implements a comprehensive security model that bans potentially dangerous commands and system modifications. Commands like sudo, su, apt-get, and other package managers are explicitly prohibited to prevent unauthorized system changes. The tool also blocks network download utilities like curl and wget to prevent external resource fetching without explicit permission.

For file operations, tools like edit and write enforce strict validation rules to prevent accidental data loss. The edit tool requires exact matching of old_string content, including whitespace and indentation, to ensure precise replacements. It also verifies that files have been recently read before allowing modifications, preventing stale content updates.

The permission system provides an additional layer of security by requiring explicit approval for sensitive operations. Even in YOLO mode, critical actions like file deletions or system modifications typically require confirmation. The system maintains an allowlist of permitted tool/action combinations that can bypass certain checks, but this list is carefully curated to minimize risk.

Security considerations also extend to input validation and output handling. Tools validate all input parameters and sanitize outputs to prevent injection attacks. The system implements output truncation to prevent overwhelming responses and includes metadata in responses to provide context about execution environment and results.

```mermaid
flowchart TD
A[YOLO Mode Enabled] --> B{Operation Type}
B --> C[File Read]
B --> D[File Write]
B --> E[Shell Command]
B --> F[System Modification]
C --> G[Low Risk]
D --> H{Permission Check}
E --> I{Command Validation}
F --> J[Blocked]
H --> |Granted| K[Execute]
H --> |Denied| L[Request Approval]
I --> |Allowed| M[Execute]
I --> |Banned| N[Reject]
K --> O[Success]
L --> P[User Decision]
M --> O
N --> Q[Error]
P --> |Approved| K
P --> |Denied| Q
style A fill:#f9f,stroke:#333,stroke-width:2px
style J fill:#f00,stroke:#333,stroke-width:2px
```

**Diagram sources**
- [bash.go](file://internal/llm/tools/bash.go#L44-L115)
- [edit.go](file://internal/llm/tools/edit.go#L71-L92)
- [permission.go](file://internal/permission/permission.go#L138-L141)

**Section sources**
- [bash.go](file://internal/llm/tools/bash.go#L44-L115)
- [edit.go](file://internal/llm/tools/edit.go#L71-L92)
- [permission.go](file://internal/permission/permission.go#L138-L141)

## Common Configuration Pitfalls
Several common configuration pitfalls can occur when setting up tools in Crush, potentially leading to security vulnerabilities or operational issues. One frequent issue is overly permissive tool access, where users grant excessive permissions to tools without considering the potential risks. This can happen when the allowedTools list in configuration includes broad patterns that enable unintended tool combinations.

Another common pitfall is missing dependencies, where required services like LSP clients or permission handlers are not properly initialized before tool registration. This can lead to runtime errors when tools attempt to access uninitialized services. For example, the edit tool requires LSP clients for diagnostics, and failing to initialize these can result in incomplete functionality.

Configuration errors in crush.json can also cause issues, such as incorrect JSON syntax, invalid tool names, or malformed parameter definitions. These errors may prevent tools from being properly registered or cause unexpected behavior during execution. Users may also encounter issues with environment variable expansion, where variables are not properly resolved in configuration values.

A subtle but important pitfall involves the interaction between different tool restrictions. For instance, the bash tool's banned commands list and the permission system's allowlist may conflict, leading to confusing behavior where some commands are blocked by multiple mechanisms. Understanding the hierarchy and interaction of these restrictions is crucial for effective configuration.

```mermaid
graph TD
A[Common Configuration Pitfalls] --> B[Overly Permissive Access]
A --> C[Missing Dependencies]
A --> D[Syntax Errors]
A --> E[Environment Issues]
A --> F[Restriction Conflicts]
B --> G[Security Vulnerabilities]
C --> H[Runtime Errors]
D --> I[Configuration Failure]
E --> J[Variable Resolution Issues]
F --> K[Unpredictable Behavior]
style B fill:#ffcccc,stroke:#333
style C fill:#ffcccc,stroke:#333
style D fill:#ffcccc,stroke:#333
style E fill:#ffcccc,stroke:#333
style F fill:#ffcccc,stroke:#333
```

**Section sources**
- [crush.json](file://crush.json#L1-L9)
- [agent.go](file://internal/llm/agent/agent.go#L184-L194)
- [config.go](file://internal/config/config.go#L1-L50)

## Best Practices
Implementing best practices for tool configuration in Crush ensures both security and optimal performance. The primary recommendation is to follow the principle of least privilege, granting tools only the permissions necessary for their intended functions. This minimizes the potential impact of security breaches or unintended operations.

For production environments, avoid using YOLO mode and instead configure explicit permission rules that balance security with usability. Regularly review and audit the allowedTools list to ensure it doesn't contain overly broad patterns that could enable unintended tool combinations. Use specific tool names rather than wildcards when possible.

When configuring tools, ensure all dependencies are properly initialized before tool registration. This includes setting up LSP clients, permission services, and file history tracking. Validate configuration files for correct syntax and proper environment variable expansion to prevent runtime issues.

For security-critical operations, implement multi-layered protection by combining tool-specific restrictions with the permission system. For example, use both the bash tool's banned commands list and the permission system's allowlist to create redundant safeguards against dangerous operations.

Regularly update tool configurations to reflect changes in project requirements and security policies. Document configuration decisions and maintain version control for crush.json files to track changes over time. This enables easier troubleshooting and ensures consistent behavior across different environments.

```mermaid
flowchart LR
A[Best Practices] --> B[Least Privilege]
A --> C[Explicit Permissions]
A --> D[Dependency Management]
A --> E[Configuration Validation]
A --> F[Multi-Layer Security]
A --> G[Regular Updates]
A --> H[Documentation]
B --> I[Minimize Risk]
C --> J[Control Access]
D --> K[Prevent Errors]
E --> L[Ensure Reliability]
F --> M[Enhance Protection]
G --> N[Stay Current]
H --> O[Improve Maintainability]
```

**Section sources**
- [permission.go](file://internal/permission/permission.go#L138-L141)
- [agent.go](file://internal/llm/agent/agent.go#L184-L194)
- [config.go](file://internal/config/config.go#L1-L50)

## Conclusion
Effective tool configuration in Crush requires a balanced approach that considers both functionality and security. By understanding the tool registration and execution flow, leveraging the permission system effectively, and following best practices for configuration, users can create a powerful yet secure development environment. The comprehensive suite of built-in tools, combined with flexible configuration options, enables AI agents to perform complex development tasks while maintaining appropriate safeguards.

Proper configuration involves careful consideration of tool-specific settings, awareness of common pitfalls, and implementation of security best practices. The system's layered approach to security, combining tool-level restrictions with centralized permission management, provides robust protection against potential risks. As Crush continues to evolve, maintaining up-to-date configurations and staying informed about new features and security enhancements will be essential for optimal performance and safety.
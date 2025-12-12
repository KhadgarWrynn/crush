# MCP Integration

<cite>
**Referenced Files in This Document**   
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go)
- [config.go](file://internal/config/config.go)
- [mcp.go](file://internal/tui/components/mcp/mcp.go)
- [tools.go](file://internal/llm/tools/tools.go)
- [permission.go](file://internal/permission/permission.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [MCP Architecture Overview](#mcp-architecture-overview)
3. [Configuration and Connection Management](#configuration-and-connection-management)
4. [Tool Discovery and Registration](#tool-discovery-and-registration)
5. [Protocol Flow and Execution](#protocol-flow-and-execution)
6. [Security and Permission Model](#security-and-permission-model)
7. [Performance Considerations](#performance-considerations)
8. [Troubleshooting Guide](#troubleshooting-guide)
9. [Conclusion](#conclusion)

## Introduction
The Model Context Protocol (MCP) integration enables the agent system to extend its capabilities through external tool servers. This document details how MCP allows dynamic discovery and invocation of remote tools based on user requests and configuration. The implementation in `mcp-tools.go` provides connection management, tool discovery, and request routing functionality that allows agents to securely execute remote tools within defined permission boundaries. The system supports multiple transport types including stdio, HTTP, and SSE, enabling flexible integration with various tool server implementations.

## MCP Architecture Overview

```mermaid
graph TD
subgraph "Agent System"
A[Agent] --> B[MCP Client Manager]
B --> C[Connection Pool]
C --> D[Tool Registry]
D --> E[Permission Service]
E --> F[User Interface]
end
subgraph "External Tool Servers"
G[MCP Server 1]
H[MCP Server 2]
I[MCP Server N]
end
B --> |HTTP/SSE/Stdio| G
B --> |HTTP/SSE/Stdio| H
B --> |HTTP/SSE/Stdio| I
F --> |User Requests| A
A --> |Tool Invocation| D
D --> |Permission Check| E
E --> |Approval/Denial| F
D --> |Execute| B
B --> |Call Tool| G
G --> |Response| B
B --> |Response| D
D --> |Response| A
A --> |Response| F
style A fill:#4CAF50,stroke:#388E3C
style B fill:#2196F3,stroke:#1976D2
style D fill:#FF9800,stroke:#F57C00
style E fill:#9C27B0,stroke:#7B1FA2
style F fill:#607D8B,stroke:#455A64
style G fill:#00BCD4,stroke:#0097A7
style H fill:#00BCD4,stroke:#0097A7
style I fill:#00BCD4,stroke:#0097A7
```

**Diagram sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L77-L83)
- [permission.go](file://internal/permission/permission.go#L57-L73)

**Section sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L1-L394)
- [config.go](file://internal/config/config.go#L98-L117)

## Configuration and Connection Management

MCP integration is configured through the application's configuration system, where each MCP server is defined with specific connection parameters. The system supports three connection types: stdio, HTTP, and SSE, each with distinct configuration requirements. For stdio connections, the `Command` field specifies the executable to launch, while HTTP and SSE connections require a `URL` endpoint. All connection types support optional environment variables, arguments, headers, and timeout settings.

Connection management is handled by the `createMcpClient` function, which instantiates the appropriate client based on the configured type. The system maintains a connection pool through `mcpClients`, a thread-safe map that stores active client instances. Each client undergoes initialization with protocol version and client information before becoming available for tool calls. The connection lifecycle includes state tracking through `MCPState` (Disabled, Starting, Connected, Error), with automatic reconnection attempts when connections fail.

```mermaid
stateDiagram-v2
[*] --> Idle
Idle --> Starting : Configuration detected
Starting --> Connected : Initialization successful
Starting --> Error : Connection/initialization failed
Connected --> Error : Ping timeout or call failure
Error --> Starting : Retry attempt
Error --> Disabled : Manual disable
Connected --> Idle : Shutdown
note right of Starting
Establishes connection based on type :
- Stdio : Launches command with args
- HTTP : Creates streamable client
- SSE : Creates SSE client
end note
note left of Connected
Client is ready for tool calls
Periodic pings maintain connection
Tools are discovered and registered
end note
```

**Diagram sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L351-L383)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L324-L349)

**Section sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L351-L383)
- [config.go](file://internal/config/config.go#L105-L116)

## Tool Discovery and Registration

The MCP system dynamically discovers tools from connected servers through the `ListTools` protocol method. During initialization, the `doGetMCPTools` function asynchronously connects to all configured MCP servers and retrieves their available tools. Each discovered tool is wrapped in an `McpTool` struct that implements the `BaseTool` interface, making it compatible with the agent's tool execution system.

Tool registration follows a structured process:
1. Connection to the MCP server is established
2. The client initializes with protocol version and client information
3. `ListTools` request retrieves all available tools from the server
4. Each tool is wrapped in an `McpTool` instance with proper naming, permissions, and working directory context
5. Tools are added to the global tool registry for agent access

The naming convention for MCP tools follows the pattern `mcp_{serverName}_{toolName}`, ensuring unique identification across multiple servers. Tool metadata including description, parameters, and required fields are preserved from the server's schema, allowing the agent to properly format tool calls.

```mermaid
flowchart TD
A[Start Tool Discovery] --> B{MCP Server Configured?}
B --> |No| C[Skip Server]
B --> |Yes| D{Server Disabled?}
D --> |Yes| E[Set State: Disabled]
D --> |No| F[Set State: Starting]
F --> G[Create MCP Client]
G --> H[Initialize Client]
H --> I{Success?}
I --> |No| J[Set State: Error]
I --> |Yes| K[Call ListTools]
K --> L{Success?}
L --> |No| M[Set State: Error]
L --> |Yes| N[Process Tools]
N --> O[Create McpTool Wrapper]
O --> P[Set State: Connected]
P --> Q[Register Tool]
Q --> R[Update Tool Count]
R --> S[Continue with Next Server]
style A fill:#2196F3,stroke:#1976D2
style C fill:#607D8B,stroke:#455A64
style E fill:#607D8B,stroke:#455A64
style F fill:#2196F3,stroke:#1976D2
style J fill:#F44336,stroke:#D32F2F
style M fill:#F44336,stroke:#D32F2F
style P fill:#4CAF50,stroke:#388E3C
style Q fill:#4CAF50,stroke:#388E3C
```

**Diagram sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L273-L321)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L194-L213)

**Section sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L273-L321)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L85-L90)

## Protocol Flow and Execution

The MCP protocol flow begins when an agent receives a user request that requires tool execution. The system follows a well-defined sequence from agent invocation to tool execution and response handling. When a tool call is initiated, the agent routes the request through the MCP client manager, which handles connection management, authentication, and protocol compliance.

The execution flow proceeds as follows:
1. Agent identifies the need for an MCP tool based on user request
2. Permission system checks if execution is authorized
3. MCP client manager retrieves or renews the appropriate client connection
4. Tool call parameters are serialized and sent to the remote server
5. Server executes the tool and returns structured results
6. Results are processed and returned to the agent for response generation

The `runTool` function handles the core execution logic, including parameter parsing, client connection, and response processing. Text content from tool responses is extracted and joined, while other content types are formatted appropriately. The system uses context-aware timeouts and error handling to ensure reliable operation even with unresponsive servers.

```mermaid
sequenceDiagram
participant User as User
participant Agent as Agent
participant MCP as MCP Client
participant Server as MCP Server
User->>Agent : Submit request requiring tool
Agent->>Agent : Parse request and identify tool
Agent->>Permission : Request execution permission
Permission-->>Agent : Permission granted/denied
alt Permission denied
Agent->>User : Return permission error
stop
end
Agent->>MCP : Get or renew client connection
MCP->>MCP : Check existing connection (Ping)
alt Connection valid
MCP-->>Agent : Return existing client
else Connection invalid/expired
MCP->>MCP : Create new client connection
MCP->>Server : Initialize protocol
MCP-->>Agent : Return new client
end
Agent->>MCP : Call tool with parameters
MCP->>Server : Send CallTool request
Server->>Server : Execute tool logic
Server-->>MCP : Return tool result
MCP->>Agent : Process and format response
Agent->>User : Return tool result in response
Note over MCP,Server : All communication follows<br/>MCP protocol specifications<br/>with proper error handling
```

**Diagram sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L113-L142)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L144-L168)

**Section sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L113-L142)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L171-L193)

## Security and Permission Model

The MCP integration implements a comprehensive security model that protects against unauthorized tool execution and data exposure. All remote tool calls are subject to the same permission system as local tools, ensuring consistent security policies across all capabilities. The permission model operates on multiple levels: connection security, execution authorization, and input validation.

When an MCP tool is invoked, the system creates a permission request containing the session ID, tool call ID, tool name, action type, parameters, and working directory path. This request is evaluated against several criteria:
- Whether the tool/action combination is in the allowlist
- Whether the current session has auto-approval enabled
- Whether the user has previously granted persistent permissions for this tool
- Explicit user approval through the permission interface

The `McpTool.Run` method integrates with the permission service before executing any remote calls, ensuring that all tool executions are properly authorized. Input parameters are validated through JSON unmarshaling, and any parsing errors result in immediate rejection of the tool call. The system also supports sandboxing through working directory restrictions and environment variable isolation.

```mermaid
flowchart TD
A[Tool Execution Request] --> B{Built-in Tool?}
B --> |Yes| C[Direct Execution]
B --> |No| D{MCP Tool?}
D --> |No| E[Reject]
D --> |Yes| F[Create Permission Request]
F --> G{Skip Requests Enabled?}
G --> |Yes| H[Auto-approve]
G --> |No| I{Tool in Allowlist?}
I --> |Yes| J[Auto-approve]
I --> |No| K{Session Auto-approved?}
K --> |Yes| L[Auto-approve]
K --> |No| M{Persistent Permission?}
M --> |Yes| N[Auto-approve]
M --> |No| O[Request User Approval]
H --> P[Execute Tool]
J --> P
L --> P
N --> P
O --> Q{User Grants Permission?}
Q --> |Yes| R[Store Permission]
R --> P
Q --> |No| S[Reject Execution]
P --> T[Execute via MCP Client]
T --> U[Return Result]
S --> U
style F fill:#2196F3,stroke:#1976D2
style O fill:#FF9800,stroke:#F57C00
style P fill:#4CAF50,stroke:#388E3C
style S fill:#F44336,stroke:#D32F2F
```

**Diagram sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L171-L193)
- [permission.go](file://internal/permission/permission.go#L125-L203)

**Section sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L171-L193)
- [permission.go](file://internal/permission/permission.go#L16-L55)

## Performance Considerations

The MCP integration involves trade-offs between local tool execution and remote calls, with performance implications that affect user experience. Remote tool calls introduce network latency, serialization overhead, and connection management costs that are absent in local execution. The system implements several optimization strategies to mitigate these performance impacts.

Connection pooling is achieved through the `mcpClients` map, which maintains persistent connections to MCP servers and reuses them for subsequent calls. This avoids the overhead of establishing new connections for each tool invocation. The system also implements connection health checking through periodic pings, allowing it to detect and recover from stale connections without impacting user requests.

For high-latency operations, the system uses asynchronous initialization during startup, allowing multiple MCP servers to be connected in parallel rather than sequentially. The `doGetMCPTools` function employs goroutines to initialize each configured server concurrently, significantly reducing startup time when multiple MCP servers are configured.

Caching opportunities exist at multiple levels:
- Connection state caching through the persistent client pool
- Tool schema caching by storing discovered tools in the registry
- Response caching for idempotent tool calls (implementation dependent)

The timeout configuration, with a default of 15 seconds, balances responsiveness with the need to accommodate slower tool executions. This can be adjusted per MCP server based on expected performance characteristics.

**Section sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L273-L321)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L153-L158)
- [config.go](file://internal/config/config.go#L113-L113)

## Troubleshooting Guide

Common issues with MCP integration typically fall into connection failures, tool schema incompatibilities, and permission problems. This section provides guidance for diagnosing and resolving these issues.

**Connection Failures:**
- Verify the MCP server is running and accessible
- Check configuration parameters (command, URL, headers)
- Ensure required environment variables are set
- Validate network connectivity and firewall rules
- Check server logs for startup errors

**Tool Schema Incompatibilities:**
- Ensure the MCP server implements the expected protocol version
- Verify tool parameter schemas match expected formats
- Check for proper JSON serialization of input parameters
- Validate that required fields are provided in tool calls
- Confirm tool names and signatures match between client and server

**Permission Issues:**
- Verify the tool is not blocked by the permission system
- Check if the session has appropriate permissions
- Ensure working directory permissions are correctly set
- Validate that required approval has been granted
- Review allowlist configuration for the tool/action combination

**Diagnostic Tools:**
The system provides several mechanisms for troubleshooting:
- MCP state monitoring through `GetMCPStates()` and UI indicators
- Detailed logging of connection and initialization attempts
- Event subscription via `SubscribeMCPEvents()` for real-time monitoring
- Configuration validation before attempting connections
- Graceful error handling with descriptive error messages

**Section sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L196-L202)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L325-L329)
- [mcp.go](file://internal/tui/components/mcp/mcp.go#L42-L83)

## Conclusion

The MCP integration provides a robust framework for extending agent capabilities through external tool servers. By implementing standardized connection management, tool discovery, and secure execution protocols, the system enables flexible integration with diverse tool implementations. The architecture balances performance through connection pooling and parallel initialization while maintaining security through comprehensive permission controls and input validation.

Key strengths of the implementation include support for multiple transport types, dynamic tool discovery, and seamless integration with the existing tool execution framework. The system's event-driven architecture allows for real-time monitoring and responsive error handling, while the permission model ensures consistent security policies across both local and remote tools.

Future enhancements could include response caching, enhanced error recovery mechanisms, and improved performance metrics collection. The current implementation provides a solid foundation for secure and efficient integration of external capabilities into the agent system.
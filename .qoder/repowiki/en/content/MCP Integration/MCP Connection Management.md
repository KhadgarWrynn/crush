# MCP Connection Management

<cite>
**Referenced Files in This Document**   
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go)
- [config.go](file://internal/config/config.go)
- [mcp.go](file://internal/tui/components/mcp/mcp.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Configuration and Initialization](#configuration-and-initialization)
3. [Connection Lifecycle](#connection-lifecycle)
4. [Error Handling and Reconnection](#error-handling-and-reconnection)
5. [State Management and Monitoring](#state-management-and-monitoring)
6. [Resource Cleanup](#resource-cleanup)
7. [Integration with Pub/Sub System](#integration-with-pubsub-system)

## Introduction
This document provides a comprehensive overview of the MCP (Model Context Protocol) connection management system within the Crush application. It details how MCP server connections are established, maintained, and monitored throughout the application lifecycle. The system supports multiple connection types (stdio, HTTP, SSE), handles configuration from external sources, manages connection states, and integrates with the application's pub/sub system for real-time status updates. The implementation focuses on reliability, error recovery, and efficient resource utilization.

## Configuration and Initialization

The MCP connection system is initialized during application startup based on configuration defined in the application's config structure. The configuration system defines the endpoints, connection parameters, and operational settings for each MCP server.

```mermaid
sequenceDiagram
participant App as Application
participant Config as Config System
participant MCP as MCP Connection Manager
participant Client as MCP Client
App->>Config : Load configuration
Config->>App : Return MCP configurations
App->>MCP : Initialize MCP clients
loop For each MCP config
MCP->>MCP : Set state to Starting
MCP->>Client : Create client based on type
alt stdio type
Client->>Client : NewStdioMCPClientWithOptions
else http type
Client->>Client : NewStreamableHttpClient
else sse type
Client->>Client : NewSSEMCPClient
end
MCP->>Client : Start client (non-stdio only)
MCP->>Client : Send Initialize request
Client->>MCP : Return initialized client
MCP->>MCP : Fetch available tools
MCP->>MCP : Update state to Connected
end
MCP->>App : Return initialized MCP tools
```

**Diagram sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L276-L321)
- [config.go](file://internal/config/config.go#L97-L116)

**Section sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L276-L321)
- [config.go](file://internal/config/config.go#L97-L116)

The configuration for MCP servers is defined by the `MCPConfig` struct which includes the following key properties:

:Command: Command to execute for stdio MCP servers (required for stdio type)
:URL: URL for HTTP or SSE MCP servers (required for http/sse types)
:Type: Connection type (stdio, sse, or http) - determines the transport mechanism
:Timeout: Connection timeout in seconds (defaults to 15 if not specified)
:Headers: HTTP headers to include in requests for HTTP/SSE connections
:Env: Environment variables to set for the MCP server process
:Args: Arguments to pass to the MCP server command
:Disabled: Boolean flag to disable the MCP server

During application initialization, the system processes all configured MCP servers. For each enabled MCP server, it creates a client instance based on the specified type and establishes a connection. The initialization sequence follows a specific order: client creation, startup (for non-stdio types), protocol initialization, and tool discovery.

## Connection Lifecycle

The MCP connection lifecycle consists of several distinct phases: creation, initialization, operation, and termination. Each phase is carefully managed to ensure reliable communication with MCP servers.

```mermaid
flowchart TD
A[Start] --> B{MCP Configured?}
B --> |No| C[Skip Initialization]
B --> |Yes| D[Set State: Starting]
D --> E{Type: stdio?}
E --> |Yes| F[Create Stdio Client]
E --> |No| G{Type: http?}
G --> |Yes| H[Create HTTP Client]
G --> |No| I[Create SSE Client]
F --> J[Auto-start Client]
H --> K[Call Start()]
I --> L[Call Start()]
J --> M[Send Initialize Request]
K --> M
L --> M
M --> N{Initialize Success?}
N --> |No| O[Set State: Error]
N --> |Yes| P[Set State: Connected]
P --> Q[Fetch Available Tools]
Q --> R[Register Tools]
R --> S[Ready for Operations]
```

**Diagram sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L323-L348)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L346-L393)

**Section sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L323-L393)

The connection lifecycle begins with client creation through the `createMcpClient` function, which instantiates the appropriate client type based on the configuration:

- **Stdio clients**: Created using `NewStdioMCPClientWithOptions` with the specified command, environment variables, and arguments
- **HTTP clients**: Created using `NewStreamableHttpClient` with the server URL and resolved headers
- **SSE clients**: Created using `NewSSEMCPClient` with the server URL and headers

After client creation, the system calls `Start()` for non-stdio clients, as stdio clients automatically start when created. The next step is protocol initialization, where the client sends an `Initialize` request containing the protocol version and client information (name and version). This handshake ensures compatibility between the client and server.

Once initialized, the system retrieves the list of available tools from the MCP server using the `ListTools` method. Each tool is wrapped in a `McpTool` adapter that implements the application's tool interface, making MCP tools available for use within the application.

## Error Handling and Reconnection

The MCP connection system implements robust error handling and automatic reconnection strategies to maintain reliable communication with MCP servers despite network issues or server restarts.

```mermaid
sequenceDiagram
participant ToolCall as Tool Execution
participant Client as MCP Client
participant Manager as Connection Manager
ToolCall->>Manager : getOrRenewClient()
Manager->>Client : Get existing client
Manager->>Client : Ping with timeout
alt Ping successful
Client->>Manager : Return client
Manager->>ToolCall : Proceed with tool call
else Ping failed
Manager->>Manager : Set state to Error
Manager->>Manager : Create new client
Manager->>Client : Initialize new connection
alt Initialization successful
Client->>Manager : Return new client
Manager->>Manager : Update state to Connected
Manager->>ToolCall : Proceed with tool call
else Initialization failed
Manager->>ToolCall : Return connection error
end
end
```

**Diagram sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L118-L168)

**Section sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L118-L168)

The system employs a health check mechanism before each tool execution through the `getOrRenewClient` function. This function attempts to ping the existing client connection with a timeout determined by the `mcpTimeout` function, which uses the configured timeout value or defaults to 15 seconds.

If the ping fails, indicating a broken connection, the system automatically creates a new client and reinitializes the connection. This reconnection process follows the same initialization sequence as during startup: client creation, startup (for non-stdio), and protocol initialization. This approach ensures that transient network issues or server restarts do not permanently disrupt MCP functionality.

The system also handles various error conditions during initialization:

- **Invalid configuration**: Returns specific errors for missing required fields (empty command for stdio, empty URL for http/sse)
- **Unsupported types**: Returns an error for unrecognized MCP types
- **Connection failures**: Closes the client and returns the error to the caller
- **Initialization failures**: Closes the client and returns the error

Additionally, the initialization process runs in separate goroutines with panic recovery, ensuring that failures in one MCP client do not affect others. Any panics are captured, logged, and converted to appropriate error states.

## State Management and Monitoring

The MCP system maintains comprehensive state information for each connected server, enabling monitoring, debugging, and user interface updates. The state management system uses thread-safe data structures to ensure consistency across concurrent operations.

```mermaid
classDiagram
class MCPState {
+Disabled
+Starting
+Connected
+Error
}
class MCPClientInfo {
+Name string
+State MCPState
+Error error
+Client *client.Client
+ToolCount int
+ConnectedAt time.Time
}
class MCPEvent {
+Type MCPEventType
+Name string
+State MCPState
+Error error
+ToolCount int
}
MCPClientInfo --> MCPState : has
MCPEvent --> MCPState : references
```

**Diagram sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L30-L64)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L66-L80)

**Section sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L30-L80)

The system tracks the state of each MCP client using the `MCPState` enum, which can be one of four values: Disabled, Starting, Connected, or Error. The current state of each client is stored in a thread-safe map (`mcpStates`) along with additional information in the `MCPClientInfo` struct.

The state is updated through the `updateMCPState` function, which not only updates the internal state but also publishes a state change event to the pub/sub system. This ensures that all interested components are notified of state changes in real-time.

The system provides several functions to query the current state:

:GetMCPStates: Returns the state of all MCP clients as a map
:GetMCPState: Returns the state of a specific MCP client
:SubscribeMCPEvents: Returns a channel for receiving MCP state change events

These functions enable both synchronous state queries and asynchronous event monitoring, providing flexibility for different use cases.

## Integration with Pub/Sub System

The MCP connection system integrates with the application's pub/sub system to provide real-time notifications about connection status changes. This integration enables various components, particularly the user interface, to react immediately to changes in MCP server availability.

```mermaid
flowchart LR
A[MCP Client] --> |State Change| B[updateMCPState]
B --> C[Update mcpStates Map]
B --> D[Publish Event]
D --> E[mcpBroker]
E --> F[SubscribeMCPEvents]
F --> G[UI Components]
F --> H[Logging System]
F --> I[Other Listeners]
```

**Diagram sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L225-L274)

**Section sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L225-L274)

The integration is implemented through the `mcpBroker`, which is a pub/sub broker for `MCPEvent` messages. Whenever the state of an MCP client changes, the `updateMCPState` function publishes an event of type `MCPEventStateChanged` containing the client name, new state, any error information, and tool count.

Components that need to monitor MCP status can subscribe to these events using the `SubscribeMCPEvents` function, which returns a channel that receives `MCPEvent` messages. This pattern is used by the TUI (Text User Interface) components to update the visual representation of MCP server status in real-time.

For example, the `RenderMCPList` function in the TUI components queries the current MCP states using `GetMCPStates` and renders appropriate icons and status messages based on the state (online, offline, error, disabled). This provides users with immediate feedback on the connectivity status of their MCP servers.

## Resource Cleanup

Proper resource cleanup is essential for maintaining application stability and preventing resource leaks. The MCP system implements a comprehensive shutdown procedure to gracefully terminate all connections and release associated resources.

```mermaid
flowchart TD
A[Application Shutdown] --> B[CloseMCPClients]
B --> C[Iterate mcpClients]
C --> D[Call Close() on each client]
D --> E[Client Cleanup]
E --> F[Close transport]
F --> G[Terminate processes]
G --> H[Release resources]
C --> I{More clients?}
I --> |Yes| C
I --> |No| J[Shutdown mcpBroker]
J --> K[Close event channels]
K --> L[Cleanup complete]
```

**Diagram sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L262-L274)

**Section sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L262-L274)

The cleanup process is coordinated through the `CloseMCPClients` function, which is designed to be called during application shutdown. This function performs two critical operations:

1. Iterates through all active MCP clients in the `mcpClients` map and calls their `Close()` method. This ensures that all network connections are properly terminated, any spawned processes are killed, and associated resources are released.

2. Shuts down the `mcpBroker` pub/sub system, closing all event channels and preventing further event publication or subscription.

This orderly shutdown process prevents resource leaks and ensures that the application can exit cleanly. The use of goroutines for client initialization and the thread-safe maps for state management ensure that the cleanup process can safely interact with potentially active operations.
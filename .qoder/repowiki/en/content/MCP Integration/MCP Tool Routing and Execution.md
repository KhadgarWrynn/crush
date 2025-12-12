# MCP Tool Routing and Execution

<cite>
**Referenced Files in This Document**   
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go)
- [tools.go](file://internal/llm/tools/tools.go)
- [config.go](file://internal/config/config.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Tool Discovery and Registration](#tool-discovery-and-registration)
3. [Capability Caching and State Management](#capability-caching-and-state-management)
4. [Request Routing Mechanism](#request-routing-mechanism)
5. [Bidirectional Message Format](#bidirectional-message-format)
6. [Parameter Validation and Transformation](#parameter-validation-and-transformation)
7. [Concurrency and Timeout Handling](#concurrency-and-timeout-handling)
8. [Error Propagation](#error-propagation)

## Introduction
This document details the MCP (Model Context Protocol) tool routing and execution system within the Crush application. It explains how MCP servers are discovered, registered, and invoked, covering the complete lifecycle from connection setup to tool execution and response handling. The system enables AI agents to leverage external tools through standardized protocol interactions, with robust mechanisms for routing, validation, and error handling.

## Tool Discovery and Registration

The MCP tool discovery process begins during application initialization when the system reads configuration from `config.go`. MCP servers are defined in the configuration with their connection type (stdio, http, sse), command, URL, and other parameters. During startup, the `doGetMCPTools` function in `mcp-tools.go` processes all configured MCP servers in parallel.

For each MCP server, the system creates a client based on its type using `createMcpClient`, establishing connections via stdio, HTTP, or SSE transports. After connection, the client sends an `InitializeRequest` with protocol version and client information. Once initialized, the system calls `ListTools` to discover available tools on the server. Each discovered tool is wrapped in an `McpTool` struct that implements the `BaseTool` interface, with its name prefixed by "mcp_" followed by the server and tool names.

The discovery process handles different MCP types through conditional logic in `createMcpClient`, supporting stdio, HTTP, and SSE connections with appropriate client creation. Disabled MCP servers are skipped during initialization, and their state is set to `MCPStateDisabled`. The entire discovery process is concurrent, with each MCP server initialized in a separate goroutine to minimize startup time.

**Section sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L272-L321)
- [config.go](file://internal/config/config.go#L98-L117)

## Capability Caching and State Management

The MCP system maintains tool capabilities and client states using thread-safe data structures. The `mcpClients` variable is a `csync.Map` that caches client connections by MCP server name, preventing redundant connection establishment. Similarly, `mcpStates` tracks the state of each MCP client, storing information like connection status, error details, and tool count.

Client states are represented by the `MCPState` enum with values: `Disabled`, `Starting`, `Connected`, and `Error`. The `updateMCPState` function manages state transitions, updating the `mcpStates` map and publishing `MCPEvent` messages to a pubsub broker. This event-driven architecture allows UI components and other system parts to react to state changes in real-time.

The `GetMCPStates` function provides a snapshot of all MCP client states by collecting entries from the `mcpStates` map. This information is used by the TUI to display MCP server status, showing connection state, tool count, and error messages. The caching mechanism ensures that once a client is connected and its tools are discovered, subsequent tool invocations can proceed without re-initialization unless the connection fails.

State management includes automatic client renewal through `getOrRenewClient`, which pings existing clients and recreates them if the connection is lost. This ensures that tool invocations always use valid connections, enhancing system reliability.

```mermaid
classDiagram
class MCPState {
+MCPStateDisabled
+MCPStateStarting
+MCPStateConnected
+MCPStateError
}
class MCPClientInfo {
+Name string
+State MCPState
+Error error
+Client *client.Client
+ToolCount int
+ConnectedAt time.Time
}
class McpTool {
+mcpName string
+tool mcp.Tool
+permissions permission.Service
+workingDir string
}
class MCPEvent {
+Type MCPEventType
+Name string
+State MCPState
+Error error
+ToolCount int
}
McpTool --> MCPClientInfo : "uses"
MCPEvent --> MCPState : "references"
McpTool --> BaseTool : "implements"
note right of McpTool
Wraps MCP server tools and implements
the BaseTool interface for integration
with the agent system
end note
```

**Diagram sources **
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L26-L34)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L67-L74)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L84-L89)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L58-L64)

**Section sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L77-L83)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L221-L223)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L231-L252)

## Request Routing Mechanism

The request routing mechanism forwards tool calls from AI agents to the appropriate MCP server through a well-defined process. When an agent invokes a tool, the `Run` method of the `McpTool` struct is called, which first validates permissions using the permission service. The permission request includes details about the tool call, ensuring appropriate access control.

The core routing logic resides in the `runTool` function, which takes the MCP server name, tool name, and input parameters. It retrieves the appropriate client using `getOrRenewClient`, which ensures the client is active by pinging it and recreating the connection if necessary. This function handles the complete lifecycle of tool invocation, from client acquisition to response processing.

The routing system supports multiple MCP server types through the underlying mcp-go client library, abstracting transport differences. For stdio clients, the system spawns processes and communicates via standard input/output. For HTTP and SSE clients, it uses the respective protocols to send requests and receive responses. The routing logic is transparent to the agent, providing a uniform interface regardless of the underlying transport.

```mermaid
sequenceDiagram
participant Agent as AI Agent
participant McpTool as McpTool
participant Permission as Permission Service
participant Client as MCP Client
participant Server as MCP Server
Agent->>McpTool : Run(params)
McpTool->>Permission : Request permission
Permission-->>McpTool : Grant/Deny
alt Permission Denied
McpTool-->>Agent : Error
else Permission Granted
McpTool->>McpTool : getOrRenewClient()
McpTool->>Client : Ping client
alt Client Unresponsive
McpTool->>McpTool : createAndInitializeClient()
McpTool->>Client : Initialize
end
McpTool->>Client : CallTool(request)
Client->>Server : Send tool call
Server-->>Client : Return result
Client-->>McpTool : Result
McpTool-->>Agent : ToolResponse
end
```

**Diagram sources **
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L170-L192)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L112-L141)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L143-L168)

**Section sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L170-L192)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L112-L141)

## Bidirectional Message Format

The MCP system uses a bidirectional message format for tool invocation and result return, following the Model Context Protocol specification. Tool calls are encoded as JSON objects containing the tool name and input parameters, which are passed as a string to the `runTool` function. The input string is unmarshaled into a map of arguments, allowing flexible parameter handling.

The response format is standardized through the `ToolResponse` struct defined in `tools.go`, which includes fields for content type, content string, metadata, and error status. For MCP tool responses, the content is constructed by joining text content from the MCP server's response. The system handles both `TextContent` and other content types, converting non-text content to string representation.

The bidirectional communication follows a request-response pattern where each tool call generates exactly one response. The `CallToolRequest` contains the tool name and arguments, while the `CallToolResponse` contains an array of content elements. The system processes these elements sequentially, extracting text content and concatenating it into the final response.

Error propagation is handled consistently, with protocol-level errors and application-level errors both converted to `ToolResponse` objects with `IsError` set to true. This ensures that error information is conveyed back to the agent in a standardized format, regardless of the error source.

**Section sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L112-L141)
- [tools.go](file://internal/llm/tools/tools.go#L30-L34)

## Parameter Validation and Transformation

Parameter validation and transformation occur at multiple levels in the MCP tool execution pipeline. When a tool call is received, the input string is first validated by attempting to unmarshal it as JSON. If parsing fails, the system returns a structured error response using `NewTextErrorResponse`.

The `McpTool.Info()` method transforms the MCP server's tool schema into the internal `ToolInfo` format used by the agent system. This transformation maps the MCP tool's input schema properties and required fields to the corresponding fields in `ToolInfo`. The transformation preserves the original schema structure while adapting it to the agent's expectations.

During execution, the `runTool` function transforms the input parameters from the agent's format to the MCP protocol format by unmarshaling the JSON string into a map of arguments. These arguments are then passed directly to the MCP client's `CallTool` method. The response transformation occurs in reverse, with the MCP server's response content being converted to a string format suitable for the agent.

The system handles edge cases such as nil values in the schema by providing default empty slices and maps, ensuring consistent behavior even with incomplete schema definitions. This defensive programming approach prevents nil pointer dereferences and provides predictable behavior.

```mermaid
flowchart TD
Start([Tool Call Received]) --> ParseInput["Parse Input JSON"]
ParseInput --> InputValid{"Input Valid?"}
InputValid --> |No| ReturnParseError["Return Parse Error"]
InputValid --> |Yes| GetClient["Get or Renew Client"]
GetClient --> ClientValid{"Client Valid?"}
ClientValid --> |No| CreateClient["Create New Client"]
CreateClient --> InitializeClient["Initialize Client"]
InitializeClient --> CallTool["Call MCP Tool"]
ClientValid --> |Yes| CallTool
CallTool --> ProcessResponse["Process Response Content"]
ProcessResponse --> ExtractText["Extract TextContent"]
ExtractText --> HandleOther["Handle Other Content Types"]
HandleOther --> FormatOutput["Format Output String"]
FormatOutput --> ReturnSuccess["Return ToolResponse"]
ReturnParseError --> End([Response Returned])
ReturnSuccess --> End
```

**Diagram sources **
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L95-L110)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L112-L141)

**Section sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L95-L110)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L113-L116)

## Concurrency and Timeout Handling

The MCP system implements robust concurrency and timeout handling to ensure reliable operation. During initialization, `doGetMCPTools` processes multiple MCP servers concurrently using a WaitGroup, allowing parallel connection establishment. Each server is initialized in a separate goroutine, significantly reducing startup time for configurations with multiple MCP servers.

Timeout handling is implemented at multiple levels. The `mcpTimeout` function determines the timeout duration from the MCP configuration, defaulting to 15 seconds if not specified. This timeout is applied to critical operations like client initialization and tool calls using context timeouts. The `getOrRenewClient` function uses a timeout when pinging existing clients to detect unresponsive connections.

For ongoing operations, the system uses Go's context mechanism to propagate timeouts and cancellation signals. When a tool call is made, the context includes a timeout that will cancel the operation if it takes too long. This prevents hanging operations and ensures timely error reporting. The timeout value is configurable per MCP server, allowing different servers to have appropriate timeout settings based on their expected response times.

The system also handles panics during initialization through deferred recovery functions, converting panics to proper error states and preventing one failing MCP server from affecting others. This fault isolation ensures that the failure of one component doesn't compromise the entire system.

**Section sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L272-L321)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L143-L168)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L392-L394)

## Error Propagation

Error propagation in the MCP system follows a consistent pattern throughout the tool execution pipeline. Errors are handled at multiple levels and transformed into standardized `ToolResponse` objects that agents can understand. When a tool call fails, whether due to connection issues, protocol errors, or application-level problems, the system captures the error and returns it in a structured format.

The `runTool` function implements the primary error handling logic, catching errors from client operations and converting them to `ToolResponse` objects with `IsError` set to true. Network and protocol errors from the underlying mcp-go client are propagated directly, while internal errors like JSON parsing failures are wrapped in descriptive messages.

State-related errors are managed through the `updateMCPState` function, which sets the client state to `MCPStateError` and stores the error for diagnostic purposes. This state is visible to users through the TUI and can be queried programmatically. The pubsub event system also broadcasts state change events, allowing other components to react to errors.

Permission-related errors use a specific error type `permission.ErrorPermissionDenied`, which is returned directly from the `Run` method when permission checks fail. This allows the calling agent to distinguish between permission denials and other types of errors.

```mermaid
flowchart TD
Start([Tool Execution]) --> PermissionCheck["Check Permissions"]
PermissionCheck --> PermissionValid{"Permission Granted?"}
PermissionValid --> |No| ReturnPermissionError["Return Permission Denied"]
PermissionValid --> |Yes| ClientOperation["Perform Client Operation"]
ClientOperation --> OperationSuccess{"Operation Successful?"}
OperationSuccess --> |No| CaptureError["Capture Error"]
CaptureError --> TransformError["Transform to ToolResponse"]
TransformError --> ReturnError["Return Error Response"]
OperationSuccess --> |Yes| ProcessResult["Process Result"]
ProcessResult --> FormatResponse["Format Response"]
FormatResponse --> ReturnSuccess["Return Success Response"]
ReturnPermissionError --> End([Response Returned])
ReturnError --> End
ReturnSuccess --> End
```

**Diagram sources **
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L176-L189)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L112-L130)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L231-L252)

**Section sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L112-L130)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L176-L189)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L198-L202)
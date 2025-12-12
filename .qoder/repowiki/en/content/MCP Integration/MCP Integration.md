# MCP Integration

<cite>
**Referenced Files in This Document**   
- [crush.json](file://crush.json)
- [internal/llm/agent/mcp-tools.go](file://internal/llm/agent/mcp-tools.go)
- [internal/tui/components/mcp/mcp.go](file://internal/tui/components/mcp/mcp.go)
- [internal/config/config.go](file://internal/config/config.go)
</cite>

## Table of Contents
1. [MCP Integration](#mcp-integration)
2. [MCP Server Architecture and Connection Setup](#mcp-server-architecture-and-connection-setup)
3. [Tool Discovery and Registration](#tool-discovery-and-registration)
4. [Bidirectional Communication Patterns](#bidirectional-communication-patterns)
5. [Resource Management and Lifecycle Handling](#resource-management-and-lifecycle-handling)
6. [MCP Tool Presentation to AI Agents and Users](#mcp-tool-presentation-to-ai-agents-and-users)
7. [Configuration Options in crush.json](#configuration-options-in-crushjson)
8. [Popular MCP Servers and Capabilities](#popular-mcp-servers-and-capabilities)
9. [Security Considerations](#security-considerations)
10. [Troubleshooting Connection Issues](#troubleshooting-connection-issues)
11. [Request Routing and Response Processing in mcp-tools.go](#request-routing-and-response-processing-in-mcp-toolsgo)

## MCP Server Architecture and Connection Setup

The MCP (Model Context Protocol) integration in Crush enables external tools and services to extend the capabilities of AI agents through standardized protocol interfaces. The architecture is built around client-server communication patterns where Crush acts as the MCP client connecting to external MCP servers.

MCP connections are established during application initialization by processing the configuration in `crush.json`. The system supports three types of MCP connections:

- **stdio**: For local MCP servers launched as subprocesses
- **http**: For HTTP-based MCP servers
- **sse**: For Server-Sent Events based MCP servers

Each MCP server connection is managed through a state machine that tracks the lifecycle of the connection. The possible states are defined in the `MCPState` enum:

```go
type MCPState int

const (
	MCPStateDisabled MCPState = iota
	MCPStateStarting
	MCPStateConnected
	MCPStateError
)
```

When initializing MCP clients, the system iterates through all configured MCP servers in the configuration. For each enabled server, it creates a client connection using the appropriate transport based on the configured type. The initialization process is performed concurrently using goroutines to avoid blocking the startup process.

**Section sources**
- [internal/llm/agent/mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L0-L64)
- [internal/llm/agent/mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L276-L321)

## Tool Discovery and Registration

Tool discovery in the MCP system occurs after a successful connection to an MCP server. Once connected, the client calls the `ListTools` method to retrieve the available tools from the server. This process is handled by the `getTools` function in `mcp-tools.go`.

```go
func getTools(ctx context.Context, name string, permissions permission.Service, c *client.Client, workingDir string) []tools.BaseTool {
	result, err := c.ListTools(ctx, mcp.ListToolsRequest{})
	if err != nil {
		slog.Error("error listing tools", "error", err)
		updateMCPState(name, MCPStateError, err, nil, 0)
		c.Close()
		mcpClients.Del(name)
		return nil
	}
	mcpTools := make([]tools.BaseTool, 0, len(result.Tools))
	for _, tool := range result.Tools {
		mcpTools = append(mcpTools, &McpTool{
			mcpName:     name,
			tool:        tool,
			permissions: permissions,
			workingDir:  workingDir,
		})
	}
	return mcpTools
}
```

Each discovered tool is wrapped in an `McpTool` struct that implements the `tools.BaseTool` interface. The wrapper adds Crush-specific functionality including permission checking and context management. The tool name is prefixed with "mcp_" followed by the server name and tool name to ensure uniqueness across different MCP servers.

The discovered tools are then registered with the agent system and become available for use by AI agents. The number of tools discovered is tracked in the MCP client state and used for status reporting.

**Section sources**
- [internal/llm/agent/mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L191-L228)

## Bidirectional Communication Patterns

The MCP integration supports bidirectional communication between Crush and MCP servers through a request-response pattern. The communication flow involves several key components:

1. **Client Initialization**: The MCP client establishes a connection and sends an Initialize request
2. **Tool Discovery**: The client requests the list of available tools from the server
3. **Tool Execution**: The client calls specific tools with parameters
4. **Event Notification**: The system publishes state changes through an event broker

The bidirectional communication is implemented using the `pubsub` package, which provides an event broker for MCP events. The broker allows different components to subscribe to MCP state changes:

```go
// SubscribeMCPEvents returns a channel for MCP events
func SubscribeMCPEvents(ctx context.Context) <-chan pubsub.Event[MCPEvent] {
	return mcpBroker.Subscribe(ctx)
}
```

When an MCP client's state changes, an event is published to the broker:

```go
// updateMCPState updates the state of an MCP client and publishes an event
func updateMCPState(name string, state MCPState, err error, client *client.Client, toolCount int) {
	info := MCPClientInfo{
		Name:      name,
		State:     state,
		Error:     err,
		Client:    client,
		ToolCount: toolCount,
	}
	if state == MCPStateConnected {
		info.ConnectedAt = time.Now()
	}
	mcpStates.Set(name, info)

	// Publish state change event
	mcpBroker.Publish(pubsub.UpdatedEvent, MCPEvent{
		Type:      MCPEventStateChanged,
		Name:      name,
		State:     state,
		Error:     err,
		ToolCount: toolCount,
	})
}
```

This event-driven architecture enables real-time updates to the user interface and other components that need to react to MCP connection status changes.

```mermaid
sequenceDiagram
participant Crush as Crush Application
participant Client as MCP Client
participant Server as MCP Server
participant Broker as Event Broker
Crush->>Client : Initialize connection
Client->>Server : Initialize Request
Server-->>Client : Initialize Response
Client->>Server : ListTools Request
Server-->>Client : ListTools Response
Client->>Broker : Publish state change (Connected)
Broker-->>UI : Notify MCP status update
loop Tool Usage
Crush->>Client : CallTool Request
Client->>Server : CallTool Request
Server-->>Client : CallTool Response
Client-->>Crush : Return tool result
end
```

**Diagram sources**
- [internal/llm/agent/mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L225-L274)
- [internal/llm/agent/mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L191-L228)

## Resource Management and Lifecycle Handling

Resource management for MCP connections is handled through a combination of connection pooling, state tracking, and graceful shutdown procedures. The system maintains several global variables to track MCP client state:

```go
var (
	mcpToolsOnce sync.Once
	mcpTools     []tools.BaseTool
	mcpClients   = csync.NewMap[string, *client.Client]()
	mcpStates    = csync.NewMap[string, MCPClientInfo]()
	mcpBroker    = pubsub.NewBroker[MCPEvent]()
)
```

The `mcpClients` map stores active client connections keyed by MCP server name, while `mcpStates` maintains the current state of each connection. This allows the system to reuse existing connections rather than creating new ones for each tool call.

Connection lifecycle is managed through several key functions:

- `createAndInitializeClient`: Creates and initializes a new MCP client
- `getOrRenewClient`: Retrieves an existing client or creates a new one if disconnected
- `CloseMCPClients`: Closes all MCP clients during application shutdown

The `getOrRenewClient` function implements a health check by calling `Ping` on the existing client. If the ping fails, it creates a new client connection:

```go
func getOrRenewClient(ctx context.Context, name string) (*client.Client, error) {
	c, ok := mcpClients.Get(name)
	if !ok {
		return nil, fmt.Errorf("mcp '%s' not available", name)
	}

	m := config.Get().MCP[name]
	state, _ := mcpStates.Get(name)

	pingCtx, cancel := context.WithTimeout(ctx, mcpTimeout(m))
	defer cancel()
	err := c.Ping(pingCtx)
	if err == nil {
		return c, nil
	}
	updateMCPState(name, MCPStateError, err, nil, state.ToolCount)

	c, err = createAndInitializeClient(ctx, name, m)
	if err != nil {
		return nil, err
	}

	updateMCPState(name, MCPStateConnected, nil, c, state.ToolCount)
	mcpClients.Set(name, c)
	return c, nil
}
```

During application shutdown, the `CloseMCPClients` function ensures all MCP connections are properly closed:

```go
func CloseMCPClients() {
	for c := range mcpClients.Seq() {
		_ = c.Close()
	}
	mcpBroker.Shutdown()
}
```

**Section sources**
- [internal/llm/agent/mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L225-L274)
- [internal/llm/agent/mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L118-L168)

## MCP Tool Presentation to AI Agents and Users

MCP tools are presented to AI agents and users through a combination of programmatic interfaces and user interface components. For AI agents, the tools are exposed through the `tools.BaseTool` interface, making them indistinguishable from built-in tools.

The `McpTool` struct wraps each MCP tool and implements the necessary interfaces:

```go
type McpTool struct {
	mcpName     string
	tool        mcp.Tool
	permissions permission.Service
	workingDir  string
}
```

For users, the MCP connection status is displayed in the terminal user interface through the `RenderMCPList` function in `mcp.go`. This function generates a visual representation of all configured MCP servers, showing their current state:

```go
func RenderMCPList(opts RenderOptions) []string {
	// Get MCP states
	mcpStates := agent.GetMCPStates()
	
	// Determine icon and color based on state
	switch state.State {
	case agent.MCPStateDisabled:
		description = t.S().Subtle.Render("disabled")
	case agent.MCPStateStarting:
		icon = t.ItemBusyIcon
		description = t.S().Subtle.Render("starting...")
	case agent.MCPStateConnected:
		icon = t.ItemOnlineIcon
		if state.ToolCount > 0 {
			extraContent = t.S().Subtle.Render(fmt.Sprintf("%d tools", state.ToolCount))
		}
	case agent.MCPStateError:
		icon = t.ItemErrorIcon
		if state.Error != nil {
			description = t.S().Subtle.Render(fmt.Sprintf("error: %s", state.Error.Error()))
		}
	}
}
```

The UI uses different icons and colors to represent the various states:
- **Online**: Green icon with tool count
- **Starting**: Yellow busy icon with "starting..." text
- **Disabled**: Gray text with "disabled" label
- **Error**: Red error icon with error message

This visual feedback helps users understand the status of their MCP integrations at a glance.

```mermaid
graph TD
A[MCP Server Configuration] --> B[Connection Attempt]
B --> C{Connection Successful?}
C --> |Yes| D[Retrieve Tools List]
C --> |No| E[Show Error State]
D --> F[Register Tools with Agent]
F --> G[Update UI with Connected State]
G --> H[Ready for Tool Calls]
E --> I[Display Error in UI]
```

**Diagram sources**
- [internal/tui/components/mcp/mcp.go](file://internal/tui/components/mcp/mcp.go#L55-L103)
- [internal/llm/agent/mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L191-L228)

## Configuration Options in crush.json

MCP servers are configured through the `crush.json` configuration file. The MCP configuration section allows defining multiple MCP servers with various connection types and settings.

The basic structure of an MCP configuration:

```json
{
  "mcp": {
    "server_name": {
      "type": "stdio",
      "command": "npx",
      "args": ["@modelcontextprotocol/server-examples", "stdio"]
    }
  }
}
```

The available configuration options are defined in the `MCPConfig` struct:

```go
type MCPConfig struct {
	Command  string            `json:"command,omitempty"`
	Env      map[string]string `json:"env,omitempty"`
	Args     []string          `json:"args,omitempty"`
	Type     MCPType           `json:"type"`
	URL      string            `json:"url,omitempty"`
	Disabled bool              `json:"disabled,omitempty"`
	Timeout  int               `json:"timeout,omitempty"`
	Headers  map[string]string `json:"headers,omitempty"`
}
```

Key configuration parameters:

- **type**: Connection type (stdio, http, sse) - required
- **command**: Command to execute for stdio servers
- **args**: Arguments to pass to the command
- **url**: URL for http/sse servers
- **env**: Environment variables for the server process
- **disabled**: Whether the server is disabled
- **timeout**: Connection timeout in seconds (default: 15)
- **headers**: HTTP headers for http/sse servers

The configuration supports environment variable expansion in the env and headers fields through the `ResolvedEnv` and `ResolvedHeaders` methods.

**Section sources**
- [internal/config/config.go](file://internal/config/config.go#L97-L116)
- [crush.json](file://crush.json)

## Popular MCP Servers and Capabilities

While the specific MCP servers are not detailed in the provided code, the architecture supports various types of MCP servers through different transport mechanisms:

1. **Local Development Servers**: Using stdio transport to connect to locally installed MCP servers
2. **HTTP-based Services**: Connecting to MCP servers exposed via HTTP endpoints
3. **SSE-based Services**: Connecting to MCP servers using Server-Sent Events for streaming

The example in `crush.json` shows a configuration for a Go language server using gopls:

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

Although this is an LSP configuration, it illustrates the pattern that would be used for MCP servers. A typical MCP server might provide capabilities such as:

- Code analysis and refactoring
- Documentation lookup
- Test execution
- Build system integration
- Version control operations
- Database querying

The flexibility of the MCP protocol allows integration with any tool that can expose its functionality through the standardized interface.

## Security Considerations

The MCP integration includes several security considerations to protect the system and user data:

1. **Permission System**: The integration uses the permission service to control access to MCP tools:

```go
p := b.permissions.Request(
	permission.CreatePermissionRequest{
		SessionID:   sessionID,
		ToolCallID:  params.ID,
		Path:        b.workingDir,
		ToolName:    b.Info().Name,
		Action:      "execute",
		Description: permissionDescription,
		Params:      params.Input,
	},
)
if !p {
	return tools.ToolResponse{}, permission.ErrorPermissionDenied
}
```

2. **Environment Variable Handling**: Environment variables are resolved through a secure resolver that prevents injection attacks:

```go
func (m MCPConfig) ResolvedEnv() []string {
	return resolveEnvs(m.Env)
}
```

3. **Connection Validation**: The system validates required fields for each connection type:

```go
case config.MCPStdio:
	if strings.TrimSpace(m.Command) == "" {
		return nil, fmt.Errorf("mcp stdio config requires a non-empty 'command' field")
	}
```

4. **Timeout Protection**: All MCP operations are subject to configurable timeouts to prevent hanging connections:

```go
func mcpTimeout(m config.MCPConfig) time.Duration {
	return time.Duration(cmp.Or(m.Timeout, 15)) * time.Second
}
```

5. **Error Handling**: Comprehensive error handling prevents crashes and provides meaningful error messages:

```go
defer func() {
	wg.Done()
	if r := recover(); r != nil {
		var err error
		switch v := r.(type) {
		case error:
			err = v
		case string:
			err = fmt.Errorf("panic: %s", v)
		default:
			err = fmt.Errorf("panic: %v", v)
		}
		updateMCPState(name, MCPStateError, err, nil, 0)
		slog.Error("panic in mcp client initialization", "error", err, "name", name)
	}
}()
```

These security measures ensure that MCP integrations are safe to use while providing the necessary functionality to AI agents.

**Section sources**
- [internal/llm/agent/mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L169-L190)
- [internal/llm/agent/mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L346-L393)

## Troubleshooting Connection Issues

When troubleshooting MCP connection issues, several diagnostic tools and patterns are available:

1. **State Monitoring**: The system provides access to MCP client states through the `GetMCPStates` function:

```go
func GetMCPStates() map[string]MCPClientInfo {
	return maps.Collect(mcpStates.Seq2())
}
```

2. **Logging**: Comprehensive logging is implemented throughout the MCP integration:

```go
slog.Error("error creating mcp client", "error", err, "name", name)
slog.Info("Initialized mcp client", "name", name)
slog.Debug("skipping disabled mcp", "name", name)
```

3. **Common Issues and Solutions**:

**Connection Timeout**: Increase the timeout value in the configuration:
```json
"mcp": {
  "server": {
    "type": "stdio",
    "command": "server-command",
    "timeout": 30
  }
}
```

**Missing Command**: Ensure the command exists in the system PATH or provide the full path.

**Permission Denied**: Check the permission configuration and ensure the user has granted access to the MCP tools.

**Invalid Configuration**: Verify the MCP configuration follows the schema and includes required fields.

4. **Diagnostic Commands**:
- Check MCP states through the UI
- Review application logs for error messages
- Verify network connectivity for HTTP/SSE servers
- Test command execution manually for stdio servers

The event system also provides real-time feedback on connection attempts and state changes, which can be invaluable for diagnosing issues.

**Section sources**
- [internal/llm/agent/mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L225-L274)
- [internal/llm/agent/mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L276-L321)

## Request Routing and Response Processing in mcp-tools.go

The `mcp-tools.go` file handles the complete request routing and response processing pipeline for MCP integrations. The core function is `runTool`, which processes tool execution requests:

```go
func runTool(ctx context.Context, name, toolName string, input string) (tools.ToolResponse, error) {
	var args map[string]any
	if err := json.Unmarshal([]byte(input), &args); err != nil {
		return tools.NewTextErrorResponse(fmt.Sprintf("error parsing parameters: %s", err)), nil
	}

	c, err := getOrRenewClient(ctx, name)
	if err != nil {
		return tools.NewTextErrorResponse(err.Error()), nil
	}
	result, err := c.CallTool(ctx, mcp.CallToolRequest{
		Params: mcp.CallToolParams{
			Name:      toolName,
			Arguments: args,
		},
	})
	if err != nil {
		return tools.NewTextErrorResponse(err.Error()), nil
	}

	output := make([]string, 0, len(result.Content))
	for _, v := range result.Content {
		if v, ok := v.(mcp.TextContent); ok {
			output = append(output, v.Text)
		} else {
			output = append(output, fmt.Sprintf("%v", v))
		}
	}
	return tools.NewTextResponse(strings.Join(output, "\n")), nil
}
```

The request processing flow:

1. Parse input parameters from JSON
2. Obtain or renew the MCP client connection
3. Call the specified tool with arguments
4. Process the response content
5. Return a standardized tool response

The system handles both successful responses and errors, converting them to the appropriate `ToolResponse` format. For successful responses, it extracts text content from the MCP response and joins it into a single string. For errors, it returns a text error response with the error message.

The `McpTool.Run` method serves as the entry point, adding permission checking before calling `runTool`:

```go
func (b *McpTool) Run(ctx context.Context, params tools.ToolCall) (tools.ToolResponse, error) {
	// Permission check
	permissionDescription := fmt.Sprintf("execute %s with the following parameters: %s", b.Info().Name, params.Input)
	p := b.permissions.Request(permission.CreatePermissionRequest{
		SessionID:   sessionID,
		ToolCallID:  params.ID,
		Path:        b.workingDir,
		ToolName:    b.Info().Name,
		Action:      "execute",
		Description: permissionDescription,
		Params:      params.Input,
	})
	if !p {
		return tools.ToolResponse{}, permission.ErrorPermissionDenied
	}

	return runTool(ctx, b.mcpName, b.tool.Name, params.Input)
}
```

This architecture ensures that all MCP tool calls are properly authenticated and authorized before execution.

```mermaid
flowchart TD
A[Tool Call Request] --> B[Parse Input Parameters]
B --> C{Parameters Valid?}
C --> |No| D[Return Parsing Error]
C --> |Yes| E[Get or Renew Client]
E --> F{Client Available?}
F --> |No| G[Return Connection Error]
F --> |Yes| H[Call Tool on Server]
H --> I{Call Successful?}
I --> |No| J[Return Tool Error]
I --> |Yes| K[Process Response Content]
K --> L[Format as ToolResponse]
L --> M[Return Response]
D --> M
G --> M
J --> M
```

**Diagram sources**
- [internal/llm/agent/mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L118-L168)
- [internal/llm/agent/mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L169-L190)
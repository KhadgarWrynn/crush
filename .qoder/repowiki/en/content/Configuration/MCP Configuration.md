# MCP Configuration

<cite>
**Referenced Files in This Document**   
- [crush.json](file://crush.json)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go)
- [config.go](file://internal/config/config.go)
- [mcp.go](file://internal/tui/components/mcp/mcp.go)
- [schema.json](file://schema.json)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [MCP Server Configuration in crush.json](#mcp-server-configuration-in-crushjson)
3. [MCP Tool Discovery and Integration](#mcp-tool-discovery-and-integration)
4. [Configuration Patterns](#configuration-patterns)
5. [Tool Registration and Invocation](#tool-registration-and-invocation)
6. [Common Setup Issues](#common-setup-issues)
7. [Developing and Testing Custom MCP Servers](#developing-and-testing-custom-mcp-servers)
8. [Conclusion](#conclusion)

## Introduction
The Model Context Protocol (MCP) enables Crush to extend its capabilities through external domain-specific tools. This document details how to configure MCP servers in Crush, covering server definition, tool exposure, discovery mechanisms, and integration patterns. It explains how MCP tools are registered and invoked within the agent system, and provides guidance for troubleshooting common issues and developing custom MCP servers.

## MCP Server Configuration in crush.json

MCP servers are defined in the `crush.json` configuration file under the `mcp` object. Each MCP server configuration requires a unique name as the key and a configuration object as the value. The configuration object supports multiple transport types: `stdio`, `http`, and `sse`.

```mermaid
flowchart TD
A[crush.json] --> B[mcp]
B --> C[Server Name]
C --> D[Type]
C --> E[Command/URL]
C --> F[Args/Env/Headers]
C --> G[Disabled]
C --> H[Timeout]
D --> I[stdio]
D --> J[http]
D --> K[sse]
I --> L[Command + Args]
J --> M[URL + Headers]
K --> N[URL + Headers]
```

**Diagram sources** 
- [config.go](file://internal/config/config.go#L106-L117)

**Section sources**
- [crush.json](file://crush.json)
- [config.go](file://internal/config/config.go#L98-L117)

### Configuration Parameters

| Parameter | Type | Required | Description | Example |
|---------|------|----------|-------------|---------|
| **type** | string | Yes | Transport type for MCP connection | `"stdio"`, `"http"`, `"sse"` |
| **command** | string | Conditional | Command to execute for stdio MCP servers | `"node"` |
| **args** | array | No | Arguments to pass to the MCP server command | `["/path/to/mcp-server.js"]` |
| **url** | string | Conditional | URL for HTTP or SSE MCP servers | `"http://localhost:3000/mcp"` |
| **env** | object | No | Environment variables to set for the MCP server | `{"NODE_ENV": "production"}` |
| **headers** | object | No | HTTP headers for HTTP/SSE MCP servers | `{"Authorization": "$(echo Bearer $TOKEN)"}` |
| **disabled** | boolean | No | Whether this MCP server is disabled | `false` |
| **timeout** | integer | No | Timeout in seconds for MCP server connections | `30` |

The `headers` field supports environment variable expansion using `$(echo $VAR)` syntax, allowing secure credential injection without hardcoding sensitive information.

## MCP Tool Discovery and Integration

When Crush starts, it initializes all configured MCP servers and discovers their available tools through the `ListTools` method of the MCP client. The discovery process is handled by the `doGetMCPTools` function in the agent package, which runs concurrently for each configured MCP server.

```mermaid
sequenceDiagram
participant Crush as Crush Application
participant Config as Configuration
participant Agent as Agent Package
participant MCP as MCP Server
Crush->>Config : Load crush.json
Config->>Crush : Return MCP configurations
Crush->>Agent : Initialize MCP clients
loop For each MCP server
Agent->>MCP : Connect via specified transport
MCP-->>Agent : Connection established
Agent->>MCP : Send Initialize request
MCP-->>Agent : Initialization response
Agent->>MCP : Send ListTools request
MCP-->>Agent : Return available tools
Agent->>Agent : Register tools in inventory
end
Agent->>Crush : MCP tools ready for use
```

**Diagram sources** 
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L273-L321)

**Section sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L273-L321)

The discovered tools are integrated into the agent's tool inventory as instances of the `McpTool` struct, which implements the `BaseTool` interface. Each MCP tool is exposed with a name prefixed by `mcp_{serverName}_{toolName}` to ensure uniqueness across the system.

## Configuration Patterns

### Local MCP Servers (stdio)

Local MCP servers are executed as child processes using the `stdio` transport type. This pattern is ideal for development and testing, as well as for tools that need direct access to the local filesystem.

```json
{
  "mcp": {
    "filesystem": {
      "type": "stdio",
      "command": "node",
      "args": ["/path/to/mcp-server.js"],
      "env": {
        "NODE_ENV": "production"
      }
    }
  }
}
```

### Remote MCP Servers (http/sse)

Remote MCP servers are accessed via HTTP or Server-Sent Events (SSE) transports. This pattern enables secure execution contexts and allows tools to be hosted on separate infrastructure.

```json
{
  "mcp": {
    "github": {
      "type": "http",
      "url": "https://example.com/mcp/",
      "headers": {
        "Authorization": "$(echo Bearer $EXAMPLE_MCP_TOKEN)"
      }
    },
    "streaming-service": {
      "type": "sse",
      "url": "https://example.com/mcp/sse",
      "headers": {
        "API-Key": "$(echo $API_KEY)"
      }
    }
  }
}
```

```mermaid
graph TD
A[Crush Client] --> |stdio| B[Local MCP Server]
A --> |http| C[Remote MCP Server]
A --> |sse| D[Remote MCP Server]
B --> E[Local Filesystem]
C --> F[External API]
D --> G[Streaming Service]
style B fill:#f9f,stroke:#333
style C fill:#bbf,stroke:#333
style D fill:#bbf,stroke:#333
```

**Diagram sources** 
- [crush.json](file://crush.json)
- [config.go](file://internal/config/config.go#L106-L117)

**Section sources**
- [crush.json](file://crush.json)
- [config.go](file://internal/config/config.go#L106-L117)

## Tool Registration and Invocation

MCP tools are registered through the `getTools` function, which calls the `ListTools` method on the MCP client and creates `McpTool` instances for each discovered tool. The `McpTool` struct wraps the MCP tool definition and implements the necessary interfaces for integration with Crush's agent system.

```mermaid
classDiagram
class McpTool {
+mcpName string
+tool mcp.Tool
+permissions permission.Service
+workingDir string
+Name() string
+Info() ToolInfo
+Run(ctx context.Context, params ToolCall) (ToolResponse, error)
}
class BaseTool {
<<interface>>
+Info() ToolInfo
+Name() string
+Run(ctx context.Context, params ToolCall) (ToolResponse, error)
}
class ToolInfo {
+Name string
+Description string
+Parameters map[string]any
+Required []string
}
class ToolCall {
+ID string
+Name string
+Input string
}
class ToolResponse {
+Type toolResponseType
+Content string
+Metadata string
+IsError bool
}
McpTool --> BaseTool : implements
McpTool --> ToolInfo : contains
McpTool --> ToolCall : receives
McpTool --> ToolResponse : returns
```

**Diagram sources** 
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L85-L90)
- [tools.go](file://internal/llm/tools/tools.go#L8-L13)

**Section sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L85-L90)
- [tools.go](file://internal/llm/tools/tools.go#L8-L13)

When an MCP tool is invoked, the `Run` method of the `McpTool` struct handles the execution. It first checks permissions through the permission service, then calls the `runTool` function to communicate with the MCP server via the `CallTool` method. The response is processed and returned as a `ToolResponse`.

## Common Setup Issues

### Server Permissions
Ensure that the MCP server executable has appropriate permissions. For stdio servers, the command must be executable by the user running Crush. For remote servers, ensure that network access is permitted and any firewalls allow the connection.

### Tool Discovery Failures
Tool discovery may fail if:
- The MCP server is not running or accessible
- The transport configuration is incorrect (wrong URL, command, or arguments)
- Authentication headers are missing or invalid
- The MCP server returns an error response to the `ListTools` request

Check the logs for error messages from the `getTools` function, which will indicate the specific failure reason.

### Protocol Mismatches
Protocol mismatches occur when the MCP server implements a different version of the Model Context Protocol than expected by Crush. The `mcpInitRequest` includes the `LATEST_PROTOCOL_VERSION` constant to ensure compatibility. If protocol issues arise, verify that both Crush and the MCP server are using compatible protocol versions.

```mermaid
flowchart TD
A[Tool Discovery Failure] --> B{Check Server Status}
B --> |Server Down| C[Start MCP Server]
B --> |Server Running| D{Check Configuration}
D --> |Invalid Config| E[Fix crush.json]
D --> |Valid Config| F{Check Network}
F --> |Blocked| G[Open Firewall/Network]
F --> |Accessible| H{Check Authentication}
H --> |Invalid| I[Update Headers/Credentials]
H --> |Valid| J[Check Protocol Version]
J --> |Mismatch| K[Update MCP Server/Client]
J --> |Compatible| L[Contact Support]
```

**Diagram sources** 
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L195-L213)

**Section sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L195-L213)

## Developing and Testing Custom MCP Servers

When developing custom MCP servers, follow these best practices:
1. Implement the required MCP protocol methods (`Initialize`, `ListTools`, `CallTool`)
2. Use the appropriate transport type for your use case
3. Handle errors gracefully and provide meaningful error messages
4. Support the latest protocol version to ensure compatibility
5. Test with Crush using the stdio transport during development

For testing, start with a simple stdio configuration in `crush.json` and verify that tools are discovered and can be invoked successfully. Once working locally, deploy the server to a remote environment and update the configuration to use http or sse transport.

## Conclusion
MCP configuration in Crush provides a flexible mechanism for extending the agent's capabilities with domain-specific functionality. By defining MCP servers in `crush.json`, tools are automatically discovered and integrated into the agent's inventory. The system supports both local and remote execution contexts, enabling secure and scalable tool deployment. Understanding the configuration patterns, tool registration process, and common issues allows for effective development and deployment of custom MCP servers.
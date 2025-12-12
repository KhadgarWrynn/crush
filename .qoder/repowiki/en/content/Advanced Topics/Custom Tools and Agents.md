# Custom Tools and Agents

<cite>
**Referenced Files in This Document**   
- [agent.go](file://internal/llm/agent/agent.go)
- [tools.go](file://internal/llm/tools/tools.go)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go)
- [agent-tool.go](file://internal/llm/agent/agent-tool.go)
- [edit.go](file://internal/llm/tools/edit.go)
- [write.go](file://internal/llm/tools/write.go)
- [view.go](file://internal/llm/tools/view.go)
- [ls.go](file://internal/llm/tools/ls.go)
- [glob.go](file://internal/llm/tools/glob.go)
- [grep.go](file://internal/llm/tools/grep.go)
- [bash.go](file://internal/llm/tools/bash.go)
- [fetch.go](file://internal/llm/tools/fetch.go)
- [download.go](file://internal/llm/tools/download.go)
- [sourcegraph.go](file://internal/llm/tools/sourcegraph.go)
- [config.go](file://internal/config/config.go)
</cite>

## Table of Contents
1. [Agent Interface and Implementation](#agent-interface-and-implementation)
2. [Tool Registration System](#tool-registration-system)
3. [MCP Integration](#mcp-integration)
4. [Custom Tool Development](#custom-tool-development)
5. [Extension Packaging and Distribution](#extension-packaging-and-distribution)
6. [Security Considerations](#security-considerations)
7. [Agent-to-Agent Communication](#agent-to-agent-communication)

## Agent Interface and Implementation

The agent interface in Crush is defined by the `Service` interface in `internal/llm/agent/agent.go`. This interface provides the core functionality for AI agent operations, including running requests, managing sessions, and handling cancellations. The agent system supports different agent types through configuration, with the primary agents being Coder and Task agents. The `NewAgent` function initializes an agent based on the provided configuration, setting up the necessary providers, tools, and services.

Agents in Crush are configured through the `Agent` struct in `internal/config/config.go`, which specifies the model to use, allowed tools, and other agent-specific settings. The agent system uses a modular design that allows for the creation of new agent types beyond the built-in Coder and Task agents. Each agent type can have its own set of allowed tools and permissions, enabling specialized functionality for different use cases.

```mermaid
classDiagram
class Service {
+Run(ctx context.Context, sessionID string, content string, attachments ...message.Attachment) (<-chan AgentEvent, error)
+Cancel(sessionID string)
+IsSessionBusy(sessionID string) bool
+Summarize(ctx context.Context, sessionID string) error
}
class Agent {
-Broker *pubsub.Broker[AgentEvent]
-agentCfg config.Agent
-sessions session.Service
-messages message.Service
-mcpTools []McpTool
-tools *csync.LazySlice[tools.BaseTool]
-provider provider.Provider
-providerID string
-titleProvider provider.Provider
-summarizeProvider provider.Provider
-activeRequests *csync.Map[string, context.CancelFunc]
-promptQueue *csync.Map[string, []string]
}
Service <|-- Agent
```

**Diagram sources**
- [agent.go](file://internal/llm/agent/agent.go#L53-L65)

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L67-L237)
- [config.go](file://internal/config/config.go#L210-L235)

## Tool Registration System

The tool registration system in Crush is implemented in `internal/llm/tools/tools.go`. Tools are registered through the `BaseTool` interface, which requires each tool to implement `Info()`, `Name()`, and `Run()` methods. The system uses a lazy initialization pattern to create tools only when needed, improving startup performance.

Tools are automatically registered with agents based on the agent's configuration. The `NewAgent` function in `agent.go` creates a list of available tools, which can be filtered by the agent's `AllowedTools` configuration. This allows for fine-grained control over which tools are available to each agent type.

```mermaid
classDiagram
class BaseTool {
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
BaseTool <|-- EditTool
BaseTool <|-- WriteTool
BaseTool <|-- ViewTool
BaseTool <|-- LsTool
BaseTool <|-- GlobTool
BaseTool <|-- GrepTool
BaseTool <|-- BashTool
BaseTool <|-- FetchTool
BaseTool <|-- DownloadTool
BaseTool <|-- SourcegraphTool
ToolInfo "1" -- "1" BaseTool
ToolCall "1" -- "1" BaseTool
ToolResponse "1" -- "1" BaseTool
```

**Diagram sources**
- [tools.go](file://internal/llm/tools/tools.go#L69-L73)

**Section sources**
- [tools.go](file://internal/llm/tools/tools.go#L8-L35)
- [agent.go](file://internal/llm/agent/agent.go#L176-L221)

## MCP Integration

The MCP (Model Context Protocol) integration in Crush is handled by the code in `internal/llm/agent/mcp-tools.go`. This system allows Crush to connect to external tool servers that implement the MCP protocol, extending the capabilities of the agent system. The MCP integration is configured through the application's configuration, with support for different connection types including stdio, HTTP, and SSE.

MCP tools are automatically discovered and registered when the agent is initialized. The system maintains a connection to each MCP server and handles reconnection in case of failures. Each MCP tool is exposed as a standard `BaseTool` implementation, allowing it to be used seamlessly with the existing tool execution framework.

```mermaid
sequenceDiagram
participant Agent
participant MCPClient
participant MCPToolServer
Agent->>MCPClient : Initialize connection
MCPClient->>MCPToolServer : Send initialize request
MCPToolServer-->>MCPClient : Return capabilities
MCPClient-->>Agent : Return available tools
loop Tool Execution
Agent->>MCPClient : CallTool request
MCPClient->>MCPToolServer : Forward tool call
MCPToolServer-->>MCPClient : Return tool result
MCPClient-->>Agent : Return tool response
end
```

**Diagram sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L85-L111)

**Section sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L1-L395)

## Custom Tool Development

Developing custom tools in Crush involves implementing the `BaseTool` interface and registering the tool with the agent system. A custom tool must provide a name, description, parameters, and a `Run` method that executes the tool's functionality. The tool system includes built-in permission handling, with the `permissions.Service` used to request user approval before executing potentially dangerous operations.

For example, a custom tool for code analysis might use static analysis libraries to examine code quality, while a deployment tool could interface with cloud providers to deploy applications. Testing tools could integrate with testing frameworks to run tests and report results.

```mermaid
flowchart TD
A[Create Tool Struct] --> B[Implement BaseTool Interface]
B --> C[Define Tool Info]
C --> D[Implement Run Method]
D --> E[Add Permission Checks]
E --> F[Integrate with External Services]
F --> G[Test Tool Functionality]
G --> H[Register with Agent]
```

**Diagram sources**
- [tools.go](file://internal/llm/tools/tools.go#L69-L73)

**Section sources**
- [edit.go](file://internal/llm/tools/edit.go#L41-L537)
- [write.go](file://internal/llm/tools/write.go#L32-L236)
- [view.go](file://internal/llm/tools/view.go#L30-L374)
- [ls.go](file://internal/llm/tools/ls.go#L37-L306)
- [glob.go](file://internal/llm/tools/glob.go#L70-L187)
- [grep.go](file://internal/llm/tools/grep.go#L91-L477)
- [bash.go](file://internal/llm/tools/bash.go#L30-L469)
- [fetch.go](file://internal/llm/tools/fetch.go#L30-L263)
- [download.go](file://internal/llm/tools/download.go#L29-L223)
- [sourcegraph.go](file://internal/llm/tools/sourcegraph.go#L26-L394)

## Extension Packaging and Distribution

Custom extensions for Crush can be packaged and distributed using Go modules and Taskfile.yaml for build automation. Extensions should be structured as Go modules with clear import paths, allowing them to be easily imported and used by other projects. The Taskfile.yaml can define build, test, and release tasks to automate the development workflow.

To distribute an extension, developers can publish their Go module to a public or private module proxy. Users can then import the extension into their Crush configuration and register the custom tools with their agents. The build automation in Taskfile.yaml can handle versioning, documentation generation, and publishing to package repositories.

**Section sources**
- [Taskfile.yaml](file://Taskfile.yaml)

## Security Considerations

Security for custom tool execution in Crush is handled through a comprehensive permission system. Each tool execution requires explicit user permission, with the system prompting the user to approve potentially dangerous operations. The permission system is implemented in `internal/permission/permission.go` and integrated with all tool executions.

Sandboxing is achieved through restricted execution environments and command blocking. For example, the bash tool blocks dangerous commands like `sudo`, `ssh`, and package managers to prevent privilege escalation and unauthorized access. Network access is also restricted, with only specific tools allowed to make HTTP requests.

```mermaid
flowchart TD
A[Tool Execution Request] --> B{Permission Required?}
B --> |Yes| C[Show Permission Prompt]
C --> D{User Approves?}
D --> |No| E[Reject Execution]
D --> |Yes| F[Execute Tool]
B --> |No| F
F --> G[Return Result]
```

**Diagram sources**
- [permission.go](file://internal/permission/permission.go)
- [bash.go](file://internal/llm/tools/bash.go#L44-L115)

**Section sources**
- [permission.go](file://internal/permission/permission.go)
- [bash.go](file://internal/llm/tools/bash.go#L30-L469)

## Agent-to-Agent Communication

Agent-to-agent communication in Crush is enabled through the agent tool, implemented in `internal/llm/agent/agent-tool.go`. This tool allows one agent to invoke another agent, creating a hierarchical agent system. The agent tool is particularly useful for complex workflows that require specialized agents to handle different aspects of a task.

For example, a Coder agent might use the agent tool to invoke a Task agent to perform research or gather information before implementing a solution. This enables sophisticated workflows where agents can collaborate and delegate tasks to specialized agents, improving overall efficiency and effectiveness.

```mermaid
sequenceDiagram
participant User
participant CoderAgent
participant TaskAgent
User->>CoderAgent : Request feature implementation
CoderAgent->>TaskAgent : Use agent tool to research
TaskAgent-->>CoderAgent : Return research results
CoderAgent->>User : Implement feature based on research
```

**Diagram sources**
- [agent-tool.go](file://internal/llm/agent/agent-tool.go#L13-L107)

**Section sources**
- [agent-tool.go](file://internal/llm/agent/agent-tool.go#L13-L107)
# Agent System

<cite>
**Referenced Files in This Document**   
- [agent.go](file://internal/llm/agent/agent.go)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go)
- [agent-tool.go](file://internal/llm/agent/agent-tool.go)
- [coder.go](file://internal/llm/prompt/coder.go)
- [task.go](file://internal/llm/prompt/task.go)
- [README.md](file://README.md)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Agent-to-Agent Communication](#agent-to-agent-communication)
7. [MCP Integration and Tool Routing](#mcp-integration-and-tool-routing)
8. [Agent Lifecycle and Context Management](#agent-lifecycle-and-context-management)
9. [Performance and Concurrency](#performance-and-concurrency)
10. [Extension Points](#extension-points)
11. [Conclusion](#conclusion)

## Introduction
The Agent System in Crush is a modular, extensible architecture designed to enable AI-powered coding assistance through specialized agents. These agents leverage large language models (LLMs) to perform tasks such as code generation, file editing, planning, and multi-step reasoning. The system supports dynamic tool integration via the Model Context Protocol (MCP), enabling seamless interaction with external services. This documentation provides a comprehensive overview of the agent architecture, focusing on the base Agent interface, specialized agent roles, communication patterns, and integration mechanisms.

## Project Structure
The agent system is organized under the `internal/llm/agent` directory, which contains core implementation files and supporting utilities. The structure reflects a modular design with clear separation between agent logic, tool integration, and protocol handling.

```mermaid
graph TD
subgraph "Agent Core"
agent_go[agent.go]
agent_tool_go[agent-tool.go]
mcp_tools_go[mcp-tools.go]
end
subgraph "Prompts"
prompt_dir[prompt/]
coder_go[coder.go]
task_go[task.go]
end
subgraph "Dependencies"
config[config/]
tools[tools/]
provider[provider/]
message[message/]
session[session/]
end
agent_go --> prompt_dir
agent_go --> config
agent_go --> tools
agent_go --> provider
agent_go --> message
agent_go --> session
agent_tool_go --> agent_go
mcp_tools_go --> config
mcp_tools_go --> tools
mcp_tools_go --> provider
```

**Diagram sources**
- [agent.go](file://internal/llm/agent/agent.go)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go)
- [agent-tool.go](file://internal/llm/agent/agent-tool.go)

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go)
- [agent-tool.go](file://internal/llm/agent/agent-tool.go)

## Core Components
The agent system is built around three primary components: the base Agent implementation, specialized agent types (Coder and Task), and the MCP integration layer. These components work together to provide a flexible and powerful AI assistance framework.

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L1-L100)
- [agent-tool.go](file://internal/llm/agent/agent-tool.go#L1-L20)

## Architecture Overview
The agent architecture follows a service-oriented design where each agent implements a common interface and communicates through a pub/sub event broker. Agents interact with LLM providers, manage tool execution, and maintain session state across interactions.

```mermaid
graph TD
Client[Client Application] --> Agent[Agent Service]
Agent --> Provider[LLM Provider]
Agent --> Tools[Tools Registry]
Tools --> BuiltInTools[Built-in Tools]
Tools --> MCPTOOLS[MCP Tools]
MCPTOOLS --> MCPClient[MCP Client]
MCPClient --> ExternalService[External MCP Server]
Agent --> SessionService[Session Service]
Agent --> MessageService[Message Service]
Agent --> Broker[Pub/Sub Broker]
Broker --> EventConsumer[Event Consumers]
style Agent fill:#f9f,stroke:#333
style Provider fill:#bbf,stroke:#333
style Tools fill:#f96,stroke:#333
```

**Diagram sources**
- [agent.go](file://internal/llm/agent/agent.go#L1-L50)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L1-L30)

## Detailed Component Analysis

### Base Agent Implementation
The base agent implementation in `agent.go` provides a foundational service that handles message processing, tool execution, and event publishing. It implements the `Service` interface with methods for running, canceling, and summarizing agent sessions.

```mermaid
classDiagram
class Service {
<<interface>>
+Model() catwalk.Model
+Run(ctx, sessionID, content) (<-chan AgentEvent, error)
+Cancel(sessionID)
+CancelAll()
+IsSessionBusy(sessionID) bool
+IsBusy() bool
+Summarize(ctx, sessionID) error
+UpdateModel() error
+QueuedPrompts(sessionID) int
+ClearQueue(sessionID)
}
class agent {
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
+Model() catwalk.Model
+Run(ctx, sessionID, content) (<-chan AgentEvent, error)
+Cancel(sessionID)
+IsBusy() bool
+IsSessionBusy(sessionID) bool
+processGeneration(ctx, sessionID, content) AgentEvent
+streamAndHandleEvents(ctx, sessionID, msgHistory) (message.Message, *message.Message, error)
+processEvent(ctx, sessionID, assistantMsg, event) error
+finishMessage(ctx, msg, finishReason, message, details)
+TrackUsage(ctx, sessionID, model, usage) error
}
Service <|-- agent
agent --> pubsub.Broker : "publishes to"
agent --> provider.Provider : "uses"
agent --> tools.BaseTool : "executes"
agent --> message.Service : "manages"
agent --> session.Service : "manages"
```

**Diagram sources**
- [agent.go](file://internal/llm/agent/agent.go#L1-L200)

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L1-L1028)

### Coder Agent Responsibilities
The Coder Agent is specialized for code generation and editing tasks. It uses a comprehensive set of tools to interact with the file system and codebase, including editing, viewing, and searching capabilities.

```mermaid
flowchart TD
Start([Coder Agent Initiated]) --> LoadTools["Load Built-in Tools"]
LoadTools --> AddMCP["Add MCP Tools"]
AddMCP --> FilterTools["Filter by Allowed Tools"]
FilterTools --> CreateProvider["Create LLM Provider"]
CreateProvider --> SetPrompt["Set Coder Prompt"]
SetPrompt --> Return["Return Agent Service"]
style Start fill:#aef,stroke:#333
style Return fill:#aef,stroke:#333
```

The Coder Agent's prompt is dynamically selected based on the provider type (Anthropic, OpenAI, Gemini) and can be overridden via environment variables. It includes environment information such as working directory, git status, platform, and date, along with LSP diagnostic capabilities when available.

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L150-L200)
- [coder.go](file://internal/llm/prompt/coder.go#L1-L104)

### Task Agent Capabilities
The Task Agent is designed for planning and multi-step reasoning tasks. It operates with a more constrained tool set focused on information retrieval and analysis rather than code modification.

```mermaid
flowchart TD
A[Task Agent Initiated] --> B[Initialize with Task Prompt]
B --> C[Load Limited Tool Set]
C --> D[GlobTool, GrepTool, LS, View]
D --> E[Set Concise Response Mode]
E --> F[Process User Query]
F --> G[Use Tools for Information Retrieval]
G --> H[Return Direct Answer]
H --> I[No File Modification Allowed]
style A fill:#aef,stroke:#333
style I fill:#aef,stroke:#333
```

The Task Agent's prompt emphasizes conciseness and directness, instructing the model to provide one-word answers when possible and avoid explanatory text. It is optimized for command-line interface display where brevity is essential.

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L150-L200)
- [task.go](file://internal/llm/prompt/task.go#L1-L16)

## Agent-to-Agent Communication
The agent system supports hierarchical agent communication through the Agent Tool, enabling a parent agent to delegate tasks to child agents. This pattern facilitates complex problem-solving by breaking down tasks into manageable subtasks.

```mermaid
sequenceDiagram
participant ParentAgent as "Parent Agent"
participant AgentTool as "Agent Tool"
participant ChildAgent as "Child Agent"
participant SessionService as "Session Service"
ParentAgent->>AgentTool : Run(toolCall)
AgentTool->>SessionService : CreateTaskSession()
SessionService-->>AgentTool : New Session ID
AgentTool->>ChildAgent : Run(sessionID, prompt)
ChildAgent->>ChildAgent : Process Task
ChildAgent-->>AgentTool : Return Result
AgentTool->>ParentAgent : Return Text Response
ParentAgent->>User : Display Result
```

When a parent agent invokes the Agent Tool, it creates a new task session and delegates the prompt to a child agent (typically the Task Agent). The child agent processes the request independently and returns its final response, which the Agent Tool then relays back to the parent agent as a text response. This communication is stateless and one-way, with no ongoing interaction between the agents after the initial delegation.

**Diagram sources**
- [agent-tool.go](file://internal/llm/agent/agent-tool.go#L1-L107)
- [agent.go](file://internal/llm/agent/agent.go#L150-L200)

**Section sources**
- [agent-tool.go](file://internal/llm/agent/agent-tool.go#L1-L107)

## MCP Integration and Tool Routing
The Model Context Protocol (MCP) integration enables Crush to connect with external tool servers through various transport mechanisms. The system supports stdio, HTTP, and Server-Sent Events (SSE) transports for MCP servers.

```mermaid
classDiagram
class McpTool {
-mcpName string
-tool mcp.Tool
-permissions permission.Service
-workingDir string
+Name() string
+Info() tools.ToolInfo
+Run(ctx, params) (tools.ToolResponse, error)
}
class MCPClientInfo {
+Name string
+State MCPState
+Error error
+Client *client.Client
+ToolCount int
+ConnectedAt time.Time
}
class MCPState {
<<enumeration>>
MCPStateDisabled
MCPStateStarting
MCPStateConnected
MCPStateError
}
class MCPEventType {
<<enumeration>>
MCPEventStateChanged
}
class MCPEvent {
+Type MCPEventType
+Name string
+State MCPState
+Error error
+ToolCount int
}
McpTool --> MCPClientInfo : "uses"
MCPClientInfo --> MCPState : "contains"
MCPEvent --> MCPState : "references"
McpTool --> tools.BaseTool : "implements"
```

MCP tools are initialized asynchronously during agent creation, with each configured MCP server establishing a connection and discovering available tools. The system maintains connection state and handles reconnection logic for failed clients. Tool routing is determined by configuration, with MCP tools being added to the agent's tool registry alongside built-in tools.

**Diagram sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L1-L395)
- [agent.go](file://internal/llm/agent/agent.go#L1-L50)

**Section sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L1-L395)

## Agent Lifecycle and Context Management
The agent lifecycle spans from initialization through message processing to cleanup. Agents maintain context across messages through session state and message history, enabling coherent multi-turn interactions.

```mermaid
sequenceDiagram
participant User as "User"
participant Agent as "Agent"
participant Session as "Session Service"
participant Message as "Message Service"
participant Provider as "LLM Provider"
User->>Agent : Run(sessionID, content)
Agent->>Agent : IsSessionBusy()?
Agent->>Session : Get(sessionID)
Session-->>Agent : Session Data
Agent->>Message : List(sessionID)
Message-->>Agent : Message History
Agent->>Message : Create(user message)
Message-->>Agent : Message Created
Agent->>Provider : StreamResponse()
Provider->>Agent : Thinking Delta
Agent->>Message : Update(assistant message)
Provider->>Agent : Tool Use Start
Agent->>Message : Update(assistant message)
Provider->>Agent : Tool Use Delta
Agent->>Message : Update(assistant message)
Provider->>Agent : Content Delta
Agent->>Message : Update(assistant message)
Provider->>Agent : Complete
Agent->>Message : Update(finish reason)
Agent->>Agent : TrackUsage()
Agent->>User : Return Response
```

Agents maintain context through several mechanisms:
- **Session State**: Stores metadata such as cost, token usage, and summary information
- **Message History**: Preserves conversation context across turns
- **Active Requests**: Tracks ongoing operations for cancellation
- **Prompt Queue**: Manages backpressure by queuing requests when busy

The system handles context summarization through a dedicated Summarize method that creates condensed representations of long conversations, allowing agents to maintain awareness of past interactions without exceeding token limits.

**Diagram sources**
- [agent.go](file://internal/llm/agent/agent.go#L500-L800)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L200-L300)

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L500-L1028)

## Performance and Concurrency
The agent system is designed to handle concurrent operations efficiently while preventing resource contention. Performance considerations include request queuing, cancellation handling, and resource management.

```mermaid
flowchart TD
A[New Request] --> B{Is Session Busy?}
B --> |Yes| C[Add to Prompt Queue]
B --> |No| D[Create Context with Cancel]
C --> E[Queue Management]
D --> F[Start Processing]
F --> G{Processing Loop}
G --> H[Stream Events]
H --> I[Handle Tool Calls]
I --> J[Execute Tools Concurrently]
J --> K{All Tools Complete?}
K --> |No| I
K --> |Yes| L[Return Response]
L --> M[Cleanup Resources]
M --> N[Remove Cancel Function]
style B fill:#fda,stroke:#333
style C fill:#fda,stroke:#333
```

Key performance features include:
- **Request Queuing**: When a session is busy, new requests are queued rather than rejected
- **Cancellation Support**: All operations support context-based cancellation
- **Lazy Tool Initialization**: Tools are initialized on first access to reduce startup time
- **Concurrent Tool Execution**: Multiple tools can run simultaneously within a single request
- **Connection Pooling**: MCP clients are reused across requests to minimize connection overhead

The system uses goroutines for non-blocking operations and channels for event streaming, enabling responsive behavior even during long-running tasks.

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L300-L500)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L100-L200)

## Extension Points
The agent system provides several extension points for custom development and third-party integration:

### Custom Agent Development
Developers can create custom agents by implementing the `Service` interface and registering them in the configuration. The agent factory pattern in `NewAgent` supports extensible agent creation based on configuration IDs.

### Third-Party MCP Server Integration
External services can be integrated as MCP servers using any of the supported transports:
- **Stdio**: Command-line applications that read from stdin and write to stdout
- **HTTP**: REST endpoints that handle MCP requests
- **SSE**: Server-Sent Events endpoints for streaming responses

Configuration examples from the README demonstrate how to integrate MCP servers:

```json
{
  "mcp": {
    "filesystem": {
      "type": "stdio",
      "command": "node",
      "args": ["/path/to/mcp-server.js"]
    },
    "github": {
      "type": "http",
      "url": "https://example.com/mcp/"
    }
  }
}
```

### Tool Development
Custom tools can be developed by implementing the `tools.BaseTool` interface and registering them with the agent. Built-in tools provide examples for file operations, shell commands, and code editing.

### Provider Integration
New LLM providers can be integrated by implementing the `provider.Provider` interface and adding configuration support in the provider factory.

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L100-L150)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L1-L50)
- [README.md](file://README.md#L200-L300)

## Conclusion
The Agent System in Crush provides a robust, extensible framework for AI-powered coding assistance. By combining specialized agents, flexible tool integration, and efficient context management, the system enables sophisticated interactions between users and AI models. The architecture supports both built-in capabilities and external extensions through MCP, allowing for rich functionality while maintaining performance and reliability. The design emphasizes modularity, concurrency, and ease of extension, making it suitable for a wide range of coding tasks and integration scenarios.
# Agent System API

<cite>
**Referenced Files in This Document**   
- [agent.go](file://internal/llm/agent/agent.go)
- [agent-tool.go](file://internal/llm/agent/agent-tool.go)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go)
- [prompt.go](file://internal/llm/prompt/prompt.go)
- [coder.go](file://internal/llm/prompt/coder.go)
- [task.go](file://internal/llm/prompt/task.go)
- [init.md](file://internal/llm/prompt/init.md)
- [title.md](file://internal/llm/prompt/title.md)
- [summarize.md](file://internal/llm/prompt/summarize.md)
- [config.go](file://internal/config/config.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Agent Interface and Core Components](#agent-interface-and-core-components)
3. [Agent Specializations: Coder and Task](#agent-specializations-coder-and-task)
4. [Agent-Tool Interaction Pattern](#agent-tool-interaction-pattern)
5. [MCP Tool Integration and Protocol Handling](#mcp-tool-integration-and-protocol-handling)
6. [Prompt Templating System](#prompt-templating-system)
7. [Agent Initialization and Workflow Examples](#agent-initialization-and-workflow-examples)
8. [Agent-to-Agent Communication and Context Sharing](#agent-to-agent-communication-and-context-sharing)
9. [Error Handling and Operation Management](#error-handling-and-operation-management)
10. [Conclusion](#conclusion)

## Introduction

The Agent System API provides a framework for LLM-powered agents that perform software engineering tasks through tool invocation and contextual reasoning. The system is designed around specialized agent types that leverage different capabilities for coding, task execution, and context searching. Agents operate within a structured environment that manages prompts, tools, and state across sessions. This documentation details the architecture, implementation, and usage patterns of the agent system, focusing on how agents interact with tools, handle prompts, and coordinate complex workflows.

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L1-L50)
- [config.go](file://internal/config/config.go#L210-L235)

## Agent Interface and Core Components

The agent system is built around the `Service` interface which defines the core operations for agent execution. The interface provides methods for running agent tasks, managing active requests, handling cancellations, and summarizing sessions. The primary implementation is the `agent` struct which encapsulates the agent's state, configuration, and dependencies.

Agents are initialized through the `NewAgent` function which takes configuration parameters and service dependencies. The initialization process sets up the provider client, tool collection, and supporting providers for title generation and summarization. Each agent maintains a collection of available tools that can be invoked during execution, with tool availability controlled through configuration.

The agent execution model follows a streaming pattern where events are published through a pubsub broker as they occur. This allows real-time updates to be delivered to clients during long-running operations. The core execution flow involves creating user messages, processing tool calls, and handling the LLM response stream through event processing.

```mermaid
classDiagram
class Service {
<<interface>>
+Run(ctx context.Context, sessionID string, content string, attachments ...message.Attachment) (<-chan AgentEvent, error)
+Cancel(sessionID string)
+CancelAll()
+IsSessionBusy(sessionID string) bool
+IsBusy() bool
+Summarize(ctx context.Context, sessionID string) error
+UpdateModel() error
+QueuedPrompts(sessionID string) int
+ClearQueue(sessionID string)
}
class agent {
-Broker *pubsub.Broker[AgentEvent]
-agentCfg config.Agent
-provider provider.Provider
-providerID string
-messages message.Service
-sessions session.Service
-titleProvider provider.Provider
-summarizeProvider provider.Provider
-activeRequests *csync.Map[string, context.CancelFunc]
-tools *csync.LazySlice[tools.BaseTool]
-promptQueue *csync.Map[string, []string]
}
class AgentEvent {
+Type AgentEventType
+Message message.Message
+Error error
+SessionID string
+Progress string
+Done bool
}
Service <|-- agent
```

**Diagram sources**
- [agent.go](file://internal/llm/agent/agent.go#L53-L65)
- [agent.go](file://internal/llm/agent/agent.go#L67-L86)

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L53-L236)
- [agent.go](file://internal/llm/agent/agent.go#L342-L380)

## Agent Specializations: Coder and Task

The system implements two primary agent specializations: Coder and Task agents. These agents are configured through the `Config.SetupAgents` method which defines their capabilities, tool access, and operational parameters. The Coder agent is designed for comprehensive coding tasks and has access to all available tools, while the Task agent is specialized for context searching and information retrieval with a restricted tool set.

The Coder agent has a unique capability to spawn Task agents through the `agentTool` mechanism. When a Coder agent is initialized, it creates a Task agent instance and adds it as a tool, enabling agent-to-agent delegation. This allows the Coder agent to offload search and context gathering tasks to the specialized Task agent, optimizing resource usage and maintaining separation of concerns.

The Task agent is configured with a limited set of tools focused on information retrieval: glob, grep, ls, sourcegraph, and view. It is explicitly configured without MCP or LSP access by default, making it a lightweight agent optimized for searching. The Coder agent, in contrast, has access to the full tool suite including file modification, code editing, and external service integration.

```mermaid
classDiagram
class Agent {
+ID string
+Name string
+Description string
+Model SelectedModelType
+AllowedTools []string
+AllowedMCP map[string][]string
+AllowedLSP []string
+ContextPaths []string
}
class CoderAgent {
+ID = "coder"
+Name = "Coder"
+Description = "An agent that helps with executing coding tasks."
+Model = SelectedModelTypeLarge
+AllowedTools = nil (all tools)
}
class TaskAgent {
+ID = "task"
+Name = "Task"
+Description = "An agent that helps with searching for context and finding implementation details."
+Model = SelectedModelTypeLarge
+AllowedTools = ["glob", "grep", "ls", "sourcegraph", "view"]
+AllowedMCP = {}
+AllowedLSP = []
}
Agent <|-- CoderAgent
Agent <|-- TaskAgent
```

**Diagram sources**
- [config.go](file://internal/config/config.go#L417-L446)
- [config.go](file://internal/config/config.go#L210-L235)

**Section sources**
- [config.go](file://internal/config/config.go#L417-L446)
- [agent.go](file://internal/llm/agent/agent.go#L106-L117)

## Agent-Tool Interaction Pattern

Agents interact with tools through a structured invocation pattern that manages context, permissions, and execution flow. The tool system is built around the `BaseTool` interface which defines the contract for all tools in the system. Each tool provides metadata through the `Info()` method and executes operations through the `Run()` method.

During agent execution, tools are invoked when the LLM generates tool calls in its response. The agent processes these tool calls by matching them to available tools, validating parameters, and executing the tool within the request context. Tool execution is managed with proper error handling, cancellation support, and result aggregation.

The agent maintains a context that includes session and message identifiers, which are passed to tools during execution. This allows tools to access session-specific data and maintain proper state relationships. Tools also participate in the permission system, requiring explicit approval before executing potentially sensitive operations.

```mermaid
sequenceDiagram
participant Agent
participant LLM
participant Tool
participant Context
Agent->>LLM : Send message history with system prompt
LLM->>Agent : Stream response with tool call
Agent->>Agent : Process tool call event
Agent->>Context : Extract session and message IDs
Agent->>Tool : Invoke Run() with tool call parameters
Tool->>Tool : Validate permissions and parameters
Tool->>Tool : Execute operation
Tool->>Agent : Return tool response
Agent->>LLM : Send tool response as message
LLM->>Agent : Generate next response
```

**Diagram sources**
- [agent.go](file://internal/llm/agent/agent.go#L503-L654)
- [tools.go](file://internal/llm/tools/tools.go#L68-L72)

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L503-L654)
- [agent.go](file://internal/llm/agent/agent.go#L662-L702)

## MCP Tool Integration and Protocol Handling

The system integrates with MCP (Model Control Protocol) tools through a dedicated integration layer that manages client connections, tool discovery, and protocol handling. MCP tools are dynamically discovered and instantiated based on configuration, with each MCP server providing one or more tools that can be invoked by agents.

The MCP integration uses a client-server architecture where the agent system acts as a client to external MCP servers. These servers can be accessed via different transport protocols including stdio, HTTP, and SSE. The system maintains a pool of MCP clients, managing their lifecycle, connection state, and health checking through periodic ping operations.

Each MCP tool is wrapped in an `McpTool` struct that provides the adapter between the MCP protocol and the agent's tool interface. The wrapper handles parameter marshaling, error translation, and permission checking. MCP tools are named using the convention `mcp_{server_name}_{tool_name}` to ensure uniqueness across the system.

```mermaid
classDiagram
class McpTool {
-mcpName string
-tool mcp.Tool
-permissions permission.Service
-workingDir string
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
+Disabled
+Starting
+Connected
+Error
}
McpTool --> MCPClientInfo : uses
McpTool --> MCPState : checks
```

**Diagram sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L84-L89)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L26-L34)

**Section sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L84-L192)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L273-L321)

## Prompt Templating System

The agent system employs a sophisticated prompt templating system that generates context-specific prompts for different agent types and operational modes. The system uses different prompt templates for Coder, Task, title generation, and summarization purposes, with template selection based on the agent's configuration and operational context.

Prompt templates are stored as markdown files in the `internal/llm/prompt/` directory and are embedded into the binary at compile time. The system supports provider-specific variations of prompts, allowing for optimization based on the LLM provider being used (Anthropic, Gemini, OpenAI). The prompt system also incorporates dynamic context from the user's environment, including working directory information, git status, and LSP availability.

The prompt generation process combines the base template with contextual information and project-specific context from configured paths. This allows agents to operate with awareness of the current development environment and project structure. The system also supports a v2 prompt variant that can be enabled through environment variables for experimental prompt versions.

```mermaid
flowchart TD
Start([Prompt Generation]) --> TemplateSelection["Select base template based on agent type"]
TemplateSelection --> ProviderAdjustment["Adjust for LLM provider (Anthropic, Gemini, OpenAI)"]
ProviderAdjustment --> EnvironmentEnrichment["Add environment context (cwd, OS, date, LSP)"]
EnvironmentEnrichment --> ContextInclusion["Include project context from configured paths"]
ContextInclusion --> FinalPrompt["Generate final prompt"]
FinalPrompt --> End([Return prompt to agent])
```

**Diagram sources**
- [prompt.go](file://internal/llm/prompt/prompt.go#L24-L38)
- [coder.go](file://internal/llm/prompt/coder.go#L17-L40)
- [task.go](file://internal/llm/prompt/task.go#L7-L15)

**Section sources**
- [prompt.go](file://internal/llm/prompt/prompt.go#L24-L38)
- [coder.go](file://internal/llm/prompt/coder.go#L17-L40)
- [task.go](file://internal/llm/prompt/task.go#L7-L15)

## Agent Initialization and Workflow Examples

Agent initialization follows a structured process that configures the agent with its operational parameters and dependencies. The `NewAgent` function orchestrates the creation of the agent instance, setting up the provider client, tool collection, and auxiliary providers for specialized operations. The initialization process also handles the creation of the Task agent when initializing a Coder agent, establishing the agent-to-agent delegation capability.

Workflow execution begins with the `Run` method which starts a new agent session. The agent creates a user message from the input content and begins streaming the LLM response. As tool calls are generated, the agent invokes the appropriate tools and feeds the results back into the conversation. The process continues in a loop until the LLM indicates completion, with support for queued prompts that are processed when the agent becomes available.

For summarization workflows, the agent uses a dedicated large model provider to generate conversation summaries. The summarization process retrieves all messages from a session, appends a summarization prompt, and streams the response while providing progress updates through the event system.

```mermaid
sequenceDiagram
participant Client
participant Agent
participant Provider
participant Tool
Client->>Agent : Run(sessionID, content)
Agent->>Agent : Create user message
Agent->>Provider : Stream message history
Provider->>Agent : Stream thinking and content
Provider->>Agent : Send tool call
Agent->>Tool : Execute tool with parameters
Tool->>Agent : Return tool result
Agent->>Provider : Send tool result as message
Provider->>Agent : Continue response generation
Agent->>Client : Stream AgentEvents
Provider->>Agent : Send completion
Agent->>Client : Send final response
```

**Diagram sources**
- [agent.go](file://internal/llm/agent/agent.go#L342-L380)
- [agent.go](file://internal/llm/agent/agent.go#L383-L491)

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L92-L236)
- [agent.go](file://internal/llm/agent/agent.go#L342-L491)

## Agent-to-Agent Communication and Context Sharing

The agent system supports agent-to-agent communication through the `agentTool` mechanism, which allows one agent to invoke another agent as a tool. This pattern enables specialized agents to delegate tasks to other agents, creating a hierarchy of agent capabilities. The primary use case is the Coder agent invoking the Task agent to perform context searching and information retrieval.

When a Coder agent is initialized, it creates a Task agent instance and wraps it in an `agentTool` that implements the `BaseTool` interface. This allows the Coder agent to invoke the Task agent just like any other tool, passing a prompt that describes the search task. The Task agent executes in a separate session, and its results are returned to the Coder agent as a tool response.

Context sharing between agents occurs through the session hierarchy and cost aggregation. When a Task agent completes its work, the parent session's cost is updated with the child session's usage, providing accurate accounting. The agent tool also handles proper context propagation, ensuring that session and message identifiers are available within the tool execution context.

```mermaid
sequenceDiagram
participant CoderAgent
participant AgentTool
participant TaskAgent
participant Session
CoderAgent->>AgentTool : Invoke with search prompt
AgentTool->>Session : Create task session
AgentTool->>TaskAgent : Run in new session
TaskAgent->>TaskAgent : Execute search tools
TaskAgent->>AgentTool : Return results
AgentTool->>Session : Update parent session cost
AgentTool->>CoderAgent : Return text response
```

**Diagram sources**
- [agent-tool.go](file://internal/llm/agent/agent-tool.go#L13-L17)
- [agent-tool.go](file://internal/llm/agent/agent-tool.go#L45-L93)

**Section sources**
- [agent-tool.go](file://internal/llm/agent/agent-tool.go#L13-L106)
- [agent.go](file://internal/llm/agent/agent.go#L106-L117)

## Error Handling and Operation Management

The agent system implements comprehensive error handling and operation management to ensure reliable execution and graceful recovery from failures. The system defines common errors such as `ErrRequestCancelled` and `ErrSessionBusy` that are used consistently across the codebase to indicate specific failure modes.

Operation management includes support for request cancellation, busy state detection, and timeout handling. Agents track active requests using a map of session IDs to cancel functions, allowing for precise cancellation of specific operations. The system also implements a prompt queue that holds requests when a session is busy, preventing loss of user input during high-load periods.

Error handling is integrated throughout the execution pipeline, with proper recovery from panics using the `log.RecoverPanic` function. Tool execution errors are captured and returned as tool results with error flags, allowing the LLM to respond appropriately to tool failures. The system also tracks token usage and costs, updating session records with usage metrics after each operation.

```mermaid
flowchart TD
Start([Operation Start]) --> BusyCheck["Check if session is busy"]
BusyCheck --> |Busy| QueuePrompt["Add to prompt queue"]
BusyCheck --> |Not Busy| RegisterRequest["Register active request"]
RegisterRequest --> ExecuteOperation["Execute agent operation"]
ExecuteOperation --> ErrorCheck["Check for errors/cancellation"]
ErrorCheck --> |Error| HandleError["Handle error and cleanup"]
ErrorCheck --> |Success| CompleteOperation["Complete operation"]
HandleError --> UnregisterRequest["Unregister request"]
CompleteOperation --> UnregisterRequest
UnregisterRequest --> End([Operation Complete])
```

**Diagram sources**
- [agent.go](file://internal/llm/agent/agent.go#L29-L32)
- [agent.go](file://internal/llm/agent/agent.go#L243-L259)
- [agent.go](file://internal/llm/agent/agent.go#L347-L354)

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L29-L32)
- [agent.go](file://internal/llm/agent/agent.go#L243-L259)
- [agent.go](file://internal/llm/agent/agent.go#L347-L354)

## Conclusion

The Agent System API provides a robust framework for LLM-powered software engineering agents with specialized capabilities for coding, task execution, and context searching. The system's modular design separates concerns between agent types, tools, and prompts, enabling flexible configuration and extension. Key features include agent-to-agent delegation, MCP tool integration, sophisticated prompt templating, and comprehensive operation management.

The architecture supports both interactive and automated workflows, with real-time event streaming and proper error handling. The system is designed for extensibility, allowing new agent types, tools, and prompt templates to be added without modifying core components. This documentation covers the essential aspects of the API, providing a foundation for understanding and extending the agent system's capabilities.
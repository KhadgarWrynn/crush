# Coder Agent

<cite>
**Referenced Files in This Document**   
- [main.go](file://main.go)
- [internal/app/app.go](file://internal/app/app.go)
- [internal/llm/agent/agent.go](file://internal/llm/agent/agent.go)
- [internal/llm/agent/agent-tool.go](file://internal/llm/agent/agent-tool.go)
- [internal/llm/tools/edit.go](file://internal/llm/tools/edit.go)
- [internal/llm/tools/bash.go](file://internal/llm/tools/bash.go)
- [internal/llm/tools/diagnostics.go](file://internal/llm/tools/diagnostics.go)
- [internal/llm/prompt/coder.go](file://internal/llm/prompt/coder.go)
- [internal/config/config.go](file://internal/config/config.go)
- [internal/tui/page/chat/chat.go](file://internal/tui/page/chat/chat.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Dependency Analysis](#dependency-analysis)
7. [Performance Considerations](#performance-considerations)
8. [Troubleshooting Guide](#troubleshooting-guide)
9. [Conclusion](#conclusion)

## Introduction
The Coder Agent is a central component of the Crush application, designed to assist developers in executing coding tasks through natural language interaction. It leverages large language models (LLMs) and integrates with various tools such as file editors, shell executors, and LSP diagnostics to perform code generation, editing, and understanding tasks. The agent operates within a session-based context, preserving conversational history and enabling multi-step workflows. It supports dynamic model switching, permission-controlled tool execution, and extensible capabilities via Model Context Protocol (MCP) servers. This document provides a comprehensive analysis of the Coder Agent's implementation, functionality, and integration within the Crush ecosystem.

## Project Structure
The Crush repository follows a modular Go project structure with internal packages organized by functionality. The core logic for the Coder Agent resides primarily in the `internal/llm/agent` package, while supporting tools are located in `internal/llm/tools`. Configuration management is handled in `internal/config`, session and message services in `internal/session` and `internal/message`, and user interface components in `internal/tui`. The application entry point is `main.go`, and initialization occurs through the `internal/app` package.

```mermaid
graph TB
subgraph "Core Agent"
A[agent.go] --> B[agent-tool.go]
A --> C[mcp-tools.go]
end
subgraph "Tools"
D[edit.go] --> A
E[bash.go] --> A
F[diagnostics.go] --> A
G[view.go] --> A
H[ls.go] --> A
end
subgraph "Services"
I[config.go] --> A
J[sessions.go] --> A
K[messages.go] --> A
L[lsp/client.go] --> A
end
subgraph "UI Layer"
M[chat.go] --> A
N[app.go] --> A
end
A --> I
A --> J
K --> A
L --> A
```

**Diagram sources**
- [internal/llm/agent/agent.go](file://internal/llm/agent/agent.go)
- [internal/llm/tools/edit.go](file://internal/llm/tools/edit.go)
- [internal/llm/tools/bash.go](file://internal/llm/tools/bash.go)
- [internal/llm/tools/diagnostics.go](file://internal/llm/tools/diagnostics.go)
- [internal/config/config.go](file://internal/config/config.go)
- [internal/session/session.go](file://internal/session/session.go)
- [internal/message/message.go](file://internal/message/message.go)
- [internal/lsp/client.go](file://internal/lsp/client.go)
- [internal/tui/page/chat/chat.go](file://internal/tui/page/chat/chat.go)
- [internal/app/app.go](file://internal/app/app.go)

**Section sources**
- [internal/app/app.go](file://internal/app/app.go)
- [internal/llm/agent/agent.go](file://internal/llm/agent/agent.go)

## Core Components
The Coder Agent is implemented as a service that conforms to the `Service` interface defined in `agent.go`. It encapsulates an LLM provider, a set of executable tools, and integrates with session, message, and permission systems. The agent processes user requests by creating message histories, streaming responses from the LLM, handling tool calls, and managing state across asynchronous operations. Key components include the agent core, tool execution framework, and event publishing system.

**Section sources**
- [internal/llm/agent/agent.go](file://internal/llm/agent/agent.go#L1-L100)
- [internal/llm/agent/agent-tool.go](file://internal/llm/agent/agent-tool.go#L1-L20)

## Architecture Overview
The Coder Agent follows a service-oriented architecture where it acts as a coordinator between the LLM, various tools, and application services. It receives user input through the chat interface, creates a message history, streams responses from the LLM, executes tool calls with proper permission checks, and publishes events for UI updates. The agent maintains request state using context cancellation and tracks active requests to prevent concurrent execution conflicts.

```mermaid
sequenceDiagram
participant UI as "Chat UI"
participant Agent as "Coder Agent"
participant LLM as "LLM Provider"
participant Tools as "Tool Executors"
participant Services as "Session/Messages"
UI->>Agent : sendMessage(text)
Agent->>Services : List messages
Agent->>Services : Get session
Agent->>LLM : StreamResponse(history)
loop Stream Processing
LLM->>Agent : ProviderEvent
Agent->>Agent : processEvent()
alt Tool Use
Agent->>Tools : Execute tool
Tools->>Agent : ToolResponse
Agent->>LLM : Continue with tool result
end
end
Agent->>Services : Save assistant message
Agent->>UI : Publish AgentEvent
```

**Diagram sources**
- [internal/llm/agent/agent.go](file://internal/llm/agent/agent.go#L200-L800)
- [internal/tui/page/chat/chat.go](file://internal/tui/page/chat/chat.go#L672-L723)

## Detailed Component Analysis

### Coder Agent Implementation
The Coder Agent is instantiated via `NewAgent()` which configures the LLM provider, initializes tools, and sets up internal state management. It implements the `Service` interface with methods for running requests, canceling operations, and checking busy status. The agent uses a pubsub broker to notify subscribers of events such as responses, errors, and summarization progress.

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
}
class agent {
-Broker *pubsub.Broker[AgentEvent]
-agentCfg config.Agent
-provider provider.Provider
-providerID string
-titleProvider provider.Provider
-summarizeProvider provider.Provider
-activeRequests *csync.Map[string, context.CancelFunc]
-tools *csync.LazySlice[tools.BaseTool]
-promptQueue *csync.Map[string, []string]
}
Service <|-- agent
agent --> "1" provider.Provider
agent --> "1..*" tools.BaseTool
agent --> "1" pubsub.Broker
```

**Diagram sources**
- [internal/llm/agent/agent.go](file://internal/llm/agent/agent.go#L50-L150)

#### Request Processing Flow
The agent processes requests through a structured flow that handles message creation, streaming, tool execution, and response generation. When a request arrives, it checks if the session is busy and queues prompts if necessary. It then creates a user message, streams the LLM response, handles tool calls with permission checks, and returns the final assistant message.

```mermaid
flowchart TD
Start([Start Run]) --> CheckBusy["IsSessionBusy(sessionID)?"]
CheckBusy --> |Yes| QueuePrompt["Add to promptQueue"]
CheckBusy --> |No| CreateContext["Create context.WithCancel"]
CreateContext --> SetActive["activeRequests.Set(sessionID, cancel)"]
SetActive --> CreateUserMsg["createUserMessage()"]
CreateUserMsg --> GetHistory["Append to msgHistory"]
GetHistory --> StreamLoop["For each event in stream"]
StreamLoop --> ProcessEvent["processEvent()"]
ProcessEvent --> IsTool["Event is ToolUse?"]
IsTool --> |Yes| ExecuteTool["Execute tool with permission check"]
ExecuteTool --> AppendResult["Append tool result to history"]
AppendResult --> ContinueLoop["Continue loop"]
IsTool --> |No| IsComplete["Event is Complete?"]
IsComplete --> |Yes| FinishMessage["Add finish reason"]
FinishMessage --> PublishEvent["Publish AgentEvent"]
PublishEvent --> Cleanup["activeRequests.Del(), cancel()"]
Cleanup --> End([End])
ContinueLoop --> StreamLoop
```

**Diagram sources**
- [internal/llm/agent/agent.go](file://internal/llm/agent/agent.go#L300-L700)

**Section sources**
- [internal/llm/agent/agent.go](file://internal/llm/agent/agent.go#L200-L800)

### Built-in Tools Integration

#### Edit Tool
The Edit tool enables precise file modifications by replacing text, creating new files, or deleting content. It requires exact matching of the old string with sufficient context to ensure uniqueness. The tool performs permission checks, maintains file history, and triggers LSP diagnostics after modifications.

```mermaid
classDiagram
class EditParams {
+FilePath string
+OldString string
+NewString string
+ReplaceAll bool
}
class EditResponseMetadata {
+Additions int
+Removals int
+OldContent string
+NewContent string
}
class editTool {
-lspClients map[string]*lsp.Client
-permissions permission.Service
-files history.Service
-workingDir string
}
editTool --> EditParams
editTool --> EditResponseMetadata
editTool ..|> tools.BaseTool
tools.BaseTool <|-- editTool
```

**Diagram sources**
- [internal/llm/tools/edit.go](file://internal/llm/tools/edit.go#L1-L100)

**Section sources**
- [internal/llm/tools/edit.go](file://internal/llm/tools/edit.go#L1-L538)

#### Bash Tool
The Bash tool executes shell commands in a persistent session with security restrictions. It blocks dangerous commands like package managers and system administration tools. The tool implements output truncation, metadata tracking, and working directory preservation across commands.

```mermaid
classDiagram
class BashParams {
+Command string
+Timeout int
}
class BashResponseMetadata {
+StartTime int64
+EndTime int64
+Output string
+WorkingDirectory string
}
class bashTool {
-permissions permission.Service
-workingDir string
}
bashTool --> BashParams
bashTool --> BashResponseMetadata
bashTool ..|> tools.BaseTool
tools.BaseTool <|-- bashTool
```

**Diagram sources**
- [internal/llm/tools/bash.go](file://internal/llm/tools/bash.go#L1-L100)

**Section sources**
- [internal/llm/tools/bash.go](file://internal/llm/tools/bash.go#L1-L470)

#### Diagnostics Tool
The Diagnostics tool retrieves LSP diagnostics for files or the entire project. It notifies LSP clients when files are opened, waits for diagnostic updates, and formats results with severity-based sorting and summarization.

```mermaid
classDiagram
class DiagnosticsParams {
+FilePath string
}
class diagnosticsTool {
-lspClients map[string]*lsp.Client
}
diagnosticsTool --> DiagnosticsParams
diagnosticsTool ..|> tools.BaseTool
tools.BaseTool <|-- diagnosticsTool
```

**Diagram sources**
- [internal/llm/tools/diagnostics.go](file://internal/llm/tools/diagnostics.go#L1-L50)

**Section sources**
- [internal/llm/tools/diagnostics.go](file://internal/llm/tools/diagnostics.go#L1-L310)

### Agent Tool
The Agent tool allows the Coder Agent to delegate tasks to a secondary "task" agent specialized in searching and context retrieval. This enables efficient handling of complex queries without modifying files. The tool creates a new session, runs the task, and returns results while maintaining cost tracking.

```mermaid
classDiagram
class AgentParams {
+Prompt string
}
class agentTool {
-agent Service
-sessions session.Service
-messages message.Service
}
agentTool --> AgentParams
agentTool ..|> tools.BaseTool
tools.BaseTool <|-- agentTool
```

**Diagram sources**
- [internal/llm/agent/agent-tool.go](file://internal/llm/agent/agent-tool.go#L1-L50)

**Section sources**
- [internal/llm/agent/agent-tool.go](file://internal/llm/agent/agent-tool.go#L1-L107)

## Dependency Analysis
The Coder Agent has a rich dependency graph connecting it to various services and tools. It depends on configuration, session, message, permission, and LSP services while providing an interface for tool integration.

```mermaid
graph TD
A[Coder Agent] --> B[LLM Provider]
A --> C[Configuration]
A --> D[Sessions]
A --> E[Messages]
A --> F[Permissions]
A --> G[LSP Clients]
A --> H[History]
A --> I[Edit Tool]
A --> J[Bash Tool]
A --> K[Diagnostics Tool]
A --> L[View Tool]
A --> M[LS Tool]
A --> N[Agent Tool]
I --> G
I --> F
I --> H
J --> F
K --> G
N --> D
N --> E
```

**Diagram sources**
- [internal/llm/agent/agent.go](file://internal/llm/agent/agent.go)
- [internal/llm/tools/edit.go](file://internal/llm/tools/edit.go)
- [internal/llm/tools/bash.go](file://internal/llm/tools/bash.go)
- [internal/llm/tools/diagnostics.go](file://internal/llm/tools/diagnostics.go)
- [internal/llm/agent/agent-tool.go](file://internal/llm/agent/agent-tool.go)

**Section sources**
- [internal/llm/agent/agent.go](file://internal/llm/agent/agent.go)
- [internal/llm/tools/edit.go](file://internal/llm/tools/edit.go)
- [internal/llm/tools/bash.go](file://internal/llm/tools/bash.go)
- [internal/llm/tools/diagnostics.go](file://internal/llm/tools/diagnostics.go)
- [internal/llm/agent/agent-tool.go](file://internal/llm/agent/agent-tool.go)

## Performance Considerations
The Coder Agent is designed with performance in mind, implementing several optimizations:
- Lazy initialization of tools to reduce startup time
- Persistent shell sessions to maintain environment state
- Efficient message queuing for back-to-back requests
- Concurrent tool execution when possible
- Output truncation to prevent overwhelming responses
- Context-aware prompting to minimize token usage

For large codebases, the agent leverages LSP diagnostics and MCP servers to provide rich context without loading entire files. When handling complex refactoring tasks, it's recommended to break changes into smaller, focused operations to maintain clarity and reduce error risk.

## Troubleshooting Guide
Common issues with the Coder Agent and their solutions:

**Incomplete Edits**: Occur when the `old_string` doesn't match exactly or lacks sufficient context. Solution: Include 3-5 lines of surrounding context and verify whitespace matches exactly.

**Permission Denied Errors**: Happen when tools require explicit user approval. Solution: Either grant permission when prompted or configure allowed tools in `crush.json`.

**Incorrect File Paths**: Result from using relative paths. Solution: Always use absolute paths starting with `/`.

**Multiple Matching Instances**: Occur when `old_string` appears multiple times and `replace_all` is false. Solution: Add more context to make the match unique or set `replace_all` to true.

**Stale File Content**: Happens when files are modified outside Crush. Solution: Use the View tool to refresh file content before editing.

**Slow LSP Diagnostics**: Can delay edit operations. Solution: Ensure LSP servers are properly configured and responsive.

**Section sources**
- [internal/llm/tools/edit.go](file://internal/llm/tools/edit.go#L100-L200)
- [internal/llm/tools/bash.go](file://internal/llm/tools/bash.go#L100-L200)
- [internal/llm/tools/diagnostics.go](file://internal/llm/tools/diagnostics.go#L100-L200)

## Conclusion
The Coder Agent in Crush provides a powerful interface between natural language requests and code manipulation tasks. By integrating LLMs with a rich set of tools and services, it enables developers to perform complex coding operations through conversational interaction. Its architecture emphasizes safety through permission checks, efficiency through lazy initialization and persistent sessions, and accuracy through context-aware prompting and precise edit requirements. The agent's design allows for extensibility via MCP servers while maintaining a clean separation of concerns between components. With proper understanding of its capabilities and limitations, developers can leverage the Coder Agent to significantly enhance their productivity in code generation, editing, and understanding workflows.
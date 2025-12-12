# Core Concepts

<cite>
**Referenced Files in This Document**   
- [session.go](file://internal/session/session.go)
- [message.go](file://internal/message/message.go)
- [agent.go](file://internal/llm/agent/agent.go)
- [tools.go](file://internal/llm/tools/tools.go)
- [permission.go](file://internal/permission/permission.go)
- [tui.go](file://internal/tui/tui.go)
- [app.go](file://internal/app/app.go)
- [db.go](file://internal/db/db.go)
</cite>

## Table of Contents
1. [Session](#session)
2. [Message](#message)
3. [Agent](#agent)
4. [Tool System](#tool-system)
5. [Permission Model](#permission-model)
6. [Context Management](#context-management)
7. [TUI Architecture](#tui-architecture)
8. [Component Interaction Flow](#component-interaction-flow)
9. [Common Misconceptions](#common-misconceptions)

## Session

A **Session** in Crush represents a persistent conversation context that maintains state across interactions. Each session is uniquely identified and stores message history, file versions, and metadata such as token usage and cost tracking. Sessions are persisted in SQLite via the database layer, ensuring durability and support for multiple concurrent work contexts.

The `Session` struct contains key fields:
- **ID**: Unique identifier for the session
- **ParentSessionID**: Reference to parent session for hierarchical organization
- **Title**: Human-readable name generated or set by the user
- **MessageCount**: Number of messages in the session
- **PromptTokens** and **CompletionTokens**: Token usage metrics
- **Cost**: Accumulated cost based on model pricing
- **CreatedAt** and **UpdatedAt**: Timestamps for lifecycle tracking

Sessions can be created, listed, retrieved, updated, and deleted through the `Service` interface, which implements pub/sub semantics to notify subscribers of changes.

```mermaid
classDiagram
class Session {
+string ID
+string ParentSessionID
+string Title
+int64 MessageCount
+int64 PromptTokens
+int64 CompletionTokens
+string SummaryMessageID
+float64 Cost
+int64 CreatedAt
+int64 UpdatedAt
}
class Service {
+Create(ctx, title) Session
+Get(ctx, id) Session
+List(ctx) []Session
+Save(ctx, session) Session
+Delete(ctx, id)
}
Service --> Session : "manages"
```

**Diagram sources**
- [session.go](file://internal/session/session.go#L10-L25)

**Section sources**
- [session.go](file://internal/session/session.go#L8-L156)

## Message

A **Message** in Crush encapsulates a single exchange within a session, supporting multiple content types through a polymorphic structure. Messages are stored in the database with rich metadata and support streaming updates during generation.

Key components of a `Message`:
- **Role**: One of `user`, `assistant`, `tool`, or `system`
- **Parts**: A list of heterogeneous content parts including text, reasoning steps, tool calls, and results
- **Model** and **Provider**: Originating LLM and provider information
- **CreatedAt** and **UpdatedAt**: Timestamps for message lifecycle

The `ContentPart` interface allows extensibility with concrete types:
- **TextContent**: Plain text content
- **ReasoningContent**: Internal reasoning steps (e.g., "thinking" traces)
- **ToolCall**: Request to execute a tool with input parameters
- **ToolResult**: Response from tool execution
- **Finish**: Termination marker with reason (e.g., "stop", "tool_use")

Messages are created with `CreateMessageParams` and serialized using a wrapper pattern that preserves type information during JSON marshaling.

```mermaid
classDiagram
class Message {
+string ID
+string SessionID
+MessageRole Role
+[]ContentPart Parts
+string Model
+string Provider
+int64 CreatedAt
+int64 UpdatedAt
}
class ContentPart {
<<interface>>
}
class TextContent {
+string Text
}
class ToolCall {
+string ID
+string Name
+map[string]interface{} Input
}
class ToolResult {
+string ToolCallID
+string Content
+bool IsError
}
class Finish {
+FinishReason Reason
+int64 Time
}
Message --> ContentPart : "contains"
ContentPart <|-- TextContent
ContentPart <|-- ToolCall
ContentPart <|-- ToolResult
ContentPart <|-- Finish
```

**Diagram sources**
- [message.go](file://internal/message/message.go#L20-L50)

**Section sources**
- [message.go](file://internal/message/message.go#L1-L282)

## Agent

The **Agent** architecture in Crush implements a modular AI processing system with specialized agents handling different responsibilities. The primary agents are:
- **Coder Agent**: Handles code-related tasks and editing
- **Task Agent**: Manages general task execution and planning

Agents are implemented as stateful services that maintain references to configuration, message and session services, tools, and LLM providers. They support streaming responses, cancellation, and summarization.

Key features:
- **Model Awareness**: Each agent is bound to a specific model type
- **Streaming Processing**: Real-time event handling via `StreamResponse`
- **Cancellation Support**: Context-based request cancellation
- **Summarization**: Long conversation compression using large models
- **Queue Management**: Handles backpressure with prompt queuing

The `agent.Run` method orchestrates message processing by:
1. Creating a user message
2. Streaming LLM responses
3. Handling tool calls
4. Executing tools with permission checks
5. Returning results or continuing the loop

```mermaid
sequenceDiagram
participant User
participant Agent
participant LLM
participant Tool
User->>Agent : Submit prompt
Agent->>Agent : Create user message
Agent->>LLM : Stream request with history
loop Stream Events
LLM->>Agent : Thinking delta
Agent->>Agent : Update assistant message
LLM->>Agent : Tool call
Agent->>Tool : Execute tool
Tool->>Agent : Return result
Agent->>LLM : Send tool result
end
LLM->>Agent : Final content
Agent->>Agent : Save assistant message
Agent->>User : Return response
```

**Diagram sources**
- [agent.go](file://internal/llm/agent/agent.go#L150-L200)

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L1-L1028)

## Tool System

The **Tool System** enables secure execution of file, shell, and network operations through a pluggable interface. Tools are implemented as independent modules that adhere to the `BaseTool` interface.

Available tools include:
- **File Operations**: `view`, `edit`, `write`, `ls`, `grep`
- **Shell Commands**: `bash`, `fetch`, `download`
- **Code Intelligence**: `diagnostics`, `sourcegraph`
- **MCP Integration**: `stdio`, `http`, `sse` transports

Each tool implements:
- **Info()**: Metadata including name and description
- **Run(ctx, call)**: Execution logic with context and input

Tools are registered with the agent and made available for LLM invocation. Execution is gated by the permission system.

```mermaid
classDiagram
class BaseTool {
<<interface>>
+Info() ToolInfo
+Run(ctx, call) ToolResponse
}
class BashTool {
+Run(ctx, call) ToolResponse
}
class EditTool {
+Run(ctx, call) ToolResponse
}
class ViewTool {
+Run(ctx, call) ToolResponse
}
class MCPTool {
+Run(ctx, call) ToolResponse
}
BaseTool <|-- BashTool
BaseTool <|-- EditTool
BaseTool <|-- ViewTool
BaseTool <|-- MCPTool
```

**Diagram sources**
- [tools.go](file://internal/llm/tools/tools.go#L10-L25)

**Section sources**
- [tools.go](file://internal/llm/tools/tools.go#L1-L50)

## Permission Model

Crush implements a **Permission Model** that requires explicit user approval for potentially dangerous operations. By default, all tool executions require confirmation.

Two modes of operation:
- **Interactive Mode**: Prompt for each tool call
- **YOLO Mode**: Auto-approve all tools (enabled with `--yolo` flag)

Permissions can be pre-approved via configuration:
```json
{
  "permissions": {
    "allowed_tools": ["view", "ls", "grep"]
  }
}
```

The `permission.Service` evaluates whether a tool call should proceed based on current settings and user input. This prevents unauthorized file modifications or command execution.

```mermaid
flowchart TD
A[Tool Call Request] --> B{In Allowed List?}
B --> |Yes| C[Execute]
B --> |No| D{YOLO Mode?}
D --> |Yes| C
D --> |No| E[Show Prompt]
E --> F{User Approves?}
F --> |Yes| C
F --> |No| G[Reject]
```

**Diagram sources**
- [permission.go](file://internal/permission/permission.go#L15-L30)

**Section sources**
- [permission.go](file://internal/permission/permission.go#L1-L50)

## Context Management

Crush provides **Context Management** through automatic code indexing and LSP-enhanced awareness. The system automatically includes relevant code files in the context window based on project structure and user activity.

Features:
- **Automatic Indexing**: Scans project files using `.gitignore` and `.crushignore`
- **LSP Integration**: Connects to language servers for semantic understanding
- **Code Search**: Supports `grep`, `rg`, and `ls` for context discovery
- **File Watching**: Monitors changes via filesystem watchers

LSP clients provide diagnostics, hover information, and symbol lookup, enhancing the agent's understanding of code semantics beyond simple text matching.

**Section sources**
- [app.go](file://internal/app/app.go#L15-L40)
- [lsp.go](file://internal/app/lsp.go#L10-L25)

## TUI Architecture

The **TUI Architecture** is built on the Bubble Tea framework with a pub/sub update system. The interface is composed of reusable components that react to events.

Key components:
- **Chat View**: Displays message history with syntax highlighting
- **Editor**: Inline input with keybindings
- **Sidebar**: Session management and file browser
- **Status Bar**: Shows model, tokens, and cost
- **Dialogs**: Modal prompts for permissions and configuration

The TUI subscribes to events from the application layer and re-renders accordingly, ensuring real-time updates during streaming responses.

```mermaid
graph TD
A[TUI] --> B[Pub/Sub Broker]
B --> C[App Events]
C --> D[Render Update]
D --> A
E[User Input] --> A
A --> F[Command]
F --> G[App]
G --> B
```

**Diagram sources**
- [tui.go](file://internal/tui/tui.go#L20-L35)

**Section sources**
- [tui.go](file://internal/tui/tui.go#L1-L100)

## Component Interaction Flow

The core interaction flow in Crush follows a unidirectional data flow from user input to persistence and back to UI:

```mermaid
sequenceDiagram
participant User
participant TUI
participant App
participant Agent
participant Tools
participant DB
User->>TUI : Type message
TUI->>App : Submit input
App->>Agent : HandleMessage(session, content)
Agent->>DB : Load session and messages
Agent->>LLM : Stream request
loop Tool Use
LLM->>Agent : ToolCall
Agent->>Tools : Execute
alt Permission Required
Tools->>App : Request approval
App->>TUI : Show dialog
TUI->>User : Prompt
User->>TUI : Approve
TUI->>App : Confirm
end
Tools->>Agent : Result
Agent->>LLM : Send result
end
Agent->>DB : Save messages and session
DB->>App : Confirm
App->>TUI : Publish update
TUI->>User : Display response
```

This flow ensures that all state changes are tracked, permissions are enforced, and the UI remains synchronized with the application state.

**Diagram sources**
- [app.go](file://internal/app/app.go#L100-L150)
- [agent.go](file://internal/llm/agent/agent.go#L300-L400)

**Section sources**
- [app.go](file://internal/app/app.go#L1-L200)
- [agent.go](file://internal/llm/agent/agent.go#L1-L1028)

## Common Misconceptions

### State Persistence
**Misconception**: Sessions are stored in memory only.  
**Reality**: All sessions and messages are persisted in SQLite, surviving application restarts.

### Tool Safety
**Misconception**: Tools can execute arbitrary commands without restrictions.  
**Reality**: All tool executions are gated by the permission system, requiring explicit approval unless in YOLO mode.

### LLM Context
**Misconception**: The LLM only sees the current message.  
**Reality**: Crush automatically includes relevant context from the session history and codebase, enhanced by LSP data.

### Configuration
**Misconception**: Configuration is global only.  
**Reality**: Crush supports project-local `.crush.json`, user-global config, and environment variables with proper precedence.

**Section sources**
- [session.go](file://internal/session/session.go#L1-L156)
- [permission.go](file://internal/permission/permission.go#L1-L50)
- [README.md](file://README.md#L100-L200)
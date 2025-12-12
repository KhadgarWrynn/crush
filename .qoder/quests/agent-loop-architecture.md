# Agent Loop Architecture

## Overview

Crush is a terminal-based AI-powered development assistant that provides an interactive chat interface with sophisticated AI agent capabilities. The system implements a multi-layered agent loop architecture that handles user interactions, AI provider communication, tool execution, and real-time streaming responses.

## Architecture

The agent loop architecture consists of several interconnected layers that work together to provide a seamless AI-assisted development experience:

```mermaid
graph TB
    subgraph "User Interface Layer"
        A[TUI Application] --> B[Chat Page]
        B --> C[Message Editor]
        B --> D[Message List]
        B --> E[Sidebar]
    end
    
    subgraph "Agent Layer"
        F[Agent Service] --> G[Agent Loop]
        G --> H[Message Processing]
        G --> I[Tool Execution]
        G --> J[Event Handling]
    end
    
    subgraph "Provider Layer"
        K[Provider Interface] --> L[OpenAI Provider]
        K --> M[Anthropic Provider]
        K --> N[Gemini Provider]
        K --> O[Bedrock Provider]
    end
    
    subgraph "Tool Layer"
        P[Tool Registry] --> Q[File Operations]
        P --> R[Code Analysis]
        P --> S[Shell Commands]
        P --> T[LSP Integration]
        P --> U[MCP Tools]
    end
    
    subgraph "Data Layer"
        V[Session Service] --> W[SQLite Database]
        X[Message Service] --> W
        Y[History Service] --> W
    end
    
    A --> F
    F --> K
    F --> P
    F --> V
    
    style G fill:#ff9999
    style F fill:#99ccff
    style K fill:#99ff99
    style P fill:#ffcc99
```

### Core Agent Loop Flow

The central agent loop follows this execution pattern:

```mermaid
flowchart TD
    A[User Input] --> B{Session Busy?}
    B -->|Yes| C[Queue Prompt]
    B -->|No| D[Create Context]
    
    D --> E[Initialize Agent Message]
    E --> F[Stream Provider Response]
    
    F --> G{Event Type?}
    G -->|Content Delta| H[Update Message Content]
    G -->|Tool Use Start| I[Begin Tool Execution]
    G -->|Tool Use Delta| J[Stream Tool Input]
    G -->|Tool Use Stop| K[Complete Tool Call]
    G -->|Complete| L[Finish Response]
    
    H --> F
    I --> M[Execute Tool]
    J --> F
    K --> N{Has Tool Results?}
    
    M --> O[Tool Response]
    O --> P[Create Tool Message]
    P --> Q[Append to History]
    
    N -->|Yes| Q
    N -->|No| L
    
    Q --> R{More Tools?}
    R -->|Yes| F
    R -->|No| S{Queued Prompts?}
    
    L --> S
    S -->|Yes| T[Process Next Prompt]
    S -->|No| U[End Loop]
    
    T --> D
    
    C --> V[Wait for Completion]
    V --> T
    
    style D fill:#e1f5fe
    style F fill:#f3e5f5
    style M fill:#fff3e0
    style Q fill:#e8f5e8
```

## Component Architecture

### Agent Service Interface

The Agent Service defines the core interface for AI agent operations:

| Method | Description | Return Type |
|--------|-------------|-------------|
| `Run(ctx, sessionID, content, attachments)` | Execute agent with user input | `<-chan AgentEvent` |
| `Cancel(sessionID)` | Cancel active or queued requests | `void` |
| `IsSessionBusy(sessionID)` | Check if session is processing | `bool` |
| `Summarize(ctx, sessionID)` | Generate conversation summary | `error` |
| `QueuedPrompts(sessionID)` | Get number of queued prompts | `int` |

### Event-Driven Architecture

The system uses a publish-subscribe pattern for real-time communication:

```mermaid
sequenceDiagram
    participant U as User
    participant TUI as TUI Layer
    participant A as Agent
    participant P as Provider
    participant T as Tools
    participant DB as Database
    
    U->>TUI: Send Message
    TUI->>A: Run(sessionID, content)
    A->>DB: Create User Message
    A->>P: StreamResponse(messages, tools)
    
    loop Streaming Events
        P->>A: ProviderEvent
        A->>TUI: AgentEvent (via pubsub)
        TUI->>U: Update UI
        
        alt Tool Use Event
            A->>T: Execute Tool
            T->>A: Tool Response
            A->>DB: Create Tool Message
        end
    end
    
    A->>DB: Update Final Message
    A->>TUI: Complete Event
```

### Tool Execution Framework

Tools are executed within the agent loop with the following characteristics:

| Tool Category | Examples | Execution Model |
|---------------|----------|-----------------|
| **File Operations** | View, Edit, Write, Glob | Synchronous |
| **Code Analysis** | Grep, LSP Diagnostics | Synchronous |
| **Shell Commands** | Bash execution | Asynchronous with cancellation |
| **External Services** | Sourcegraph, Download | HTTP-based |
| **MCP Integration** | External protocol tools | Protocol-based |
| **Nested Agents** | Agent tool (task agent) | Recursive agent execution |

### Session and Message Management

The system maintains persistent conversation state:

```mermaid
erDiagram
    Session {
        string ID
        string ParentSessionID
        string Title
        int64 MessageCount
        int64 PromptTokens
        int64 CompletionTokens
        string SummaryMessageID
        float64 Cost
        int64 CreatedAt
        int64 UpdatedAt
    }
    
    Message {
        string ID
        string SessionID
        string Role
        json Parts
        string Model
        string Provider
        int64 CreatedAt
        int64 UpdatedAt
    }
    
    Session ||--o{ Message : contains
```

## Agent Loop State Management

### Request Lifecycle

The agent maintains several concurrent state maps:

| State Map | Purpose | Key Type | Value Type |
|-----------|---------|----------|------------|
| `activeRequests` | Track running requests | `sessionID` | `context.CancelFunc` |
| `promptQueue` | Queue pending prompts | `sessionID` | `[]string` |
| `tools` | Available tool registry | N/A | `LazySlice[BaseTool]` |

### Concurrency and Cancellation

The system supports sophisticated cancellation patterns:

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Processing : Run()
    Processing --> ToolExecution : Tool Use Event
    ToolExecution --> Processing : Tool Complete
    Processing --> Queued : New Request
    Queued --> Processing : Current Complete
    
    Processing --> Canceling : Cancel()
    ToolExecution --> Canceling : Cancel()
    Queued --> Canceling : Cancel()
    Canceling --> Idle : Cleanup Complete
    
    Processing --> Idle : Complete
    ToolExecution --> Idle : Error/Timeout
```

### Provider Integration

Multiple AI providers are supported through a unified interface:

| Provider | Streaming | Tool Support | Special Features |
|----------|-----------|--------------|------------------|
| **OpenAI** | ✅ | ✅ | Function calling, reasoning |
| **Anthropic** | ✅ | ✅ | Thinking mode, context caching |
| **Google Gemini** | ✅ | ✅ | Multimodal support |
| **AWS Bedrock** | ✅ | ✅ | Anthropic models on AWS |

## Real-time Streaming Architecture

### Event Processing Pipeline

The streaming architecture handles multiple event types:

```mermaid
flowchart LR
    A[Provider Stream] --> B{Event Type}
    
    B -->|ContentDelta| C[Update Message Content]
    B -->|ThinkingDelta| D[Update Reasoning]
    B -->|ToolUseStart| E[Begin Tool Call]
    B -->|ToolUseDelta| F[Stream Tool Input]
    B -->|ToolUseStop| G[Complete Tool Call]
    B -->|Complete| H[Finish Message]
    
    C --> I[Publish to TUI]
    D --> I
    E --> I
    F --> I
    G --> J[Execute Tool]
    H --> K[Track Usage]
    
    J --> L[Tool Response]
    L --> M[Create Tool Message]
    M --> N[Continue Loop]
    
    I --> O[Update UI]
    K --> P[Save Session]
    
    style B fill:#ffeb3b
    style J fill:#ff9800
    style I fill:#4caf50
```

### Message Content Structure

Messages support rich content types:

| Content Type | Description | Use Case |
|--------------|-------------|----------|
| `TextContent` | Plain text content | User messages, AI responses |
| `BinaryContent` | File attachments | Images, documents |
| `ToolCall` | Function call data | AI tool invocations |
| `ToolResult` | Tool execution results | Tool responses |
| `Finish` | Completion metadata | Response termination |

## Error Handling and Recovery

### Retry Mechanisms

The system implements intelligent retry logic:

```mermaid
graph TD
    A[Request Failure] --> B{Error Type?}
    B -->|Rate Limit| C[Exponential Backoff]
    B -->|Context Limit| D[Adjust Token Limits]
    B -->|Network Error| E[Linear Retry]
    B -->|Auth Error| F[Fail Immediately]
    
    C --> G{Max Retries?}
    D --> G
    E --> G
    
    G -->|No| H[Retry Request]
    G -->|Yes| I[Report Error]
    
    H --> A
    
    style F fill:#f44336
    style I fill:#f44336
    style C fill:#ff9800
    style D fill:#ff9800
```

### Graceful Degradation

The system handles various failure scenarios:

| Scenario | Behavior | Recovery |
|----------|----------|----------|
| **Provider Unavailable** | Queue requests, show status | Auto-retry when available |
| **Tool Execution Failure** | Continue with error message | Log and proceed |
| **Context Length Exceeded** | Summarize conversation | Automatic context compression |
| **Permission Denied** | Halt tool execution | Request user permission |

## Testing

### Unit Testing Strategy

The agent loop components include comprehensive unit tests:

| Component | Test Coverage | Key Test Areas |
|-----------|---------------|----------------|
| **Agent Core** | Message processing, tool execution | Mocking, concurrency |
| **Providers** | API integration, streaming | Error scenarios, retries |
| **Tools** | Individual tool functionality | Permissions, edge cases |
| **State Management** | Session/message persistence | Data integrity, cleanup |

### Integration Testing

End-to-end testing covers:

- Complete conversation flows
- Tool execution chains
- Multi-provider scenarios
- Error recovery paths
- Performance under load
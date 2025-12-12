# Agent Lifecycle and State Management

<cite>
**Referenced Files in This Document**   
- [agent.go](file://internal/llm/agent/agent.go)
- [session.go](file://internal/session/session.go)
- [app.go](file://internal/app/app.go)
- [agent-tool.go](file://internal/llm/agent/agent-tool.go)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go)
- [broker.go](file://internal/pubsub/broker.go)
- [chat.go](file://internal/tui/page/chat/chat.go)
- [config.go](file://internal/config/config.go)
- [sessions.sql.go](file://internal/db/sessions.sql.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Agent Initialization and Configuration](#agent-initialization-and-configuration)
3. [Session Management and State Persistence](#session-management-and-state-persistence)
4. [Message Processing Pipeline](#message-processing-pipeline)
5. [Pub/Sub System for State Propagation](#pubsub-system-for-state-propagation)
6. [Lifecycle Hooks and Error Recovery](#lifecycle-hooks-and-error-recovery)
7. [Performance Considerations and State Management](#performance-considerations-and-state-management)
8. [Conclusion](#conclusion)

## Introduction
This document provides a comprehensive analysis of agent lifecycle management and state persistence within the Crush application. It details how agents are initialized, how conversational state is maintained across interactions, and the mechanisms for state propagation and persistence. The system leverages a combination of in-memory state, database persistence, and a pub/sub event system to manage agent lifecycles and maintain conversational context. The architecture supports multiple agents with different capabilities, tool integrations, and session-based state management, enabling complex AI-assisted workflows.

## Agent Initialization and Configuration

Agent initialization occurs during application startup through the `InitCoderAgent` function in the App service. The process begins by retrieving the agent configuration from the global configuration, specifically the "coder" agent configuration. The `NewAgent` constructor is then called with the agent configuration and various service dependencies including permissions, sessions, messages, history, and LSP clients. During initialization, the agent sets up its provider client based on the configured model and provider, creates specialized providers for title generation and summarization, and initializes its toolset through a lazy loading mechanism. The agent's toolset is determined by the `AllowedTools` configuration, with all tools available by default. Specialized agents like the "task" agent have restricted tool access. The initialization process also sets up internal state tracking for active requests and prompt queues, establishing the foundation for the agent's lifecycle management.

```mermaid
sequenceDiagram
participant App as App Service
participant Agent as Agent Service
participant Config as Config
participant Tools as Tools Module
App->>Config : Get agent configuration
Config-->>App : Return coder agent config
App->>Agent : NewAgent(config, services...)
Agent->>Config : GetProviderForModel()
Config-->>Agent : Return provider config
Agent->>Config : GetModelByType()
Config-->>Agent : Return model config
Agent->>Tools : Initialize tools (lazy)
Tools-->>Agent : Return tool list
Agent-->>App : Return initialized agent
```

**Diagram sources**
- [app.go](file://internal/app/app.go#L254-L279)
- [agent.go](file://internal/llm/agent/agent.go#L92-L236)
- [config.go](file://internal/config/config.go#L210-L235)

**Section sources**
- [app.go](file://internal/app/app.go#L254-L279)
- [agent.go](file://internal/llm/agent/agent.go#L92-L236)

## Session Management and State Persistence

The system implements a robust session management system that persists conversational state across interactions. Sessions are represented by the `Session` struct which contains essential metadata including ID, title, token counts, cost tracking, and timestamps. The `session.Service` interface provides CRUD operations for session management, with implementations that delegate to database queries through the `db.Querier` interface. Session creation is handled by the `Create` method which generates a new UUID, inserts the session into the database via `CreateSession`, and publishes a `CreatedEvent` through the pub/sub system. The service also supports specialized session types like task sessions and title generation sessions through dedicated creation methods. Session state is persisted in the SQLite database using the `sessions` table, with fields for prompt tokens, completion tokens, cost, and message count that are updated as the conversation progresses. The `Save` method updates session state in the database and triggers appropriate pub/sub events, ensuring that state changes are propagated throughout the system.

```mermaid
classDiagram
class Session {
+string ID
+string ParentSessionID
+string Title
+int64 MessageCount
+int64 PromptTokens
+int64 CompletionTokens
+float64 Cost
+int64 UpdatedAt
+int64 CreatedAt
+string SummaryMessageID
}
class Service {
+Create(ctx, title)
+CreateTaskSession(ctx, toolCallID, parentSessionID, title)
+CreateTitleSession(ctx, parentSessionID)
+Get(ctx, id)
+List(ctx)
+Save(ctx, session)
+Delete(ctx, id)
}
class Queries {
+CreateSession(ctx, arg)
+GetSessionByID(ctx, id)
+ListSessions(ctx)
+UpdateSession(ctx, arg)
+DeleteSession(ctx, id)
}
Service --> Queries : "delegates to"
Service --> Session : "manages"
```

**Diagram sources**
- [session.go](file://internal/session/session.go#L11-L22)
- [sessions.sql.go](file://internal/db/sessions.sql.go#L48-L193)

**Section sources**
- [session.go](file://internal/session/session.go#L40-L132)

## Message Processing Pipeline

The message processing pipeline handles the complete flow from input reception to response generation. When a user submits a message, the `sendMessage` method in the chat page creates a new session if needed and invokes the agent's `Run` method. The `Run` method first checks if the session is busy processing another request, implementing a queuing mechanism for subsequent prompts. If the session is available, it creates a cancellation context and adds it to the `activeRequests` map for lifecycle management. The core processing occurs in the `processGeneration` method, which retrieves the conversation history and constructs the message history for the LLM. The pipeline then enters a loop where it streams responses from the provider, handling various event types including thinking, content generation, and tool usage. When tool usage is detected, the pipeline executes the appropriate tool, collects results, and appends them to the message history before continuing the generation process. The pipeline also handles automatic title generation for new conversations and manages the summarization state by tracking the `SummaryMessageID`. Throughout the process, the agent updates message state in the database and tracks token usage and costs, which are reflected in the session state.

```mermaid
flowchart TD
A[User Input] --> B{Session Busy?}
B --> |Yes| C[Queue Prompt]
B --> |No| D[Create Cancellation Context]
D --> E[Get Conversation History]
E --> F[Construct Message History]
F --> G[Stream Provider Response]
G --> H{Event Type}
H --> |Thinking| I[Update Reasoning Content]
H --> |Content| J[Append Content]
H --> |Tool Use| K[Execute Tool]
K --> L[Create Tool Result Message]
L --> F
H --> |Complete| M[Finalize Message]
M --> N[Update Session Usage]
N --> O[Return Response]
I --> G
J --> G
M --> G
```

**Diagram sources**
- [agent.go](file://internal/llm/agent/agent.go#L342-L491)
- [chat.go](file://internal/tui/page/chat/chat.go#L688-L707)

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L342-L491)

## Pub/Sub System for State Propagation

The pub/sub system plays a critical role in propagating state changes and triggering UI updates across the application. The core component is the `Broker[T]` struct which maintains a map of subscribers and provides thread-safe methods for subscription, publishing, and shutdown. Services that manage state, such as the session and message services, embed the broker and use it to publish events when state changes occur. The application sets up event subscribers during initialization through the `setupSubscriber` function, which creates goroutines that listen for events and forward them to the TUI message channel. This decoupled architecture allows components to react to state changes without direct dependencies. For example, when a session is updated, the session service publishes an `UpdatedEvent` which is received by the chat page components, prompting them to refresh their display. The system handles various event types including session creation/deletion, message updates, permission requests, and agent events. The broker includes safeguards against slow consumers by using non-blocking sends with timeouts, ensuring that a slow subscriber doesn't block the entire system. This event-driven architecture enables real-time UI updates and maintains consistency across different parts of the application as state changes.

```mermaid
classDiagram
class Broker[T] {
-map[chan Event[T]]struct{} subs
-sync.RWMutex mu
-chan struct{} done
-int subCount
+Subscribe(ctx)
+Publish(t, payload)
+Shutdown()
+GetSubscriberCount()
}
class Event[T] {
+EventType Type
+T Payload
}
class Suscriber[T] {
+Subscribe(ctx) <-chan Event[T]
}
class Publisher[T] {
+Publish(t, payload)
}
class SessionService {
+*Broker[Session] Broker
+Create(ctx, title)
+Save(ctx, session)
+Publish(event)
}
class App {
+setupSubscriber()
+Subscribe(program)
}
Broker[T] --> Event[T] : "contains"
SessionService --> Broker[Session] : "embeds"
App --> Broker[Session] : "subscribes to"
App --> SessionService : "listens for events"
```

**Diagram sources**
- [broker.go](file://internal/pubsub/broker.go#L10-L119)
- [app.go](file://internal/app/app.go#L219-L252)

**Section sources**
- [broker.go](file://internal/pubsub/broker.go#L10-L119)

## Lifecycle Hooks and Error Recovery

The system implements comprehensive lifecycle management and error recovery mechanisms to ensure robust operation. Agent lifecycle is managed through context cancellation, with active requests tracked in a `csync.Map` that allows for targeted cancellation of specific sessions. The `Cancel` method handles both regular requests and summarization requests by removing the cancellation function from the map and invoking it. The `CancelAll` method iterates through all active requests to cancel them, providing a clean shutdown mechanism. Error recovery is implemented at multiple levels: the `processGeneration` loop includes context cancellation checks at the start of each iteration, allowing for graceful interruption of long-running operations. Tool execution is wrapped in goroutines with dedicated cancellation handling, ensuring that cancelled requests don't leave orphaned processes. The system also implements panic recovery through the `log.RecoverPanic` function, which prevents crashes from unhandled exceptions. During application shutdown, the `Shutdown` method in the App service coordinates cleanup by cancelling all active operations, shutting down LSP clients, and invoking registered cleanup functions. The agent initialization process includes error handling for missing configurations and failed provider creation, returning descriptive errors that can be handled by the application. Session management includes error handling for database operations, ensuring that transient failures don't compromise data integrity.

```mermaid
sequenceDiagram
participant User as User
participant UI as UI Component
participant Agent as Agent Service
participant Provider as LLM Provider
User->>UI : Cancel request
UI->>Agent : Cancel(sessionID)
Agent->>Agent : Take cancel func from activeRequests
Agent->>Provider : Invoke cancel()
Provider->>Agent : Stop streaming
Agent->>Agent : Remove from activeRequests
Agent->>Agent : Clear prompt queue
Agent->>UI : Publish cancellation event
UI->>User : Show cancellation message
```

**Diagram sources**
- [agent.go](file://internal/llm/agent/agent.go#L243-L259)
- [app.go](file://internal/app/app.go#L313-L346)

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L243-L259)

## Performance Considerations and State Management

The system addresses performance implications of state accumulation through several strategies. Long conversations can lead to increased token usage and slower response times due to the growing context window. The system implements automatic summarization through the `Summarize` method, which can be triggered to condense conversation history and reduce context length. The summarization process retrieves all messages from a session, analyzes the conversation, and generates a concise summary that captures key information. The session state includes a `SummaryMessageID` field that, when set, causes the system to start the message history from the summary point rather than the beginning of the conversation, effectively pruning earlier history. The system also tracks token usage and costs at both the message and session levels, providing visibility into resource consumption. For performance optimization, the agent uses lazy loading for tool initialization through the `csync.LazySlice` wrapper, ensuring that tools are only initialized when first needed. The pub/sub system includes safeguards against memory leaks by properly cleaning up subscriber channels during shutdown. The database schema includes indexes on frequently queried fields like `created_at` to optimize session retrieval performance. These strategies balance the need for comprehensive context with performance considerations, allowing for extended conversations while managing resource usage.

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L730-L800)
- [sessions.sql](file://internal/db/migrations/20250624000000_add_created_at_indexes.sql)

## Conclusion

The agent lifecycle and state management system in Crush demonstrates a sophisticated architecture for maintaining conversational context and managing AI agent operations. By combining in-memory state tracking with persistent storage and a reactive pub/sub event system, the application provides a seamless user experience while ensuring data integrity and performance. The modular design separates concerns between agent logic, session management, and UI updates, enabling extensibility and maintainability. Key strengths include robust error handling, comprehensive lifecycle management, and thoughtful performance optimizations for long-running conversations. The system's ability to handle complex workflows with multiple agents, tool integrations, and session hierarchies makes it well-suited for advanced AI-assisted development tasks. Future enhancements could include more sophisticated state pruning strategies, enhanced monitoring for state corruption detection, and improved resource management for high-volume usage scenarios.
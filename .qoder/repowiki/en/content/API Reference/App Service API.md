# App Service API

<cite>
**Referenced Files in This Document**   
- [internal/app/app.go](file://internal/app/app.go)
- [internal/app/lsp.go](file://internal/app/lsp.go)
- [internal/app/lsp_events.go](file://internal/app/lsp_events.go)
- [internal/session/session.go](file://internal/session/session.go)
- [internal/message/message.go](file://internal/message/message.go)
- [internal/llm/agent/agent.go](file://internal/llm/agent/agent.go)
- [internal/llm/agent/agent-tool.go](file://internal/llm/agent/agent-tool.go)
- [internal/llm/agent/mcp-tools.go](file://internal/llm/agent/mcp-tools.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Architecture Overview](#architecture-overview)
3. [Core Components](#core-components)
4. [App Struct and Dependencies](#app-struct-and-dependencies)
5. [Session Lifecycle Management](#session-lifecycle-management)
6. [Message Processing and Real-Time Updates](#message-processing-and-real-time-updates)
7. [Tool Execution and Agent Coordination](#tool-execution-and-agent-coordination)
8. [LSP Event Handling and Integration](#lsp-event-handling-and-integration)
9. [Concurrency and Thread Safety](#concurrency-and-thread-safety)
10. [Usage Examples](#usage-examples)
11. [Extension Points](#extension-points)
12. [Error Handling and Shutdown](#error-handling-and-shutdown)

## Introduction
The App struct in `internal/app/app.go` serves as the central orchestrator of the Crush application, coordinating interactions between configuration, database, session management, LLM agents, LSP clients, and the TUI interface. This document provides comprehensive API documentation for the App struct, detailing its exported methods, dependencies, concurrency patterns, and integration points. The App manages session creation, message processing, tool execution via LLM agents, and real-time event propagation through a pub/sub system. It also handles lifecycle management of LSP clients and integrates with MCP (Model Context Protocol) tools for extended functionality.

## Architecture Overview

```mermaid
graph TD
App[App Struct] --> Sessions[session.Service]
App --> Messages[message.Service]
App --> History[history.Service]
App --> Permissions[permission.Service]
App --> CoderAgent[agent.Service]
App --> LSPClients[LSPClients Map]
App --> Events[pub/sub Events]
Sessions --> DB[(Database)]
Messages --> DB
History --> DB
CoderAgent --> Permissions
CoderAgent --> Sessions
CoderAgent --> Messages
CoderAgent --> History
CoderAgent --> LSPClients
CoderAgent --> Tools[Tools]
Tools --> BashTool[Bash Tool]
Tools --> EditTool[Edit Tool]
Tools --> ViewTool[View Tool]
Tools --> MCPTools[MCP Tools]
Tools --> DiagnosticsTool[Diagnostics Tool]
LSPClients --> LSPClient1[LSP Client 1]
LSPClients --> LSPClientN[LSP Client N]
App --> TUI[TUI Interface]
App --> EventsBroker[pubsub.Broker]
EventsBroker --> App
style App fill:#f9f,stroke:#333
```

**Diagram sources**
- [internal/app/app.go](file://internal/app/app.go#L1-L347)
- [internal/session/session.go](file://internal/session/session.go#L1-L157)
- [internal/message/message.go](file://internal/message/message.go#L1-L283)
- [internal/llm/agent/agent.go](file://internal/llm/agent/agent.go#L1-L1028)

## Core Components

The App struct integrates several core components to provide a cohesive development environment:

- **Session Management**: Handles creation, retrieval, and persistence of conversation sessions
- **Message Processing**: Manages the lifecycle of messages within sessions, including user input and AI responses
- **LLM Agent**: Coordinates AI-driven code generation and task execution through various tools
- **LSP Integration**: Manages Language Server Protocol clients for code intelligence
- **Permission System**: Controls access to system resources and tools
- **Pub/Sub System**: Facilitates real-time event propagation between components
- **MCP Support**: Integrates with Model Context Protocol servers for extended capabilities

**Section sources**
- [internal/app/app.go](file://internal/app/app.go#L1-L347)
- [internal/session/session.go](file://internal/session/session.go#L1-L157)
- [internal/message/message.go](file://internal/message/message.go#L1-L283)

## App Struct and Dependencies

### App Struct Definition
The App struct serves as the central coordinator for the application, maintaining references to all major services and components:

```go
type App struct {
	Sessions    session.Service
	Messages    message.Service
	History     history.Service
	Permissions permission.Service

	CoderAgent agent.Service

	LSPClients map[string]*lsp.Client

	clientsMutex sync.RWMutex

	watcherCancelFuncs *csync.Slice[context.CancelFunc]
	lspWatcherWG       sync.WaitGroup

	config *config.Config

	serviceEventsWG *sync.WaitGroup
	eventsCtx       context.Context
	events          chan tea.Msg
	tuiWG           *sync.WaitGroup

	globalCtx    context.Context
	cleanupFuncs []func()
}
```

### Dependencies
The App struct depends on the following components:

- **session.Service**: Manages conversation sessions and their metadata
- **message.Service**: Handles message creation, retrieval, and updates
- **history.Service**: Tracks file access history
- **permission.Service**: Manages permissions for tool execution
- **agent.Service**: Coordinates LLM agent operations and tool execution
- **lsp.Client**: Provides Language Server Protocol functionality
- **config.Config**: Application configuration
- **pubsub.Broker**: Event distribution system

**Section sources**
- [internal/app/app.go](file://internal/app/app.go#L1-L347)

## Session Lifecycle Management

### New Function
Initializes a new application instance with all required services.

```go
func New(ctx context.Context, conn *sql.DB, cfg *config.Config) (*App, error)
```

**Parameters:**
- `ctx`: Global context for cancellation and deadlines
- `conn`: Database connection
- `cfg`: Application configuration

**Returns:**
- `*App`: Initialized application instance
- `error`: Error if initialization fails

**Process:**
1. Creates database querier from connection
2. Initializes session, message, and history services
3. Sets up permission service based on configuration
4. Configures LSP clients in background
5. Initializes coder agent if configuration exists
6. Sets up event subscription system

### Session Creation
The App facilitates session creation through its Sessions service:

```go
sess, err := app.Sessions.Create(ctx, title)
```

Each session contains metadata including:
- **ID**: Unique identifier
- **Title**: Descriptive name
- **MessageCount**: Number of messages in session
- **PromptTokens**: Token count for prompts
- **CompletionTokens**: Token count for completions
- **Cost**: Estimated cost of session
- **Timestamps**: CreatedAt and UpdatedAt

**Section sources**
- [internal/app/app.go](file://internal/app/app.go#L50-L150)
- [internal/session/session.go](file://internal/session/session.go#L1-L157)

## Message Processing and Real-Time Updates

### Message Service Integration
The App integrates with the message service to handle message creation and updates:

```go
messageEvents := app.Messages.Subscribe(ctx)
```

### Real-Time Event Propagation
The App uses a pub/sub system to propagate events to the TUI:

```go
func (app *App) setupEvents() {
	ctx, cancel := context.WithCancel(app.globalCtx)
	app.eventsCtx = ctx
	setupSubscriber(ctx, app.serviceEventsWG, "sessions", app.Sessions.Subscribe, app.events)
	setupSubscriber(ctx, app.serviceEventsWG, "messages", app.Messages.Subscribe, app.events)
	// Additional subscribers...
}
```

### Event Subscription
The Subscribe method connects the App to the TUI for real-time updates:

```go
func (app *App) Subscribe(program *tea.Program)
```

This method:
- Establishes a context for TUI message handling
- Adds cleanup functions for graceful shutdown
- Routes events from the internal channel to the TUI program
- Handles context cancellation and channel closure

**Section sources**
- [internal/app/app.go](file://internal/app/app.go#L152-L200)
- [internal/message/message.go](file://internal/message/message.go#L1-L283)

## Tool Execution and Agent Coordination

### Coder Agent Initialization
The App initializes and manages the coder agent:

```go
func (app *App) InitCoderAgent() error
```

This method:
1. Retrieves coder agent configuration
2. Creates a new agent instance with required services
3. Sets up event subscription for the agent
4. Adds MCP client cleanup to shutdown process

### Agent Service Interface
The agent.Service interface provides the following capabilities:

```go
type Service interface {
	pubsub.Suscriber[AgentEvent]
	Model() catwalk.Model
	Run(ctx context.Context, sessionID string, content string, attachments ...message.Attachment) (<-chan AgentEvent, error)
	Cancel(sessionID string)
	CancelAll()
	IsSessionBusy(sessionID string) bool
	IsBusy() bool
	Summarize(ctx context.Context, sessionID string) error
	UpdateModel() error
	QueuedPrompts(sessionID string) int
	ClearQueue(sessionID string)
}
```

### Tool Execution Flow
When processing a request, the agent:
1. Creates a user message with the prompt
2. Streams responses from the LLM provider
3. Handles tool use events (thinking, content, tool calls)
4. Executes requested tools with proper context
5. Returns results through the event channel

**Section sources**
- [internal/app/app.go](file://internal/app/app.go#L180-L200)
- [internal/llm/agent/agent.go](file://internal/llm/agent/agent.go#L1-L1028)
- [internal/llm/agent/agent-tool.go](file://internal/llm/agent/agent-tool.go#L1-L107)

## LSP Event Handling and Integration

### LSP Client Management
The App manages LSP clients through several methods:

```go
func (app *App) initLSPClients(ctx context.Context)
func (app *App) createAndStartLSPClient(ctx context.Context, name string, config config.LSPConfig)
func (app *App) runWorkspaceWatcher(ctx context.Context, name string, workspaceWatcher *watcher.WorkspaceWatcher)
func (app *App) restartLSPClient(ctx context.Context, name string)
```

### LSP Event System
The App implements an event system for LSP client state changes:

```go
var (
	lspStates = csync.NewMap[string, LSPClientInfo]()
	lspBroker = pubsub.NewBroker[LSPEvent]()
)
```

### LSP State Updates
The updateLSPState function manages LSP client state:

```go
func updateLSPState(name string, state lsp.ServerState, err error, client *lsp.Client, diagnosticCount int)
```

This function:
- Updates the internal state map
- Publishes state change events
- Tracks connection timestamps for ready states

**Section sources**
- [internal/app/lsp.go](file://internal/app/lsp.go#L1-L130)
- [internal/app/lsp_events.go](file://internal/app/lsp_events.go#L1-L103)

## Concurrency and Thread Safety

### Goroutine Management
The App uses several synchronization primitives:

- **sync.WaitGroup**: For managing LSP watcher goroutines
- **sync.RWMutex**: For protecting access to LSPClients map
- **context.Context**: For cancellation and deadline propagation
- **csync.Slice**: For thread-safe slice operations

### Event Handling Concurrency
The App handles concurrency through:

```go
func (app *App) Subscribe(program *tea.Program) {
	app.tuiWG.Add(1)
	tuiCtx, tuiCancel := context.WithCancel(app.globalCtx)
	// ...
	defer app.tuiWG.Done()
	// Event loop
}
```

### Cleanup Functions
The App maintains a list of cleanup functions for graceful shutdown:

```go
app.cleanupFuncs = append(app.cleanupFuncs, func() {
	slog.Debug("Cancelling TUI message handler")
	tuiCancel()
	app.tuiWG.Wait()
})
```

These functions are executed during Shutdown to ensure proper resource cleanup.

**Section sources**
- [internal/app/app.go](file://internal/app/app.go#L1-L347)
- [internal/app/lsp.go](file://internal/app/lsp.go#L1-L130)

## Usage Examples

### Initializing the App
```go
ctx := context.Background()
dbConn, err := db.Connect(ctx, "database.db")
if err != nil {
    log.Fatal(err)
}
cfg, err := config.Load()
if err != nil {
    log.Fatal(err)
}
app, err := app.New(ctx, dbConn, cfg)
if err != nil {
    log.Fatal(err)
}
```

### Running in Non-Interactive Mode
```go
err := app.RunNonInteractive(ctx, "Refactor the user authentication module", false)
if err != nil {
    log.Printf("Error: %v", err)
}
```

### Starting a Session
```go
sess, err := app.Sessions.Create(ctx, "Implement user login")
if err != nil {
    log.Printf("Failed to create session: %v", err)
    return
}
app.Permissions.AutoApproveSession(sess.ID)
```

### Sending a Prompt
```go
done, err := app.CoderAgent.Run(ctx, sess.ID, "Add input validation to the login form")
if err != nil {
    log.Printf("Failed to start agent: %v", err)
    return
}
result := <-done
if result.Error != nil {
    log.Printf("Agent error: %v", result.Error)
} else {
    fmt.Println(result.Message.Content().String())
}
```

### Handling Real-Time Updates
```go
messageEvents := app.Messages.Subscribe(ctx)
go func() {
    for event := range messageEvents {
        msg := event.Payload
        if msg.SessionID == sess.ID && msg.Role == message.Assistant {
            fmt.Print(msg.Content().String())
        }
    }
}()
```

**Section sources**
- [internal/app/app.go](file://internal/app/app.go#L202-L280)
- [internal/llm/agent/agent.go](file://internal/llm/agent/agent.go#L1-L1028)

## Extension Points

### Custom Event Listeners
The pub/sub system allows for custom event listeners:

```go
// Subscribe to LSP events
lspEvents := app.SubscribeLSPEvents(ctx)
go func() {
    for event := range lspEvents {
        if event.Type == LSPEventStateChanged {
            log.Printf("LSP client %s state changed to %s", event.Name, event.State)
        }
    }
}()
```

### Middleware Patterns
The App's architecture supports middleware patterns through:

- **Event interception**: Custom handlers can process events before they reach the TUI
- **Agent decoration**: Custom agent wrappers can modify behavior
- **Service proxies**: Custom service implementations can extend functionality

### MCP Integration
The App supports MCP (Model Context Protocol) integration through:

```go
// MCP events can be subscribed to
mcpEvents := agent.SubscribeMCPEvents(ctx)
// MCP states can be queried
states := agent.GetMCPStates()
```

Custom MCP tools can be added by implementing the tools.BaseTool interface and registering them with the agent.

**Section sources**
- [internal/app/lsp_events.go](file://internal/app/lsp_events.go#L1-L103)
- [internal/llm/agent/mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L1-L395)

## Error Handling and Shutdown

### Error Handling Strategy
The App implements comprehensive error handling:

- **Context cancellation**: Proper handling of context.Done()
- **Panic recovery**: Using log.RecoverPanic to prevent crashes
- **Graceful degradation**: Continuing operation when non-critical components fail
- **Detailed logging**: Using slog for structured logging

### Shutdown Process
The Shutdown method performs graceful cleanup:

```go
func (app *App) Shutdown()
```

This method:
1. Cancels all active agent requests
2. Cancels all LSP watcher contexts
3. Waits for LSP watchers to complete
4. Shuts down all LSP clients with timeout
5. Executes all registered cleanup functions

### Cleanup Functions
The App maintains a list of cleanup functions that are executed during shutdown:

```go
app.cleanupFuncs = append(app.cleanupFuncs, func() {
    slog.Debug("Cancelling TUI message handler")
    tuiCancel()
    app.tuiWG.Wait()
})
```

These functions ensure that all resources are properly released and goroutines are terminated.

**Section sources**
- [internal/app/app.go](file://internal/app/app.go#L300-L347)
- [internal/llm/agent/mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L1-L395)
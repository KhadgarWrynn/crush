# API Reference

<cite>
**Referenced Files in This Document**   
- [app.go](file://internal/app/app.go)
- [config.go](file://internal/config/config.go)
- [session.go](file://internal/session/session.go)
- [models.go](file://internal/db/models.go)
- [querier.go](file://internal/db/querier.go)
- [agent.go](file://internal/llm/agent/agent.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Core Data Models](#core-data-models)
3. [App Struct and Service Management](#app-struct-and-service-management)
4. [Configuration System](#configuration-system)
5. [Session Management](#session-management)
6. [Database Interface and Querier](#database-interface-and-querier)
7. [Agent Interface and Implementation](#agent-interface-and-implementation)
8. [Concurrency and Event Handling](#concurrency-and-event-handling)
9. [Extension Points and Plugin Interfaces](#extension-points-and-plugin-interfaces)
10. [Usage Examples](#usage-examples)

## Introduction
This document provides comprehensive API reference documentation for Crush's internal service interfaces. It details the core components responsible for session management, message processing, tool execution, and configuration handling. The system is designed to support interactive and non-interactive AI-assisted coding workflows with extensibility through plugins and external tools. This reference covers data models, service interfaces, configuration options, and integration points with external systems such as LSP servers and MCP tools.

## Core Data Models

### Session Data Model
The `Session` struct represents a conversation or task context within the application. Each session maintains metadata about the interaction, including token usage, cost tracking, and hierarchical relationships.

```go
type Session struct {
	ID               string
	ParentSessionID  string
	Title            string
	MessageCount     int64
	PromptTokens     int64
	CompletionTokens int64
	SummaryMessageID string
	Cost             float64
	CreatedAt        int64
	UpdatedAt        int64
}
```

**Field Descriptions**
- `ID`: Unique identifier for the session (UUID)
- `ParentSessionID`: Reference to parent session for hierarchical organization
- `Title`: Human-readable title summarizing the session purpose
- `MessageCount`: Number of messages in the conversation history
- `PromptTokens`: Cumulative count of input tokens processed
- `CompletionTokens`: Cumulative count of output tokens generated
- `SummaryMessageID`: Reference to the message containing conversation summary
- `Cost`: Estimated monetary cost of processing this session
- `CreatedAt`: Unix timestamp of session creation
- `UpdatedAt`: Unix timestamp of last modification

### Message and File Models
While not fully detailed here, the system includes related models for messages and files. Messages contain role-based content (user, assistant, system) with attachments and metadata. Files track file state and changes within the context of sessions. These models are defined in `internal/db/models.go` and connected through the database querier interface.

**Section sources**
- [session.go](file://internal/session/session.go#L10-L28)
- [models.go](file://internal/db/models.go#L1-L50)

## App Struct and Service Management

### App Structure
The `App` struct serves as the central coordinator for all services in the Crush application. It manages lifecycle, dependencies, and cross-service communication.

```go
type App struct {
	Sessions    session.Service
	Messages    message.Service
	History     history.Service
	Permissions permission.Service
	CoderAgent  agent.Service
	LSPClients  map[string]*lsp.Client
	config      *config.Config
	globalCtx   context.Context
	events      chan tea.Msg
	// ... additional fields
}
```

**Key Components**
- **Services**: Injected service instances for sessions, messages, file history, and permissions
- **CoderAgent**: Primary AI agent for code-related tasks
- **LSPClients**: Map of initialized Language Server Protocol clients
- **Config**: Application configuration object
- **GlobalCtx**: Root context for graceful shutdown
- **Events**: Channel for publishing UI updates (Tea.Msg)

### App Initialization
The `New` function initializes the application with database connection and configuration:

```go
func New(ctx context.Context, conn *sql.DB, cfg *config.Config) (*App, error)
```

**Parameters**
- `ctx`: Root context for application lifecycle
- `conn`: SQL database connection
- `cfg`: Configuration object

**Initialization Process**
1. Creates database querier from connection
2. Initializes session, message, and history services
3. Sets up permission service with working directory and tool policies
4. Configures LSP clients asynchronously
5. Initializes coder agent if configuration is present

**Return Values**
- `*App`: Initialized application instance
- `error`: Error if initialization fails (e.g., agent setup failure)

**Section sources**
- [app.go](file://internal/app/app.go#L25-L100)

## Configuration System

### Config Struct
The `Config` struct contains all configurable aspects of the application, including AI providers, models, and user preferences.

```go
type Config struct {
	Models       map[SelectedModelType]SelectedModel
	Providers    *csync.Map[string, ProviderConfig]
	MCP          MCPs
	LSP          LSPs
	Options      *Options
	Permissions  *Permissions
	Agents       map[string]Agent
	// ... internal fields
}
```

### Configuration Options
**SelectedModelType**
- `Large`: For complex reasoning tasks
- `Small`: For simple queries and cost efficiency

**ProviderConfig Fields**
- `ID`: Unique provider identifier
- `Name`: Display name
- `BaseURL`: API endpoint
- `Type`: Provider type (openai, anthropic, gemini, etc.)
- `APIKey`: Authentication credential
- `Disable`: Enable/disable flag
- `ExtraHeaders`: Additional HTTP headers
- `ExtraBody`: Additional request body fields
- `Models`: Available models from this provider

**Accessors and Mutators**
The configuration provides several accessor methods:
- `WorkingDir()`: Returns working directory
- `IsConfigured()`: Checks if any provider is configured
- `LargeModel()`, `SmallModel()`: Retrieve model configurations
- `GetProviderForModel()`: Get provider by model type
- `SetCompactMode()`: Update TUI compact mode setting
- `UpdatePreferredModel()`: Change preferred model configuration

**Configuration Persistence**
The `SetConfigField` method updates configuration values and persists them to disk using `sjson`. This ensures changes survive application restarts.

```mermaid
flowchart TD
A["SetConfigField(key, value)"] --> B["Read config file"]
B --> C["Update JSON with sjson.Set"]
C --> D["Write updated config to disk"]
D --> E["Return error if write fails"]
```

**Diagram sources**
- [config.go](file://internal/config/config.go#L300-L320)

**Section sources**
- [config.go](file://internal/config/config.go#L100-L500)

## Session Management

### Session Service Interface
The `Service` interface defines operations for managing sessions:

```go
type Service interface {
	pubsub.Suscriber[Session]
	Create(ctx context.Context, title string) (Session, error)
	CreateTitleSession(ctx context.Context, parentSessionID string) (Session, error)
	CreateTaskSession(ctx context.Context, toolCallID, parentSessionID, title string) (Session, error)
	Get(ctx context.Context, id string) (Session, error)
	List(ctx context.Context) ([]Session, error)
	Save(ctx context.Context, session Session) (Session, error)
	Delete(ctx context.Context, id string) error
}
```

### Session Creation Methods
**Create**: Creates a new top-level session with a title
**CreateTitleSession**: Creates a child session specifically for generating titles
**CreateTaskSession**: Creates a session tied to a specific tool call with parent relationship

### Implementation Details
The `service` struct implements the interface using a database querier and pubsub broker. All operations:
- Translate between domain `Session` and database models
- Publish events via the broker (Created, Updated, Deleted)
- Handle UUID generation for new sessions
- Manage null value conversions for optional fields

```mermaid
classDiagram
class SessionService {
+Create(ctx, title) Session, error
+CreateTitleSession(ctx, parentID) Session, error
+CreateTaskSession(ctx, toolCallID, parentID, title) Session, error
+Get(ctx, id) Session, error
+List(ctx) []Session, error
+Save(ctx, session) Session, error
+Delete(ctx, id) error
}
class service {
-Broker[Session]
-Querier
+fromDBItem(db.Session) Session
}
SessionService <|-- service : "implements"
service --> db.Querier : "uses"
service --> pubsub.Broker : "publishes events"
```

**Diagram sources**
- [session.go](file://internal/session/session.go#L30-L80)

**Section sources**
- [session.go](file://internal/session/session.go#L30-L150)

## Database Interface and Querier

### Querier Interface
The `Querier` interface (defined in `internal/db/querier.go`) provides type-safe database access methods generated by sqlc. It includes:
- `CreateSession(params)`: Insert new session
- `GetSessionByID(id)`: Retrieve session by ID
- `ListSessions()`: Get all sessions
- `UpdateSession(params)`: Update session fields
- `DeleteSession(id)`: Remove session
- Corresponding methods for messages and files tables

### Generated SQL Bindings
The system uses sqlc to generate Go code from SQL queries in `internal/db/sql/`. This ensures:
- Type safety for database operations
- Compile-time query validation
- Automatic struct mapping
- Performance optimization

### Database Schema
Key tables include:
- `sessions`: Stores session metadata and counters
- `messages`: Contains conversation messages with role and content
- `files`: Tracks file state and changes

Migration files in `internal/db/migrations/` show schema evolution with timestamps.

**Section sources**
- [querier.go](file://internal/db/querier.go#L1-L100)
- [models.go](file://internal/db/models.go#L1-L100)

## Agent Interface and Implementation

### Agent Service
The `agent.Service` interface (implemented in `internal/llm/agent/agent.go`) manages AI agent operations:

```go
type Service interface {
	Run(ctx context.Context, sessionID, prompt string) (<-chan Result, error)
	Cancel(sessionID string)
	CancelAll()
	Subscribe(ctx context.Context) <-chan Event
	UpdateModel() error
}
```

### Coder Agent Initialization
The `InitCoderAgent` method in `App` creates the primary agent:

```go
func (app *App) InitCoderAgent() error
```

**Dependencies Injected**
- Permissions service
- Session and message services
- File history service
- LSP clients map
- Global context

### Agent Execution Flow
```mermaid
sequenceDiagram
participant App
participant Agent
participant LSP
participant DB
App->>Agent : Run(ctx, sessionID, prompt)
Agent->>DB : Load session context
Agent->>LSP : Initialize language servers
loop Process turns
Agent->>LLM : Send prompt with context
LLM-->>Agent : Response with tool calls
Agent->>Permissions : Check tool permissions
alt Permission granted
Agent->>Tool : Execute (bash, edit, etc.)
Tool-->>Agent : Result
Agent->>LLM : Send tool result
end
end
Agent-->>App : Completion event
```

**Diagram sources**
- [agent.go](file://internal/llm/agent/agent.go#L1-L50)
- [app.go](file://internal/app/app.go#L200-L250)

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L1-L100)

## Concurrency and Event Handling

### Event Subsystem
The application uses a pubsub system to decouple components:

```go
func (app *App) setupEvents()
```

**Subscribed Event Streams**
- Sessions: Session lifecycle events
- Messages: New message events
- Permissions: Permission requests and grants
- History: File change events
- MCP: Model Context Protocol events
- LSP: Language server events

Events are funneled into a single `tea.Msg` channel for UI updates.

### Goroutine Management
The system uses several synchronization primitives:
- `sync.WaitGroup`: For tracking active goroutines
- `sync.RWMutex`: For protecting LSP clients map
- `context.Context`: For cancellation propagation
- `csync.Slice`: Thread-safe slice for watcher cancel functions

### Graceful Shutdown
The `Shutdown` method ensures clean termination:
1. Cancels all agent operations
2. Stops all watchers
3. Waits for LSP watchers to complete
4. Shuts down LSP clients with timeout
5. Calls registered cleanup functions

**Section sources**
- [app.go](file://internal/app/app.go#L300-L346)

## Extension Points and Plugin Interfaces

### MCP (Model Context Protocol)
The `MCPConfig` struct defines plugin server configurations:

```go
type MCPConfig struct {
	Command  string
	Env      map[string]string
	Args     []string
	Type     MCPType
	URL      string
	Disabled bool
	Timeout  int
	Headers  map[string]string
}
```

Supported types: `stdio`, `sse`, `http`

### LSP Integration
The `LSPConfig` enables language server integration:

```go
type LSPConfig struct {
	Disabled  bool
	Command   string
	Args      []string
	Env       map[string]string
	Options   any
	FileTypes []string
}
```

Servers are automatically started based on file type detection.

### Tool System
The agent system supports extensible tools defined in `internal/llm/tools/`:
- `bash`: Execute shell commands
- `edit`: Modify files
- `view`: Read files
- `grep`: Search codebase
- `sourcegraph`: Code search
- Custom tools can be added following the same pattern

**Section sources**
- [config.go](file://internal/config/config.go#L150-L250)

## Usage Examples

### Non-Interactive Mode
Execute a prompt from command line:

```go
app := &App{}
err := app.RunNonInteractive(ctx, "Refactor user authentication", false)
if err != nil {
    log.Fatal(err)
}
```

This creates a session, runs the agent, and streams output to stdout.

### Programmatic Agent Usage
```go
// Initialize app with config
app, err := New(ctx, dbConn, config)
if err != nil {
    return err
}

// Create session
session, err := app.Sessions.Create(ctx, "Database optimization")
if err != nil {
    return err
}

// Run agent
done, err := app.CoderAgent.Run(ctx, session.ID, "Optimize slow queries")
if err != nil {
    return err
}

// Handle results
result := <-done
if result.Error != nil {
    log.Printf("Agent failed: %v", result.Error)
} else {
    log.Printf("Completed: %s", result.Message.Content())
}
```

### Configuration Updates
```go
// Change to compact mode
err := config.SetCompactMode(true)

// Update model preference
newModel := SelectedModel{
    Model:    "gpt-4-turbo",
    Provider: "openai",
}
err = config.UpdatePreferredModel(SelectedModelTypeLarge, newModel)
```

**Section sources**
- [app.go](file://internal/app/app.go#L100-L200)
- [config.go](file://internal/config/config.go#L300-L350)
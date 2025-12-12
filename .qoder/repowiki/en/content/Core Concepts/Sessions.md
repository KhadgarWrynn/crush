# Sessions

<cite>
**Referenced Files in This Document**   
- [session.go](file://internal/session/session.go)
- [sessions.sql](file://internal/db/sql/sessions.sql)
- [sessions.sql.go](file://internal/db/sessions.sql.go)
- [app.go](file://internal/app/app.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Session Data Model](#session-data-model)
3. [Session Lifecycle Management](#session-lifecycle-management)
4. [Database Schema and Persistence](#database-schema-and-persistence)
5. [Service Interface and Implementation](#service-interface-and-implementation)
6. [Integration with Application Components](#integration-with-application-components)
7. [Pub/Sub Event System](#pubsub-event-system)
8. [Performance and Indexing](#performance-and-indexing)
9. [Error Handling and Recovery](#error-handling-and-recovery)
10. [Best Practices](#best-practices)

## Introduction
A Session in Crush represents a persistent conversation context that maintains message history, file versions, cost tracking, and metadata across interactions. Sessions serve as the primary organizational unit for user interactions with the LLM system, enabling continuity, traceability, and structured data management. This document details the implementation of the session system, including its data model, lifecycle management, persistence strategy using SQLite with SQLC-generated models, and integration with other components such as the TUI and message system.

**Section sources**
- [session.go](file://internal/session/session.go#L1-L20)

## Session Data Model

The Session entity encapsulates all relevant state for a conversation context. It includes identifiers, metadata, usage statistics, and relationships to other entities.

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

Key fields include:
- **ID**: Unique identifier for the session (UUID)
- **ParentSessionID**: Reference to parent session for hierarchical organization
- **Title**: Human-readable name for the session
- **MessageCount**: Total number of messages in the session
- **PromptTokens/CompletionTokens**: Token usage tracking for cost calculation
- **SummaryMessageID**: Reference to the message containing the session summary
- **Cost**: Monetary cost of the session based on token usage
- **CreatedAt/UpdatedAt**: Timestamps in Unix epoch format

The model supports hierarchical session organization through the ParentSessionID field, enabling features like task sessions and title generation sessions that are children of main sessions.

**Section sources**
- [session.go](file://internal/session/session.go#L10-L30)

## Session Lifecycle Management

Sessions follow a complete lifecycle from creation through persistence to deletion. The system provides multiple creation methods for different use cases.

### Session Creation
Three primary creation methods exist:

1. **Standard Session Creation**: `Create(ctx, title string)` generates a new session with a UUID
2. **Task Session Creation**: `CreateTaskSession(ctx, toolCallID, parentSessionID, title)` creates a session linked to a specific tool call
3. **Title Session Creation**: `CreateTitleSession(ctx, parentSessionID)` creates a dedicated session for generating titles

```go
func (s *service) Create(ctx context.Context, title string) (Session, error) {
	dbSession, err := s.q.CreateSession(ctx, db.CreateSessionParams{
		ID:    uuid.New().String(),
		Title: title,
	})
	if err != nil {
		return Session{}, err
	}
	session := s.fromDBItem(dbSession)
	s.Publish(pubsub.CreatedEvent, session)
	return session, nil
}
```

### Session Loading and Persistence
Sessions are loaded by ID using `Get(ctx, id string)` and persisted via `Save(ctx, session Session)`. The Save method updates all mutable fields including token counts, cost, and summary message reference.

### Session Deletion
The `Delete(ctx, id string)` method removes a session and publishes a deletion event. It first retrieves the session to ensure it exists before deletion.

**Section sources**
- [session.go](file://internal/session/session.go#L35-L150)

## Database Schema and Persistence

Sessions are stored in SQLite using SQLC-generated database access models. The schema is defined in SQL files and compiled into type-safe Go code.

### Database Schema
```sql
CREATE TABLE sessions (
    id TEXT PRIMARY KEY,
    parent_session_id TEXT,
    title TEXT NOT NULL,
    message_count INTEGER DEFAULT 0,
    prompt_tokens INTEGER DEFAULT 0,
    completion_tokens INTEGER DEFAULT 0,
    cost REAL DEFAULT 0.0,
    summary_message_id TEXT,
    created_at INTEGER NOT NULL,
    updated_at INTEGER NOT NULL,
    FOREIGN KEY (parent_session_id) REFERENCES sessions(id)
);
```

### Indexing Strategy
The system includes performance optimizations through indexing:
- Primary key index on `id`
- Query optimization for `ListSessions` which filters by `parent_session_id IS NULL`
- CreatedAt indexing for chronological ordering

### SQL Queries
The following SQL queries are defined and generated by SQLC:

```sql
-- name: CreateSession :one
INSERT INTO sessions (
    id, parent_session_id, title, message_count,
    prompt_tokens, completion_tokens, cost,
    summary_message_id, updated_at, created_at
) VALUES (
    ?, ?, ?, ?, ?, ?, ?, null,
    strftime('%s', 'now'), strftime('%s', 'now')
) RETURNING *;

-- name: ListSessions :many
SELECT * FROM sessions
WHERE parent_session_id is NULL
ORDER BY created_at DESC;
```

The `ListSessions` query specifically retrieves only top-level sessions (those without a parent), which serves as the main session list in the UI.

```mermaid
erDiagram
SESSIONS {
string id PK
string parent_session_id FK
string title
int message_count
int prompt_tokens
int completion_tokens
float cost
string summary_message_id
int created_at
int updated_at
}
MESSAGES {
string id PK
string session_id FK
string role
text content
int created_at
}
SESSIONS ||--o{ MESSAGES : contains
SESSIONS }o--|| SESSIONS : "parent-child"
```

**Diagram sources**
- [sessions.sql](file://internal/db/sql/sessions.sql#L1-L52)
- [messages.sql](file://internal/db/sql/messages.sql#L1-L20)

**Section sources**
- [sessions.sql](file://internal/db/sql/sessions.sql#L1-L52)
- [sessions.sql.go](file://internal/db/sessions.sql.go#L1-L50)

## Service Interface and Implementation

The session system follows a clean service interface pattern with dependency injection and pub/sub integration.

### Service Interface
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

### Implementation Details
The `service` struct implements the interface with:
- **Broker**: Pub/sub broker for event distribution
- **Querier**: SQLC-generated database interface

```go
type service struct {
	*pubsub.Broker[Session]
	q db.Querier
}
```

The `fromDBItem` method handles conversion between database models and domain models, properly handling nullable fields like `ParentSessionID` and `SummaryMessageID`.

### Service Initialization
```go
func NewService(q db.Querier) Service {
	broker := pubsub.NewBroker[Session]()
	return &service{
		broker,
		q,
	}
}
```

The service is initialized with a database querier and creates its own pub/sub broker, following the dependency injection pattern.

**Section sources**
- [session.go](file://internal/session/session.go#L1-L156)

## Integration with Application Components

Sessions are integrated throughout the application, particularly in the App struct which serves as the central coordination point.

### App-Level Integration
The App struct holds a reference to the session service and initializes it during startup:

```go
type App struct {
	Sessions    session.Service
	Messages    message.Service
	History     history.Service
	Permissions permission.Service
	CoderAgent  agent.Service
	// ... other fields
}
```

### Session Creation in Non-Interactive Mode
The `RunNonInteractive` method demonstrates session creation in action:

```go
sess, err := app.Sessions.Create(ctx, title)
if err != nil {
	return fmt.Errorf("failed to create session for non-interactive mode: %w", err)
}
```

This pattern shows how sessions are created as the foundation for any interaction, even in non-interactive CLI mode.

### Dependency Injection
The session service is injected into other components like the CoderAgent, enabling cross-component coordination:

```go
app.CoderAgent, err = agent.NewAgent(
	app.globalCtx,
	coderAgentCfg,
	app.Permissions,
	app.Sessions,
	app.Messages,
	app.History,
	app.LSPClients,
)
```

This allows the agent to create task sessions and update session metadata during execution.

```mermaid
sequenceDiagram
participant CLI as "CLI Command"
participant App as "App"
participant SessionService as "Session Service"
participant DB as "SQLite Database"
CLI->>App : RunNonInteractive(prompt)
App->>SessionService : Create(title)
SessionService->>DB : INSERT INTO sessions
DB-->>SessionService : Return session data
SessionService->>App : Return Session
App->>CoderAgent : Run(sessionID, prompt)
App->>TUI : Subscribe to events
```

**Diagram sources**
- [app.go](file://internal/app/app.go#L100-L150)
- [session.go](file://internal/session/session.go#L35-L50)

**Section sources**
- [app.go](file://internal/app/app.go#L1-L347)
- [session.go](file://internal/session/session.go#L1-L156)

## Pub/Sub Event System

The session system integrates with a publish-subscribe pattern for real-time updates across the application.

### Event Types
The system publishes three main event types:
- **CreatedEvent**: When a new session is created
- **UpdatedEvent**: When a session is modified
- **DeletedEvent**: When a session is removed

### Event Propagation
Events are published immediately after database operations:
```go
s.Publish(pubsub.CreatedEvent, session)
```

### TUI Integration
The TUI subscribes to session events to provide real-time updates:
```go
func (app *App) Subscribe(program *tea.Program) {
	// ... event loop
	program.Send(msg)
}
```

This enables the user interface to react instantly to session changes without polling, creating a responsive user experience.

**Section sources**
- [session.go](file://internal/session/session.go#L50-L60)
- [app.go](file://internal/app/app.go#L200-L250)

## Performance and Indexing

The session system includes several performance optimizations for handling large datasets.

### Query Optimization
The `ListSessions` query is optimized to:
- Filter only top-level sessions (`parent_session_id IS NULL`)
- Order by creation time for chronological display
- Use indexed fields for fast lookup

### Migration History
Database migrations show intentional performance improvements:
- `20250624000000_add_created_at_indexes.sql`: Added indexes on created_at columns
- This improves sorting and time-based queries

### Memory Considerations
For large sessions with extensive message history, the system:
- Only loads session metadata in the main list
- Loads message history on demand
- Uses streaming for message processing

These strategies prevent memory bloat when dealing with extensive conversation histories.

**Section sources**
- [sessions.sql](file://internal/db/sql/sessions.sql#L30-L40)
- [migrations/20250624000000_add_created_at_indexes.sql](file://internal/db/migrations/20250624000000_add_created_at_indexes.sql)

## Error Handling and Recovery

The session system implements robust error handling for various failure scenarios.

### Database Error Handling
All database operations include proper error propagation:
```go
dbSession, err := s.q.CreateSession(ctx, params)
if err != nil {
	return Session{}, err
}
```

### Transaction Safety
While SQLite handles atomicity, the system ensures:
- Operations are wrapped in context for cancellation
- Errors are returned immediately
- No partial updates occur

### Session Recovery
The system can recover from crashes by:
- Persisting session state after each significant change
- Using durable SQLite storage
- Rebuilding state from the database on startup

### Common Issues and Mitigations
- **Session Corruption**: Prevented by SQLite's ACID properties
- **Migration Compatibility**: Handled through structured migration files
- **Storage Optimization**: Achieved through proper indexing and query optimization

**Section sources**
- [session.go](file://internal/session/session.go#L40-L150)
- [db.go](file://internal/db/db.go#L1-L20)

## Best Practices

### Managing Session Data
- **Regular Cleanup**: Delete unused sessions to conserve space
- **Batch Operations**: When processing multiple sessions, use appropriate batching
- **Context Usage**: Always pass context for proper cancellation and timeout handling

### Performance Optimization
- **Indexing**: Ensure proper indexes exist for frequently queried fields
- **Query Specificity**: Only retrieve needed session data
- **Connection Pooling**: Leverage SQLite connection reuse

### Integration Patterns
- **Event-Driven Updates**: Subscribe to session events for real-time UI updates
- **Hierarchical Organization**: Use parent-child sessions for complex workflows
- **Cost Tracking**: Monitor token usage and costs through session metadata

### Development Considerations
- **Testing**: Use the service interface for easy mocking in tests
- **Extensibility**: Add new fields through database migrations
- **Monitoring**: Track session creation/deletion rates for usage analysis

These practices ensure efficient, reliable, and maintainable session management within the Crush application.

**Section sources**
- [session.go](file://internal/session/session.go#L1-L156)
- [app.go](file://internal/app/app.go#L1-L347)
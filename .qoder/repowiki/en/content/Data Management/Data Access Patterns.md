# Data Access Patterns

<cite>
**Referenced Files in This Document**   
- [connect.go](file://internal/db/connect.go)
- [db.go](file://internal/db/db.go)
- [embed.go](file://internal/db/embed.go)
- [models.go](file://internal/db/models.go)
- [querier.go](file://internal/db/querier.go)
- [sessions.sql.go](file://internal/db/sessions.sql.go)
- [messages.sql.go](file://internal/db/messages.sql.go)
- [files.sql.go](file://internal/db/files.sql.go)
- [session.go](file://internal/session/session.go)
- [message.go](file://internal/message/message.go)
- [sqlc.yaml](file://sqlc.yaml)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Database Connection Initialization](#database-connection-initialization)
3. [Dependency Injection of Database Access](#dependency-injection-of-database-access)
4. [Generated Querier Interface and SQLC Usage](#generated-querier-interface-and-sqlc-usage)
5. [Common Query Patterns](#common-query-patterns)
6. [Transaction Management](#transaction-management)
7. [Error Handling in Database Operations](#error-handling-in-database-operations)
8. [Lazy Initialization and Connection Pooling](#lazy-initialization-and-connection-pooling)
9. [Concurrency Considerations](#concurrency-considerations)
10. [Performance Optimization Techniques](#performance-optimization-techniques)
11. [Session and Message Package Integration](#session-and-message-package-integration)
12. [Conclusion](#conclusion)

## Introduction
This document details the data access patterns used in the Crush application, focusing on the integration of SQLC for type-safe database queries and dependency injection for decoupling database access from business logic. The system uses SQLite as its primary database, with schema migrations managed via Goose. Database connections are established through a centralized `Connect` function, and access is provided via a generated `Querier` interface that enables clean separation between persistence and domain logic. This architecture supports efficient, safe, and maintainable data operations across sessions, messages, and files.

## Database Connection Initialization

The Crush application initializes its database connection through the `Connect` function in `connect.go`, which takes a context and a data directory path as inputs. It constructs the database file path as `dataDir/crush.db` and opens a connection using the `sqlite3` driver. After establishing the connection, it verifies connectivity using `PingContext`. The function applies a series of SQLite pragmas to optimize performance and reliability, including enabling foreign key constraints, setting WAL (Write-Ahead Logging) mode, and tuning cache size. Migrations are then applied using the Goose library, with migration files embedded into the binary via Go’s `embed` package. This ensures the database schema is always up-to-date on startup.

```mermaid
flowchart TD
Start([Connect]) --> CheckDataDir["Validate dataDir"]
CheckDataDir --> |Empty| ReturnError["Return error"]
CheckDataDir --> |Valid| OpenDB["Open SQLite DB"]
OpenDB --> PingDB["Ping database"]
PingDB --> |Failed| CloseAndError["Close DB, return error"]
PingDB --> |Success| SetPragmas["Set performance pragmas"]
SetPragmas --> ConfigureGoose["Set Goose dialect and FS"]
ConfigureGoose --> RunMigrations["Apply migrations"]
RunMigrations --> |Failed| LogAndError["Log error, return"]
RunMigrations --> |Success| ReturnDB["Return *sql.DB"]
```

**Diagram sources**
- [connect.go](file://internal/db/connect.go#L16-L61)
- [embed.go](file://internal/db/embed.go#L5)

**Section sources**
- [connect.go](file://internal/db/connect.go#L16-L61)
- [embed.go](file://internal/db/embed.go#L5)

## Dependency Injection of Database Access

Database access is injected into application components through the `Querier` interface, which is implemented by the SQLC-generated `Queries` struct. Components such as `session.Service` and `message.Service` receive a `db.Querier` instance via their `NewService` constructors. This pattern promotes loose coupling, testability, and reusability. For example, the session service wraps the querier in a service struct that also includes a pubsub broker for event publishing. This allows business logic to remain independent of the underlying database implementation, enabling easy mocking in tests and flexible composition at runtime.

```mermaid
classDiagram
class Querier {
<<interface>>
+CreateSession(ctx, arg) Session, error
+GetSessionByID(ctx, id) Session, error
+ListSessions(ctx) []Session, error
+UpdateSession(ctx, arg) Session, error
+DeleteSession(ctx, id) error
+CreateMessage(ctx, arg) Message, error
+ListMessagesBySession(ctx, sessionID) []Message, error
+CreateFile(ctx, arg) File, error
}
class Queries {
-db DBTX
-tx *sql.Tx
+CreateSession(ctx, arg) Session, error
+GetSessionByID(ctx, id) Session, error
+ListSessions(ctx) []Session, error
+UpdateSession(ctx, arg) Session, error
+DeleteSession(ctx, id) error
+CreateMessage(ctx, arg) Message, error
+ListMessagesBySession(ctx, sessionID) []Message, error
+CreateFile(ctx, arg) File, error
}
class session.Service {
-Broker *pubsub.Broker[Session]
-q db.Querier
+Create(ctx, title) Session, error
+Get(ctx, id) Session, error
+List(ctx) []Session, error
+Save(ctx, session) Session, error
+Delete(ctx, id) error
}
class message.Service {
-Broker *pubsub.Broker[Message]
-q db.Querier
+Create(ctx, sessionID, params) Message, error
+Get(ctx, id) Message, error
+List(ctx, sessionID) []Message, error
+Update(ctx, message) error
+Delete(ctx, id) error
}
Querier <|-- Queries
session.Service --> Querier : "depends on"
message.Service --> Querier : "depends on"
```

**Diagram sources**
- [querier.go](file://internal/db/querier.go#L11-L34)
- [session.go](file://internal/session/session.go#L36-L39)
- [message.go](file://internal/message/message.go#L37-L41)

**Section sources**
- [session.go](file://internal/session/session.go#L36-L39)
- [message.go](file://internal/message/message.go#L37-L41)
- [app.go](file://internal/app/app.go#L56-L99)

## Generated Querier Interface and SQLC Usage

SQLC is used to generate type-safe database access code from SQL queries defined in the `internal/db/sql/` directory. The `sqlc.yaml` configuration specifies SQLite as the engine, with schema in `migrations/` and queries in `sql/`. SQLC generates Go structs for database models (e.g., `Session`, `Message`, `File`) and a `Queries` struct with methods corresponding to each SQL query. It also generates a `Querier` interface that includes all query methods, enabling dependency injection and mocking. The generated code includes JSON tags for serialization and prepared statement support for performance. This approach eliminates boilerplate, reduces SQL injection risks, and ensures compile-time verification of query correctness.

```mermaid
graph TD
SQLFiles[SQL Query Files] --> SQLC[sqlc generate]
SQLC --> Models[models.go: Structs]
SQLC --> DB[db.go: Queries struct]
SQLC --> Querier[querier.go: Querier interface]
Models --> App[Application Code]
DB --> App
Querier --> App
App --> Runtime[Execution]
```

**Diagram sources**
- [sqlc.yaml](file://sqlc.yaml#L1-L15)
- [models.go](file://internal/db/models.go#L1-L45)
- [querier.go](file://internal/db/querier.go#L1-L35)

**Section sources**
- [sqlc.yaml](file://sqlc.yaml#L1-L15)
- [models.go](file://internal/db/models.go#L1-L45)
- [querier.go](file://internal/db/querier.go#L1-L35)

## Common Query Patterns

The application implements several common data access patterns using the generated querier methods:

- **Loading Session History**: The `ListMessagesBySession` method retrieves all messages for a given session ID, ordered by creation time. This is used to reconstruct conversation history.
- **Storing Messages**: The `CreateMessage` method inserts a new message with role, content, model, and provider metadata. Message parts are serialized to JSON before storage.
- **Retrieving File Versions**: The `GetFileByPathAndSession` method fetches a file’s content and metadata for a specific session and path, supporting versioned file access.

These operations are encapsulated within service layers that handle data transformation and event publishing, ensuring consistent behavior across the application.

```mermaid
sequenceDiagram
participant UI as User Interface
participant MessageService as Message Service
participant Querier as Querier
participant DB as Database
UI->>MessageService : Create(sessionID, params)
MessageService->>MessageService : Serialize parts to JSON
MessageService->>Querier : CreateMessage(ctx, params)
Querier->>DB : INSERT INTO messages
DB-->>Querier : Return Message
Querier-->>MessageService : Message
MessageService->>MessageService : Publish CreatedEvent
MessageService-->>UI : Return Message
```

**Diagram sources**
- [messages.sql](file://internal/db/sql/messages.sql)
- [message.go](file://internal/message/message.go#L57-L84)
- [sessions.sql](file://internal/db/sql/sessions.sql)

**Section sources**
- [message.go](file://internal/message/message.go#L57-L84)
- [session.go](file://internal/session/session.go#L41-L52)

## Transaction Management

Transactions are managed through the `WithTx` method on the `Queries` struct, which returns a new `Queries` instance bound to a specific `*sql.Tx`. This allows multiple operations to be executed atomically within a single transaction. While the current service implementations do not explicitly use transactions, the generated code supports them, enabling future extension for operations that require atomicity across sessions, messages, and files. The `DBTX` interface abstracts both `*sql.DB` and `*sql.Tx`, allowing the same querier methods to work in both contexts.

```mermaid
flowchart TD
Begin["Begin Transaction (db.BeginTx)"] --> CreateQueries["Create Queries with Tx"]
CreateQueries --> Op1["Operation 1: CreateSession"]
Op1 --> Op2["Operation 2: CreateMessage"]
Op2 --> Op3["Operation 3: CreateFile"]
Op3 --> Commit["Commit Transaction"]
Commit --> Success["Success"]
Op1 -.-> Error["Error"] --> Rollback["Rollback Transaction"]
Op2 -.-> Error
Op3 -.-> Error
```

**Diagram sources**
- [db.go](file://internal/db/db.go#L253-L277)
- [db.go](file://internal/db/db.go#L13-L18)

**Section sources**
- [db.go](file://internal/db/db.go#L253-L277)

## Error Handling in Database Operations

Error handling is consistently implemented across database operations. The `Connect` function returns wrapped errors using `%w` to preserve the error chain, enabling detailed diagnostics. Query methods return errors directly, which are propagated up through service layers. Errors are logged using `slog` at appropriate levels (e.g., `slog.Error` for migration failures). The application does not currently implement retry logic for transient database errors, but the use of context allows for timeout and cancellation handling. Service methods typically return errors without additional wrapping, relying on the generated code and standard library for clarity.

**Section sources**
- [connect.go](file://internal/db/connect.go#L16-L61)
- [message.go](file://internal/message/message.go#L57-L84)
- [session.go](file://internal/session/session.go#L41-L52)

## Lazy Initialization and Connection Pooling

The database connection is initialized eagerly during application startup via the `setupApp` function, which calls `db.Connect`. However, the actual connection to the database is established lazily when the first query is executed, as per the `database/sql` package’s behavior. SQLite connections are pooled automatically by the `sql.DB` instance, with the pool size and behavior controlled by the driver. The pragmas set during connection (e.g., `cache_size = -8000`) optimize the SQLite in-memory cache, effectively serving as a form of connection-level performance tuning. No explicit lazy initialization pattern is used beyond Go’s standard database/sql practices.

**Section sources**
- [connect.go](file://internal/db/connect.go#L16-L61)
- [root.go](file://internal/cmd/root.go#L99-L137)

## Concurrency Considerations

Multiple components access the database concurrently through shared `*sql.DB` and `Querier` instances. The `sql.DB` connection pool safely handles concurrent access, ensuring thread-safe operations. Services like `session.Service` and `message.Service` are stateless with respect to the database, relying on the injected `Querier` for all data access. The pubsub broker within each service is thread-safe, allowing events to be published from multiple goroutines. No explicit locking is required at the service level, as all concurrency control is delegated to the database and Go’s runtime.

**Section sources**
- [session.go](file://internal/session/session.go#L36-L39)
- [message.go](file://internal/message/message.go#L32-L35)
- [connect.go](file://internal/db/connect.go#L16-L61)

## Performance Optimization Techniques

The application employs several performance optimizations:

- **Connection Pooling**: Automatic via `database/sql`.
- **Prepared Statements**: Enabled in `sqlc.yaml` with `emit_prepared_queries: true`, reducing parsing overhead.
- **SQLite Pragmas**: WAL mode improves concurrency; increased cache size reduces disk I/O.
- **Indexing**: Migrations include index creation (e.g., `add_created_at_indexes.sql`) to speed up queries on timestamp fields.
- **Batching**: Not currently implemented, but the architecture supports it via transactional queries.

These optimizations ensure efficient data access even with frequent read/write operations.

**Section sources**
- [connect.go](file://internal/db/connect.go#L34-L48)
- [sqlc.yaml](file://sqlc.yaml#L12)
- [migrations/](file://internal/db/migrations/20250624000000_add_created_at_indexes.sql)

## Session and Message Package Integration

The `session` and `message` packages integrate tightly with the generated querier. The `session.Service` uses methods like `CreateSession`, `GetSessionByID`, and `ListSessions` to manage session lifecycle. Similarly, `message.Service` uses `CreateMessage`, `ListMessagesBySession`, and `UpdateMessage` for message persistence. Both services transform between database models and domain models (e.g., `db.Session` to `session.Session`), handling null values and JSON serialization. This separation ensures domain logic remains clean while leveraging SQLC’s type safety for data access.

```mermaid
sequenceDiagram
participant SessionUI as Session UI
participant SessionService as Session Service
participant Querier as Querier
participant DB as Database
SessionUI->>SessionService : Create(title)
SessionService->>Querier : CreateSession(ctx, params)
Querier->>DB : INSERT INTO sessions
DB-->>Querier : Return Session
Querier-->>SessionService : db.Session
SessionService->>SessionService : Convert to domain model
SessionService->>SessionService : Publish CreatedEvent
SessionService-->>SessionUI : Return Session
```

**Diagram sources**
- [session.go](file://internal/session/session.go#L41-L52)
- [sessions.sql.go](file://internal/db/sessions.sql.go)

**Section sources**
- [session.go](file://internal/session/session.go#L41-L52)
- [message.go](file://internal/message/message.go#L57-L84)

## Conclusion
Crush employs a robust and maintainable data access architecture using SQLC for type-safe queries and dependency injection for modular design. The `connect.go` file centralizes database initialization with performance tuning and migration handling. The generated `Querier` interface enables clean separation of concerns, allowing services to focus on business logic while ensuring safe and efficient database interactions. With support for transactions, proper error handling, and concurrency, the system is well-equipped for reliable operation. Future enhancements could include query batching and more sophisticated transaction management for complex operations.
# Database Schema

<cite>
**Referenced Files in This Document**   
- [sqlc.yaml](file://sqlc.yaml)
- [sessions.sql](file://internal/db/sql/sessions.sql)
- [messages.sql](file://internal/db/sql/messages.sql)
- [files.sql](file://internal/db/sql/files.sql)
- [models.go](file://internal/db/models.go)
- [querier.go](file://internal/db/querier.go)
- [20250424200609_initial.sql](file://internal/db/migrations/20250424200609_initial.sql)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Data Models](#core-data-models)
4. [Entity Relationships and Data Flow](#entity-relationships-and-data-flow)
5. [SQL Schema and Constraints](#sql-schema-and-constraints)
6. [Go Struct Mappings](#go-struct-mappings)
7. [SQLC Querier Interface](#sqlc-querier-interface)
8. [Common Query Patterns](#common-query-patterns)
9. [Schema Evolution and Migrations](#schema-evolution-and-migrations)
10. [Performance and Indexing](#performance-and-indexing)
11. [Data Integrity and Normalization](#data-integrity-and-normalization)

## Introduction
This document provides a comprehensive overview of the database schema used in the Crush application. It details the structure of core entities—sessions, messages, and files—including their relationships, constraints, and mappings to Go code. The schema is managed using SQLC for type-safe query generation and SQLite as the underlying database engine. This documentation serves as a reference for developers working on data persistence, querying, and schema evolution.

## Project Structure
The database-related components are organized under the `internal/db` directory, following a modular and maintainable structure:

- **migrations/**: Contains incremental SQL migration scripts that define schema evolution.
- **sql/**: Houses SQL query files used by SQLC to generate type-safe Go code.
- **models.go**: Auto-generated Go structs representing database tables.
- **querier.go**: Generated interface and methods for executing queries.
- **connect.go, db.go**: Database connection and initialization logic.
- **sqlc.yaml**: Configuration for SQLC code generation.

This separation ensures clear boundaries between schema definition, query logic, and application code.

**Section sources**
- [sqlc.yaml](file://sqlc.yaml#L1-L14)
- [internal/db](file://internal/db)

## Core Data Models

The core data model consists of three primary entities: `Session`, `Message`, and `File`. These represent conversational context, chat messages, and file artifacts respectively.

### Session Entity
Represents a user conversation session, potentially with hierarchical relationships via parent sessions.

**Key Fields:**
- `id`: Unique identifier (primary key)
- `parent_session_id`: Optional reference to parent session (self-referential)
- `title`: Human-readable session name
- `message_count`: Count of messages in session
- `prompt_tokens`, `completion_tokens`: Token usage metrics
- `cost`: Monetary cost of session
- `summary_message_id`: Reference to message summarizing session
- `created_at`, `updated_at`: Unix timestamps

### Message Entity
Represents individual messages within a session, supporting multi-part content.

**Key Fields:**
- `id`: Unique identifier (primary key)
- `session_id`: Foreign key to sessions table
- `role`: Role of message sender (e.g., "user", "assistant")
- `parts`: Serialized message content (likely JSON or structured text)
- `model`: LLM model used (nullable)
- `provider`: LLM provider (nullable)
- `created_at`, `updated_at`: Unix timestamps
- `finished_at`: Timestamp when message processing completed (nullable)

### File Entity
Represents files created or modified during a session, with versioning support.

**Key Fields:**
- `id`: Unique identifier (primary key)
- `session_id`: Foreign key to sessions table
- `path`: File system path
- `content`: File content
- `version`: Version number for the file at this path
- `created_at`, `updated_at`: Unix timestamps
- `is_new`: Flag indicating if file is newly created (used in one query)

**Section sources**
- [models.go](file://internal/db/models.go#L1-L44)
- [sessions.sql](file://internal/db/sql/sessions.sql#L1-L52)
- [messages.sql](file://internal/db/sql/messages.sql#L1-L43)
- [files.sql](file://internal/db/sql/files.sql#L1-L63)

## Entity Relationships and Data Flow

```mermaid
erDiagram
SESSION {
string id PK
string parent_session_id FK
string title
int64 message_count
int64 prompt_tokens
int64 completion_tokens
float64 cost
string summary_message_id FK
int64 created_at
int64 updated_at
}
MESSAGE {
string id PK
string session_id FK
string role
string parts
string model
string provider
int64 created_at
int64 updated_at
int64 finished_at
}
FILE {
string id PK
string session_id FK
string path
string content
int64 version
int64 created_at
int64 updated_at
boolean is_new
}
SESSION ||--o{ MESSAGE : contains
SESSION ||--o{ FILE : contains
SESSION }o--|| MESSAGE : summarized_by
```

**Diagram sources**
- [models.go](file://internal/db/models.go#L1-L44)
- [sessions.sql](file://internal/db/sql/sessions.sql#L1-L52)
- [messages.sql](file://internal/db/sql/messages.sql#L1-L43)
- [files.sql](file://internal/db/sql/files.sql#L1-L63)

## SQL Schema and Constraints

The actual schema is defined in migration files, with the initial schema in `20250424200609_initial.sql`. Based on the queries and models, we can infer the following DDL:

```sql
CREATE TABLE sessions (
    id TEXT PRIMARY KEY,
    parent_session_id TEXT,
    title TEXT NOT NULL,
    message_count INTEGER NOT NULL DEFAULT 0,
    prompt_tokens INTEGER NOT NULL DEFAULT 0,
    completion_tokens INTEGER NOT NULL DEFAULT 0,
    cost REAL NOT NULL DEFAULT 0.0,
    summary_message_id TEXT,
    created_at INTEGER NOT NULL,
    updated_at INTEGER NOT NULL,
    FOREIGN KEY (parent_session_id) REFERENCES sessions(id),
    FOREIGN KEY (summary_message_id) REFERENCES messages(id)
);

CREATE TABLE messages (
    id TEXT PRIMARY KEY,
    session_id TEXT NOT NULL,
    role TEXT NOT NULL,
    parts TEXT NOT NULL,
    model TEXT,
    provider TEXT,
    created_at INTEGER NOT NULL,
    updated_at INTEGER NOT NULL,
    finished_at INTEGER,
    FOREIGN KEY (session_id) REFERENCES sessions(id) ON DELETE CASCADE
);

CREATE TABLE files (
    id TEXT PRIMARY KEY,
    session_id TEXT NOT NULL,
    path TEXT NOT NULL,
    content TEXT NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,
    created_at INTEGER NOT NULL,
    updated_at INTEGER NOT NULL,
    is_new BOOLEAN DEFAULT FALSE,
    FOREIGN KEY (session_id) REFERENCES sessions(id) ON DELETE CASCADE
);
```

Key constraints:
- All tables use `TEXT` for IDs (UUIDs likely)
- Unix timestamps (`INTEGER`) for time tracking
- Foreign key constraints with cascading deletes for messages and files
- Self-referential foreign key in sessions for parent-child hierarchy
- Referential integrity between session and its summary message

**Section sources**
- [20250424200609_initial.sql](file://internal/db/migrations/20250424200609_initial.sql)
- [sessions.sql](file://internal/db/sql/sessions.sql)
- [messages.sql](file://internal/db/sql/messages.sql)
- [files.sql](file://internal/db/sql/files.sql)

## Go Struct Mappings

The `models.go` file contains Go structs auto-generated by SQLC that map directly to database tables.

### Session Struct
```go
type Session struct {
    ID               string         `json:"id"`
    ParentSessionID  sql.NullString `json:"parent_session_id"`
    Title            string         `json:"title"`
    MessageCount     int64          `json:"message_count"`
    PromptTokens     int64          `json:"prompt_tokens"`
    CompletionTokens int64          `json:"completion_tokens"`
    Cost             float64        `json:"cost"`
    UpdatedAt        int64          `json:"updated_at"`
    CreatedAt        int64          `json:"created_at"`
    SummaryMessageID sql.NullString `json:"summary_message_id"`
}
```

### Message Struct
```go
type Message struct {
    ID         string         `json:"id"`
    SessionID  string         `json:"session_id"`
    Role       string         `json:"role"`
    Parts      string         `json:"parts"`
    Model      sql.NullString `json:"model"`
    CreatedAt  int64          `json:"created_at"`
    UpdatedAt  int64          `json:"updated_at"`
    FinishedAt sql.NullInt64  `json:"finished_at"`
    Provider   sql.NullString `json:"provider"`
}
```

### File Struct
```go
type File struct {
    ID        string `json:"id"`
    SessionID string `json:"session_id"`
    Path      string `json:"path"`
    Content   string `json:"content"`
    Version   int64  `json:"version"`
    CreatedAt int64  `json:"created_at"`
    UpdatedAt int64  `json:"updated_at"`
}
```

All fields have JSON tags for serialization, and nullable database fields use `sql.NullString` or `sql.NullInt64`.

**Section sources**
- [models.go](file://internal/db/models.go#L1-L44)

## SQLC Querier Interface

SQLC generates a `Querier` interface in `querier.go` that defines all available database operations. The implementation is in the generated files (`sessions.sql.go`, etc.).

### Generated Methods
- **Sessions:**
  - `CreateSession(ctx, arg) (Session, error)`
  - `GetSessionByID(ctx, id) (Session, error)`
  - `ListSessions(ctx) ([]Session, error)`
  - `UpdateSession(ctx, arg) (Session, error)`
  - `DeleteSession(ctx, id) error`

- **Messages:**
  - `GetMessage(ctx, id) (Message, error)`
  - `ListMessagesBySession(ctx, sessionID) ([]Message, error)`
  - `CreateMessage(ctx, arg) (Message, error)`
  - `UpdateMessage(ctx, arg) error`
  - `DeleteMessage(ctx, id) error`
  - `DeleteSessionMessages(ctx, sessionID) error`

- **Files:**
  - `GetFile(ctx, id) (File, error)`
  - `GetFileByPathAndSession(ctx, arg) (File, error)`
  - `ListFilesBySession(ctx, sessionID) ([]File, error)`
  - `ListFilesByPath(ctx, path) ([]File, error)`
  - `CreateFile(ctx, arg) (File, error)`
  - `DeleteFile(ctx, id) error`
  - `DeleteSessionFiles(ctx, sessionID) error`
  - `ListLatestSessionFiles(ctx, sessionID) ([]File, error)`
  - `ListNewFiles(ctx) ([]File, error)`

These methods provide type-safe access to all queries defined in the `.sql` files.

**Section sources**
- [querier.go](file://internal/db/querier.go)
- [sessions.sql](file://internal/db/sql/sessions.sql)
- [messages.sql](file://internal/db/sql/messages.sql)
- [files.sql](file://internal/db/sql/files.sql)

## Common Query Patterns

### Loading Session History with Messages
To load a session and its messages:
```go
session, err := q.GetSessionByID(ctx, sessionID)
if err != nil { /* handle */ }

messages, err := q.ListMessagesBySession(ctx, sessionID)
if err != nil { /* handle */ }
```

This pattern ensures chronological ordering of messages (ASC by `created_at`).

### Retrieving Latest File Versions
To get the most recent version of each file in a session:
```go
files, err := q.ListLatestSessionFiles(ctx, sessionID)
```

This uses a subquery to find the maximum version and creation time for each path.

### Creating New Entities
All inserts use parameterized queries with automatic timestamp generation:
```sql
INSERT INTO messages (
    id, session_id, role, parts, model, provider,
    created_at, updated_at
) VALUES (
    ?, ?, ?, ?, ?, ?, strftime('%s', 'now'), strftime('%s', 'now')
)
```

Timestamps are stored as Unix seconds, ensuring timezone-agnostic storage.

**Section sources**
- [sessions.sql](file://internal/db/sql/sessions.sql#L1-L52)
- [messages.sql](file://internal/db/sql/messages.sql#L1-L43)
- [files.sql](file://internal/db/sql/files.sql#L1-L63)

## Schema Evolution and Migrations

The schema evolves through migration files in `internal/db/migrations/`:

- `20250424200609_initial.sql`: Initial schema
- `20250515105448_add_summary_message_id.sql`: Adds `summary_message_id` to sessions
- `20250624000000_add_created_at_indexes.sql`: Adds indexes on `created_at`
- `20250627000000_add_provider_to_messages.sql`: Adds `provider` field to messages

Migrations are applied sequentially and should maintain backward compatibility. The use of SQLC ensures that query changes are reflected in the generated Go code, preventing runtime SQL errors.

**Section sources**
- [20250424200609_initial.sql](file://internal/db/migrations/20250424200609_initial.sql)
- [20250515105448_add_summary_message_id.sql](file://internal/db/migrations/20250515105448_add_summary_message_id.sql)
- [20250624000000_add_created_at_indexes.sql](file://internal/db/migrations/20250624000000_add_created_at_indexes.sql)
- [20250627000000_add_provider_to_messages.sql](file://internal/db/migrations/20250627000000_add_provider_to_messages.sql)

## Performance and Indexing

While the current queries suggest basic indexing, performance can be enhanced with strategic indexes:

### Recommended Indexes
```sql
-- For session listing by creation time
CREATE INDEX IF NOT EXISTS idx_sessions_created_at ON sessions(created_at DESC);

-- For efficient message retrieval by session
CREATE INDEX IF NOT EXISTS idx_messages_session_created ON messages(session_id, created_at);

-- For file lookups by path and session
CREATE INDEX IF NOT EXISTS idx_files_path_session ON files(path, session_id, version DESC, created_at DESC);

-- For foreign key lookups
CREATE INDEX IF NOT EXISTS idx_messages_session_id ON messages(session_id);
CREATE INDEX IF NOT EXISTS idx_files_session_id ON files(session_id);
```

The migration `20250624000000_add_created_at_indexes.sql` suggests that `created_at` indexing was added later for performance reasons.

Query patterns like `ListLatestSessionFiles` use subqueries which may benefit from covering indexes in high-load scenarios.

**Section sources**
- [20250624000000_add_created_at_indexes.sql](file://internal/db/migrations/20250624000000_add_created_at_indexes.sql)
- [files.sql](file://internal/db/sql/files.sql#L45-L55)

## Data Integrity and Normalization

The schema demonstrates good normalization practices:

- **Primary Keys**: All tables have single-column primary keys (IDs)
- **Foreign Keys**: Enforced relationships with cascading deletes
- **Atomic Values**: Each column contains scalar values
- **No Redundant Data**: Session-level token counts are stored rather than recalculated

However, some denormalization exists for performance:
- `message_count` in sessions avoids counting messages on each access
- `cost` is precomputed rather than derived from token usage

Data integrity is maintained through:
- Foreign key constraints
- NOT NULL constraints on critical fields
- Use of transactions for related operations (implied by application logic)

The `version` field in files enables optimistic concurrency control and change tracking.

**Section sources**
- [models.go](file://internal/db/models.go#L1-L44)
- [20250424200609_initial.sql](file://internal/db/migrations/20250424200609_initial.sql)
- [sessions.sql](file://internal/db/sql/sessions.sql)
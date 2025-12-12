# Data Management

<cite>
**Referenced Files in This Document**   
- [sqlc.yaml](file://sqlc.yaml)
- [internal/db/migrations/20250424200609_initial.sql](file://internal/db/migrations/20250424200609_initial.sql)
- [internal/db/migrations/20250515105448_add_summary_message_id.sql](file://internal/db/migrations/20250515105448_add_summary_message_id.sql)
- [internal/db/migrations/20250624000000_add_created_at_indexes.sql](file://internal/db/migrations/20250624000000_add_created_at_indexes.sql)
- [internal/db/migrations/20250627000000_add_provider_to_messages.sql](file://internal/db/migrations/20250627000000_add_provider_to_messages.sql)
- [internal/db/sql/sessions.sql](file://internal/db/sql/sessions.sql)
- [internal/db/sql/messages.sql](file://internal/db/sql/messages.sql)
- [internal/db/sql/files.sql](file://internal/db/sql/files.sql)
- [internal/db/models.go](file://internal/db/models.go)
- [internal/db/sessions.sql.go](file://internal/db/sessions.sql.go)
- [internal/db/messages.sql.go](file://internal/db/messages.sql.go)
- [internal/db/files.sql.go](file://internal/db/files.sql.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Database Schema Overview](#database-schema-overview)
3. [Sessions Table](#sessions-table)
4. [Messages Table](#messages-table)
5. [Files Table](#files-table)
6. [Migration System and SQLC Integration](#migration-system-and-sqlc-integration)
7. [Models and Generated Querier Methods](#models-and-generated-querier-methods)
8. [Index Optimization Strategies](#index-optimization-strategies)
9. [Data Lifecycle and Retention Policies](#data-lifecycle-and-retention-policies)
10. [File Versioning and Diffing](#file-versioning-and-diffing)
11. [Schema Diagrams](#schema-diagrams)
12. [Common Query Examples](#common-query-examples)
13. [Performance Considerations](#performance-considerations)
14. [Backup and Recovery Procedures](#backup-and-recovery-procedures)

## Introduction
This document provides comprehensive data model documentation for Crush's database schema. It details the structure, relationships, and operational logic of the core data tables: sessions, messages, and files. The system uses SQLite with Goose for migrations and SQLC for type-safe query generation in Go. This documentation explains how data is stored, accessed, and maintained across the application lifecycle.

## Database Schema Overview
The Crush database schema is designed to support session-based interactions with large language models (LLMs), tracking conversations, file modifications, and metadata across multiple contexts. The schema consists of three primary tables: `sessions`, `messages`, and `files`, all interconnected through foreign key relationships and optimized for efficient querying.

The schema uses Unix timestamps (in seconds) for `created_at` and `updated_at` fields, with automatic triggers to update the `updated_at` field on row modifications. All tables use `TEXT` primary keys (UUIDs), and cascading deletes ensure referential integrity when parent records are removed.

**Section sources**
- [internal/db/migrations/20250424200609_initial.sql](file://internal/db/migrations/20250424200609_initial.sql#L1-L98)

## Sessions Table
The `sessions` table stores top-level conversation contexts, each representing a distinct coding or reasoning session.

### Schema Definition
```sql
CREATE TABLE IF NOT EXISTS sessions (
    id TEXT PRIMARY KEY,
    parent_session_id TEXT,
    title TEXT NOT NULL,
    message_count INTEGER NOT NULL DEFAULT 0 CHECK (message_count >= 0),
    prompt_tokens  INTEGER NOT NULL DEFAULT 0 CHECK (prompt_tokens >= 0),
    completion_tokens  INTEGER NOT NULL DEFAULT 0 CHECK (completion_tokens >= 0),
    cost REAL NOT NULL DEFAULT 0.0 CHECK (cost >= 0.0),
    updated_at INTEGER NOT NULL,
    created_at INTEGER NOT NULL
);
```

### Key Fields
- **id**: Unique identifier for the session (UUID)
- **parent_session_id**: Reference to parent session for session branching
- **title**: Human-readable session name
- **message_count**: Auto-updated count of associated messages
- **prompt_tokens/completion_tokens**: Token usage tracking
- **cost**: Monetary cost of LLM interactions
- **created_at/updated_at**: Timestamps in Unix seconds

### Indexes
- Primary key index on `id`
- No additional indexes in initial schema (added later)

### Triggers
- `update_sessions_updated_at`: Automatically updates `updated_at` on modification
- `update_session_message_count_on_insert`: Increments `message_count` when new messages are added
- `update_session_message_count_on_delete`: Decrements `message_count` when messages are removed

### SQL Queries
The following queries are defined in `sessions.sql`:
- `CreateSession`: Inserts a new session with current timestamps
- `GetSessionByID`: Retrieves a session by ID
- `ListSessions`: Returns root sessions (no parent) ordered by creation time
- `UpdateSession`: Modifies session metadata and returns updated record
- `DeleteSession`: Removes a session (cascades to messages and files)

**Section sources**
- [internal/db/migrations/20250424200609_initial.sql](file://internal/db/migrations/20250424200609_initial.sql#L6-L30)
- [internal/db/sql/sessions.sql](file://internal/db/sql/sessions.sql#L1-L52)

## Messages Table
The `messages` table stores individual LLM interactions within sessions.

### Schema Definition
```sql
CREATE TABLE IF NOT EXISTS messages (
    id TEXT PRIMARY KEY,
    session_id TEXT NOT NULL,
    role TEXT NOT NULL,
    parts TEXT NOT NULL default '[]',
    model TEXT,
    created_at INTEGER NOT NULL,
    updated_at INTEGER NOT NULL,
    finished_at INTEGER,
    FOREIGN KEY (session_id) REFERENCES sessions (id) ON DELETE CASCADE
);
```

### Key Fields
- **session_id**: Foreign key to parent session
- **role**: Message role (e.g., "user", "assistant")
- **parts**: JSON array of message content parts
- **model**: LLM model used for generation
- **finished_at**: Timestamp when message processing completed

### Indexes
- `idx_messages_session_id`: Index on `session_id` for efficient session-based queries

### Triggers
- `update_messages_updated_at`: Updates `updated_at` on row modification
- Message count triggers in `sessions` table (see above)

### SQL Queries
Defined in `messages.sql`:
- `GetMessage`: Retrieve message by ID
- `ListMessagesBySession`: Get all messages in a session, ordered chronologically
- `CreateMessage`: Insert new message with current timestamps
- `UpdateMessage`: Modify message content and set `finished_at`
- `DeleteMessage`: Remove a single message
- `DeleteSessionMessages`: Bulk delete all messages for a session

**Section sources**
- [internal/db/migrations/20250424200609_initial.sql](file://internal/db/migrations/20250424200609_initial.sql#L60-L74)
- [internal/db/sql/messages.sql](file://internal/db/sql/messages.sql#L1-L42)

## Files Table
The `files` table manages file versions created or modified during sessions.

### Schema Definition
```sql
CREATE TABLE IF NOT EXISTS files (
    id TEXT PRIMARY KEY,
    session_id TEXT NOT NULL,
    path TEXT NOT NULL,
    content TEXT NOT NULL,
    version INTEGER NOT NULL DEFAULT 0,
    created_at INTEGER NOT NULL,
    updated_at INTEGER NOT NULL,
    FOREIGN KEY (session_id) REFERENCES sessions (id) ON DELETE CASCADE,
    UNIQUE(path, session_id, version)
);
```

### Key Fields
- **path**: File system path relative to project
- **content**: File content as text
- **version**: Version number within session (incremental)
- **created_at**: When this version was created

### Indexes
- `idx_files_session_id`: Index on `session_id`
- `idx_files_path`: Index on `path`

### Triggers
- `update_files_updated_at`: Updates `updated_at` on modification

### SQL Queries
Defined in `files.sql`:
- `GetFile`: Retrieve file by ID
- `GetFileByPathAndSession`: Get latest version of file in session
- `ListFilesBySession`: List all files in a session
- `ListFilesByPath`: Get all versions of a specific file
- `CreateFile`: Insert new file version
- `DeleteFile`: Remove a file
- `DeleteSessionFiles`: Bulk delete all files for a session
- `ListLatestSessionFiles`: Get latest version of each file in session
- `ListNewFiles`: Find newly created files (marked with `is_new`)

**Section sources**
- [internal/db/migrations/20250424200609_initial.sql](file://internal/db/migrations/20250424200609_initial.sql#L33-L57)
- [internal/db/sql/files.sql](file://internal/db/sql/files.sql#L1-L62)

## Migration System and SQLC Integration
Crush uses Goose for database migrations and SQLC for generating type-safe Go database access code.

### Goose Migrations
Migrations are stored in `internal/db/migrations/` with timestamp-prefixed filenames:
- `20250424200609_initial.sql`: Initial schema creation
- `20250515105448_add_summary_message_id.sql`: Adds `summary_message_id` to sessions
- `20250624000000_add_created_at_indexes.sql`: Adds indexes on `created_at` columns
- `20250627000000_add_provider_to_messages.sql`: Adds `provider` field to messages

Each migration uses Goose directives (`-- +goose Up` and `-- +goose Down`) to define forward and rollback operations.

### SQLC Configuration
The `sqlc.yaml` file configures SQLC code generation:

```yaml
version: "2"
sql:
  - engine: "sqlite"
    schema: "internal/db/migrations"
    queries: "internal/db/sql"
    gen:
      go:
        package: "db"
        out: "internal/db"
        emit_json_tags: true
        emit_prepared_queries: true
        emit_interface: true
        emit_exact_table_names: false
        emit_empty_slices: true
```

This configuration:
- Uses SQLite as the database engine
- Sources schema from migration files
- Sources queries from SQL files in `internal/db/sql/`
- Generates Go code in `internal/db/` with package name `db`
- Emits JSON tags for struct fields
- Generates an interface for the querier
- Ensures empty slices are returned instead of nil

**Section sources**
- [sqlc.yaml](file://sqlc.yaml#L1-L14)
- [internal/db/migrations/20250424200609_initial.sql](file://internal/db/migrations/20250424200609_initial.sql#L1-L98)

## Models and Generated Querier Methods
SQLC generates Go models and querier interfaces based on the SQL schema and queries.

### Generated Models
SQLC creates Go structs in `models.go` that map to database tables:
- `Session`: Corresponds to the `sessions` table
- `Message`: Corresponds to the `messages` table  
- `File`: Corresponds to the `files` table

These structs include JSON tags and have methods for database operations.

### Generated Querier
SQLC generates a `Querier` interface in `querier.go` that defines all database operations. Concrete implementations are generated in:
- `sessions.sql.go`: Contains `CreateSession`, `GetSessionByID`, etc.
- `messages.sql.go`: Contains `CreateMessage`, `ListMessagesBySession`, etc.
- `files.sql.go`: Contains `CreateFile`, `GetFileByPathAndSession`, etc.

The querier pattern provides type safety and compile-time verification of database queries.

**Section sources**
- [internal/db/models.go](file://internal/db/models.go)
- [internal/db/querier.go](file://internal/db/querier.go)
- [internal/db/sessions.sql.go](file://internal/db/sessions.sql.go)
- [internal/db/messages.sql.go](file://internal/db/messages.sql.go)
- [internal/db/files.sql.go](file://internal/db/files.sql.go)

## Index Optimization Strategies
The schema includes several index optimization strategies to improve query performance.

### Initial Indexes
Created in the initial migration:
- `idx_files_session_id` on `files.session_id`
- `idx_files_path` on `files.path`
- `idx_messages_session_id` on `messages.session_id`

### Additional Indexes
Added in migration `20250624000000_add_created_at_indexes.sql`:
```sql
CREATE INDEX IF NOT EXISTS idx_sessions_created_at ON sessions (created_at DESC);
CREATE INDEX IF NOT EXISTS idx_messages_created_at ON messages (created_at DESC);
CREATE INDEX IF NOT EXISTS idx_files_created_at ON files (created_at DESC);
```

These descending indexes optimize queries that retrieve recent records, such as:
- Listing sessions by recency
- Loading message history in chronological order
- Finding recently modified files

The descending order matches the common query pattern of retrieving the most recent items first.

**Section sources**
- [internal/db/migrations/20250424200609_initial.sql](file://internal/db/migrations/20250424200609_initial.sql#L45-L46)
- [internal/db/migrations/20250624000000_add_created_at_indexes.sql](file://internal/db/migrations/20250624000000_add_created_at_indexes.sql)

## Data Lifecycle and Retention Policies
Crush implements a data lifecycle management system through cascading deletes and application-level cleanup.

### Session Cleanup
When a session is deleted:
1. `DELETE FROM sessions WHERE id = ?` removes the session
2. Cascading foreign key constraints automatically delete:
   - All associated messages (via `ON DELETE CASCADE`)
   - All associated files (via `ON DELETE CASCADE`)

This ensures complete cleanup of session data.

### Retention Policies
The system maintains data as long as sessions exist. No automatic expiration is implemented, but users can:
- Manually delete sessions via `DeleteSession`
- Use `DeleteSessionMessages` to clear message history
- Use `DeleteSessionFiles` to remove file versions

The `ListSessions` query only returns root sessions (those without a `parent_session_id`), enabling efficient navigation of the session hierarchy.

**Section sources**
- [internal/db/migrations/20250424200609_initial.sql](file://internal/db/migrations/20250424200609_initial.sql#L33-L34)
- [internal/db/sql/sessions.sql](file://internal/db/sql/sessions.sql#L37-L41)
- [internal/db/sql/messages.sql](file://internal/db/sql/messages.sql#L37-L40)
- [internal/db/sql/files.sql](file://internal/db/sql/files.sql#L47-L50)

## File Versioning and Diffing
The files system implements version control through the `version` column and creation timestamps.

### Version Storage
Each file modification creates a new record with:
- Incremented `version` number
- New `created_at` timestamp
- Full file content (not just diffs)

This approach simplifies queries and ensures data integrity, trading storage efficiency for query simplicity.

### Retrieval Strategies
Different queries serve different use cases:
- `GetFileByPathAndSession`: Gets the latest version in a session
- `ListFilesByPath`: Retrieves all versions of a file, newest first
- `ListLatestSessionFiles`: Gets the most recent version of each file in a session

### Diffing Implementation
While the schema doesn't store diffs directly, the application can compute diffs between versions using the `diff` package. Given two file versions, the system can generate a textual or unified diff for display.

The `history/file.go` module likely contains logic for managing file version history and computing differences between versions.

**Section sources**
- [internal/db/sql/files.sql](file://internal/db/sql/files.sql#L1-L62)
- [internal/diff/diff.go](file://internal/diff/diff.go)

## Schema Diagrams
The following diagram illustrates the entity relationships in the Crush database schema.

```mermaid
erDiagram
SESSIONS {
string id PK
string parent_session_id FK
string title
integer message_count
integer prompt_tokens
integer completion_tokens
real cost
integer created_at
integer updated_at
string summary_message_id FK
}
MESSAGES {
string id PK
string session_id FK
string role
string parts
string model
string provider
integer created_at
integer updated_at
integer finished_at
}
FILES {
string id PK
string session_id FK
string path
string content
integer version
integer created_at
integer updated_at
}
SESSIONS ||--o{ MESSAGES : "contains"
SESSIONS ||--o{ FILES : "contains"
SESSIONS }o--|| MESSAGES : "summarized_by"
```

**Diagram sources**
- [internal/db/migrations/20250424200609_initial.sql](file://internal/db/migrations/20250424200609_initial.sql#L6-L30)
- [internal/db/migrations/20250424200609_initial.sql](file://internal/db/migrations/20250424200609_initial.sql#L60-L74)
- [internal/db/migrations/20250424200609_initial.sql](file://internal/db/migrations/20250424200609_initial.sql#L33-L57)
- [internal/db/migrations/20250515105448_add_summary_message_id.sql](file://internal/db/migrations/20250515105448_add_summary_message_id.sql)

## Common Query Examples
This section provides examples of frequently used database operations.

### Loading Session History
To load all messages in a session in chronological order:
```go
messages, err := q.ListMessagesBySession(ctx, sessionID)
// Generated from: SELECT * FROM messages WHERE session_id = ? ORDER BY created_at ASC
```

### Creating a New Message
To add a message to a session:
```go
message, err := q.CreateMessage(ctx, CreateMessageParams{
    ID:         messageID,
    SessionID:  sessionID,
    Role:       "user",
    Parts:      `[{"type": "text", "text": "Hello"}]`,
    Model:      "claude-3-sonnet",
})
// Generated from: INSERT INTO messages (...) VALUES (...)
```

### Getting Latest File Version
To retrieve the most recent version of a file in a session:
```go
file, err := q.GetFileByPathAndSession(ctx, GetFileByPathAndSessionParams{
    Path:      "main.go",
    SessionID: sessionID,
})
// Generated from: SELECT * FROM files WHERE path = ? AND session_id = ? ORDER BY version DESC, created_at DESC LIMIT 1
```

### Listing Active Sessions
To get all root sessions ordered by recency:
```go
sessions, err := q.ListSessions(ctx)
// Generated from: SELECT * FROM sessions WHERE parent_session_id is NULL ORDER BY created_at DESC
```

**Section sources**
- [internal/db/sql/sessions.sql](file://internal/db/sql/sessions.sql#L21-L25)
- [internal/db/sql/messages.sql](file://internal/db/sql/messages.sql#L10-L13)
- [internal/db/sql/files.sql](file://internal/db/sql/files.sql#L14-L18)

## Performance Considerations
The database schema and access patterns are designed with performance in mind, especially for large message databases.

### Indexing Strategy
The indexing approach prioritizes common query patterns:
- `created_at` indexes with DESC ordering for recent-first queries
- Foreign key indexes on `session_id` for efficient joins
- Path index on files for quick file lookups

### Query Optimization
SQLC-generated queries use prepared statements (`emit_prepared_queries: true`) for better performance and SQL injection protection.

### Large Message Database Considerations
For applications with extensive message histories:
- The `ListMessagesBySession` query orders by `created_at ASC` which benefits from the `idx_messages_created_at` index
- Message content is stored as JSON in the `parts` field, minimizing schema complexity
- Token and cost tracking at the session level avoids aggregation queries

### Potential Optimizations
Future performance improvements could include:
- Partitioning messages by session or date range
- Implementing soft deletes instead of hard deletes
- Adding full-text search indexes for message content

**Section sources**
- [internal/db/migrations/20250624000000_add_created_at_indexes.sql](file://internal/db/migrations/20250624000000_add_created_at_indexes.sql)
- [sqlc.yaml](file://sqlc.yaml#L10-L11)
- [internal/db/sql/messages.sql](file://internal/db/sql/messages.sql#L10-L13)

## Backup and Recovery Procedures
While not explicitly defined in the codebase, the SQLite-based design enables straightforward backup and recovery.

### Backup Strategy
Since Crush uses a single SQLite database file, backups can be performed by:
1. Copying the database file while the application is running (SQLite supports concurrent readers)
2. Using SQLite's backup API for consistent snapshots
3. Integrating with system-level backup tools

The database location is typically in the project's `.crush` directory or user configuration directory.

### Recovery Process
In case of corruption or data loss:
1. Restore the database file from backup
2. Verify integrity using `PRAGMA integrity_check`
3. Restart the application

### Migration Safety
The Goose migration system ensures schema changes are applied safely:
- Migrations are versioned and applied in order
- Each migration can be rolled back with its `Down` directive
- The system tracks applied migrations in a `goose_db_version` table

**Section sources**
- [internal/db/migrations/20250424200609_initial.sql](file://internal/db/migrations/20250424200609_initial.sql#L85-L98)
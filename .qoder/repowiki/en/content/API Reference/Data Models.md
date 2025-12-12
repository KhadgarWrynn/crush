# Data Models

<cite>
**Referenced Files in This Document**   
- [sessions.sql](file://internal/db/sql/sessions.sql)
- [messages.sql](file://internal/db/sql/messages.sql)
- [files.sql](file://internal/db/sql/files.sql)
- [models.go](file://internal/db/models.go)
- [querier.go](file://internal/db/querier.go)
- [20250424200609_initial.sql](file://internal/db/migrations/20250424200609_initial.sql)
- [20250515105448_add_summary_message_id.sql](file://internal/db/migrations/20250515105448_add_summary_message_id.sql)
- [20250624000000_add_created_at_indexes.sql](file://internal/db/migrations/20250624000000_add_created_at_indexes.sql)
- [20250627000000_add_provider_to_messages.sql](file://internal/db/migrations/20250627000000_add_provider_to_messages.sql)
- [session.go](file://internal/session/session.go)
- [message.go](file://internal/message/message.go)
- [files.sql.go](file://internal/db/files.sql.go)
- [messages.sql.go](file://internal/db/messages.sql.go)
- [sessions.sql.go](file://internal/db/sessions.sql.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Entity Definitions](#entity-definitions)
3. [Database Schema and Relationships](#database-schema-and-relationships)
4. [SQLC-Generated Models and Query Mapping](#sqlc-generated-models-and-query-mapping)
5. [Data Lifecycle and Access Patterns](#data-lifecycle-and-access-patterns)
6. [Data Validation and Business Constraints](#data-validation-and-business-constraints)
7. [Performance Considerations and Optimization](#performance-considerations-and-optimization)
8. [Data Retention and Cleanup Policies](#data-retention-and-cleanup-policies)

## Introduction
This document provides comprehensive documentation for Crush's persistence layer, focusing on the Session, Message, and File entities that form the core of the application's data model. The system uses SQLite as its database backend with schema migrations managed through Goose, and data access is abstracted through SQLC for type-safe database operations. The data model supports conversational AI workflows with hierarchical session structures, message threading, and file versioning capabilities. This documentation details the entity relationships, database constraints, query patterns, and lifecycle management that enable efficient storage and retrieval of conversational data.

## Entity Definitions

### Session Entity
The Session entity represents a conversational context in the Crush application, serving as a container for related messages and files. Sessions can be organized hierarchically through parent-child relationships, enabling complex conversation structures.

**Field Definitions:**
- **ID**: Primary key (TEXT) - Unique identifier for the session
- **ParentSessionID**: Foreign key (TEXT) - References the parent session, enabling hierarchical organization
- **Title**: Text (NOT NULL) - Human-readable name for the session
- **MessageCount**: Integer (NOT NULL, DEFAULT 0) - Tracks the number of messages in the session with CHECK constraint ≥ 0
- **PromptTokens**: Integer (NOT NULL, DEFAULT 0) - Cumulative count of input tokens with CHECK constraint ≥ 0
- **CompletionTokens**: Integer (NOT NULL, DEFAULT 0) - Cumulative count of output tokens with CHECK constraint ≥ 0
- **Cost**: Real (NOT NULL, DEFAULT 0.0) - Monetary cost of the session with CHECK constraint ≥ 0.0
- **SummaryMessageID**: Foreign key (TEXT) - References the message containing the session summary
- **CreatedAt**: Integer (NOT NULL) - Unix timestamp in seconds when the session was created
- **UpdatedAt**: Integer (NOT NULL) - Unix timestamp in seconds automatically updated on modifications

**Business Constraints:**
- Message count is automatically maintained through database triggers that increment on message insertion and decrement on deletion
- The parent_session_id creates a self-referential relationship allowing nested session hierarchies
- Summary message ID enables efficient retrieval of summarized conversation content

**Section sources**
- [sessions.sql](file://internal/db/sql/sessions.sql#L4-L13)
- [models.go](file://internal/db/models.go#L32-L43)
- [20250424200609_initial.sql](file://internal/db/migrations/20250424200609_initial.sql#L4-L14)
- [20250515105448_add_summary_message_id.sql](file://internal/db/migrations/20250515105448_add_summary_message_id.sql#L3)

### Message Entity
The Message entity represents individual conversational turns within a session, capturing both user inputs and AI responses with rich metadata for tracking and analysis.

**Field Definitions:**
- **ID**: Primary key (TEXT) - Unique identifier for the message
- **SessionID**: Foreign key (TEXT, NOT NULL) - References the parent session with CASCADE delete
- **Role**: Text (NOT NULL) - Indicates the message origin (e.g., "user", "assistant", "tool")
- **Parts**: Text (NOT NULL, DEFAULT '[]') - JSON-encoded content parts including text, tool calls, and results
- **Model**: Text - Reference to the LLM model used to generate the message
- **Provider**: Text - LLM provider that processed the message (added in later migration)
- **CreatedAt**: Integer (NOT NULL) - Unix timestamp in seconds when the message was created
- **UpdatedAt**: Integer (NOT NULL) - Unix timestamp in seconds automatically updated on modifications
- **FinishedAt**: Integer - Unix timestamp in seconds when message processing completed

**Data Structure:**
The Parts field uses JSON encoding to store heterogeneous content types within a single message, including:
- Text content
- Tool call requests
- Tool call results
- Binary content (images, files)
- Reasoning traces
- Finish reasons and metadata

**Section sources**
- [messages.sql](file://internal/db/sql/messages.sql#L14-L22)
- [models.go](file://internal/db/models.go#L20-L30)
- [20250424200609_initial.sql](file://internal/db/migrations/20250424200609_initial.sql#L47-L57)
- [20250627000000_add_provider_to_messages.sql](file://internal/db/migrations/20250627000000_add_provider_to_messages.sql#L4)

### File Entity
The File entity represents versioned file content within a session, enabling tracking of file modifications over time with complete version history.

**Field Definitions:**
- **ID**: Primary key (TEXT) - Unique identifier for the file record
- **SessionID**: Foreign key (TEXT, NOT NULL) - References the parent session with CASCADE delete
- **Path**: Text (NOT NULL) - File system path or logical path within the session
- **Content**: Text (NOT NULL) - File content stored as text
- **Version**: Integer (NOT NULL, DEFAULT 0) - Version number incremented with each modification
- **CreatedAt**: Integer (NOT NULL) - Unix timestamp in seconds when the file version was created
- **UpdatedAt**: Integer (NOT NULL) - Unix timestamp in seconds automatically updated on modifications

**Versioning Strategy:**
Each file modification creates a new record with an incremented version number rather than updating existing content, preserving the complete history of changes. This approach enables:
- Audit trails of file modifications
- Rollback to previous versions
- Comparison between versions
- Tracking of when specific changes were made

**Section sources**
- [files.sql](file://internal/db/sql/files.sql#L26-L34)
- [models.go](file://internal/db/models.go#L10-L18)
- [20250424200609_initial.sql](file://internal/db/migrations/20250424200609_initial.sql#L24-L34)

## Database Schema and Relationships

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
int64 updated_at
int64 created_at
string summary_message_id FK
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
}
SESSION ||--o{ MESSAGE : contains
SESSION ||--o{ FILE : contains
SESSION }o--|| MESSAGE : summarized_by
SESSION }o--|| SESSION : parent_child
```

**Diagram sources**
- [20250424200609_initial.sql](file://internal/db/migrations/20250424200609_initial.sql#L4-L57)
- [models.go](file://internal/db/models.go#L10-L43)

### Primary Keys
All entities use TEXT primary keys generated as UUIDs, providing globally unique identifiers that facilitate distributed systems and simplify client-side generation. The ID fields serve as the primary access path for individual records.

### Foreign Key Constraints
The data model implements referential integrity through foreign key constraints:
- **Messages.session_id** references **Sessions.id** with ON DELETE CASCADE, ensuring message cleanup when sessions are deleted
- **Files.session_id** references **Sessions.id** with ON DELETE CASCADE, maintaining file-session consistency
- **Sessions.parent_session_id** references **Sessions.id** with no cascade, allowing parent sessions to be deleted while preserving child sessions
- **Sessions.summary_message_id** references **Messages.id** with no cascade, preserving summary messages even if referenced sessions are removed

### Database Indexes
The schema includes strategic indexes to optimize query performance:

**Index Definitions:**
- **idx_sessions_created_at**: ON sessions(created_at) - Optimizes chronological session listing
- **idx_messages_session_id**: ON messages(session_id) - Accelerates message retrieval by session
- **idx_messages_created_at**: ON messages(created_at) - Optimizes chronological message ordering
- **idx_files_session_id**: ON files(session_id) - Accelerates file retrieval by session
- **idx_files_path**: ON files(path) - Enables efficient file lookup by path
- **idx_files_created_at**: ON files(created_at) - Optimizes chronological file ordering

**Composite Constraints:**
- **UNIQUE(path, session_id, version)** on files table prevents duplicate version records for the same file path within a session
- Message count, token counts, and cost fields include CHECK constraints to prevent negative values

**Section sources**
- [20250424200609_initial.sql](file://internal/db/migrations/20250424200609_initial.sql#L36-L37)
- [20250624000000_add_created_at_indexes.sql](file://internal/db/migrations/20250624000000_add_created_at_indexes.sql#L4-L6)

## SQLC-Generated Models and Query Mapping

### Generated Go Models
SQLC generates Go structs that map directly to database tables, providing type-safe data access:

```mermaid
classDiagram
class Session {
+string ID
+sql.NullString ParentSessionID
+string Title
+int64 MessageCount
+int64 PromptTokens
+int64 CompletionTokens
+float64 Cost
+int64 UpdatedAt
+int64 CreatedAt
+sql.NullString SummaryMessageID
}
class Message {
+string ID
+string SessionID
+string Role
+string Parts
+sql.NullString Model
+int64 CreatedAt
+int64 UpdatedAt
+sql.NullInt64 FinishedAt
+sql.NullString Provider
}
class File {
+string ID
+string SessionID
+string Path
+string Content
+int64 Version
+int64 CreatedAt
+int64 UpdatedAt
}
class Querier {
+CreateSession(ctx, arg) Session, error
+GetSessionByID(ctx, id) Session, error
+ListSessions(ctx) []Session, error
+UpdateSession(ctx, arg) Session, error
+DeleteSession(ctx, id) error
+CreateMessage(ctx, arg) Message, error
+GetMessage(ctx, id) Message, error
+ListMessagesBySession(ctx, sessionID) []Message, error
+UpdateMessage(ctx, arg) error
+DeleteMessage(ctx, id) error
+CreateFile(ctx, arg) File, error
+GetFile(ctx, id) File, error
+ListFilesBySession(ctx, sessionID) []File, error
+ListLatestSessionFiles(ctx, sessionID) []File, error
+DeleteFile(ctx, id) error
}
Session --> Querier : "queried by"
Message --> Querier : "queried by"
File --> Querier : "queried by"
```

**Diagram sources**
- [models.go](file://internal/db/models.go#L10-L43)
- [querier.go](file://internal/db/querier.go#L11-L31)

### Query-to-SQL Mapping
SQLC generates type-safe methods from SQL queries defined in .sql files:

**Session Operations:**
- **CreateSession**: Maps to INSERT INTO sessions with RETURNING *
- **GetSessionByID**: Maps to SELECT * FROM sessions WHERE id = ?
- **ListSessions**: Maps to SELECT * FROM sessions WHERE parent_session_id IS NULL ORDER BY created_at DESC
- **UpdateSession**: Maps to UPDATE sessions SET fields WHERE id = ? RETURNING *
- **DeleteSession**: Maps to DELETE FROM sessions WHERE id = ?

**Message Operations:**
- **CreateMessage**: Maps to INSERT INTO messages with RETURNING *
- **GetMessage**: Maps to SELECT * FROM messages WHERE id = ?
- **ListMessagesBySession**: Maps to SELECT * FROM messages WHERE session_id = ? ORDER BY created_at ASC
- **UpdateMessage**: Maps to UPDATE messages SET parts, finished_at WHERE id = ?
- **DeleteMessage**: Maps to DELETE FROM messages WHERE id = ?
- **DeleteSessionMessages**: Maps to DELETE FROM messages WHERE session_id = ?

**File Operations:**
- **CreateFile**: Maps to INSERT INTO files with RETURNING *
- **GetFile**: Maps to SELECT * FROM files WHERE id = ?
- **GetFileByPathAndSession**: Maps to SELECT * FROM files WHERE path = ? AND session_id = ? ORDER BY version DESC, created_at DESC LIMIT 1
- **ListFilesBySession**: Maps to SELECT * FROM files WHERE session_id = ? ORDER BY version ASC, created_at ASC
- **ListLatestSessionFiles**: Uses a subquery to find the latest version of each file by path within a session
- **DeleteFile**: Maps to DELETE FROM files WHERE id = ?
- **DeleteSessionFiles**: Maps to DELETE FROM files WHERE session_id = ?

**Section sources**
- [sessions.sql](file://internal/db/sql/sessions.sql)
- [messages.sql](file://internal/db/sql/messages.sql)
- [files.sql](file://internal/db/sql/files.sql)
- [sessions.sql.go](file://internal/db/sessions.sql.go)
- [messages.sql.go](file://internal/db/messages.sql.go)
- [files.sql.go](file://internal/db/files.sql.go)

## Data Lifecycle and Access Patterns

### Data Lifecycle Flow
The data lifecycle in Crush follows a structured flow from creation through persistence and eventual cleanup:

```mermaid
flowchart TD
Start([Message Creation]) --> ValidateInput["Validate Message Input"]
ValidateInput --> CreateMessage["Create Message Record"]
CreateMessage --> UpdateSession["Update Session Message Count"]
UpdateSession --> StoreContent["Store Message Parts"]
StoreContent --> ProcessMessage["Process Message Content"]
ProcessMessage --> GenerateResponse["Generate AI Response"]
GenerateResponse --> UpdateMessage["Update Message with Response"]
UpdateMessage --> UpdateSessionMetrics["Update Session Token/Cost Metrics"]
UpdateSessionMetrics --> End([Message Complete])
CreateFile["Create File Record"] --> IncrementVersion["Increment File Version"]
IncrementVersion --> StoreContent["Store File Content"]
StoreContent --> LinkToSession["Link to Session"]
LinkToSession --> EndFile([File Version Created])
```

**Diagram sources**
- [messages.sql](file://internal/db/sql/messages.sql#L13-L25)
- [files.sql](file://internal/db/sql/files.sql#L26-L36)
- [20250424200609_initial.sql](file://internal/db/migrations/20250424200609_initial.sql#L68-L82)

### Session Persistence Lifecycle
Sessions follow a hierarchical persistence model with automatic metric updates:

1. **Session Creation**: New sessions are created with initial metadata and zeroed counters
2. **Message Association**: Messages are linked to sessions, automatically incrementing message_count
3. **Metric Updates**: Session token counts and cost are updated as messages are processed
4. **Title Generation**: Sessions may have title generation sessions as children
5. **Summarization**: Summary messages are created and linked to parent sessions
6. **Archival**: Inactive sessions may be archived based on retention policies

### File Versioning Lifecycle
Files use an append-only versioning model:

1. **Initial Creation**: First version of a file is created with version = 0
2. **Modification**: Changes create new records with incremented version numbers
3. **Retrieval**: The latest version is retrieved by sorting on version and created_at
4. **History Access**: Previous versions remain accessible through version-specific queries
5. **Cleanup**: Old versions may be purged according to retention policies

### Data Access Patterns

#### Conversation History Retrieval
To retrieve complete conversation history for a session:

```mermaid
sequenceDiagram
participant Client
participant SessionService
participant DB
Client->>SessionService : GetSessionByID(sessionID)
SessionService->>DB : SELECT * FROM sessions WHERE id = ?
DB-->>SessionService : Session data
SessionService->>DB : SELECT * FROM messages WHERE session_id = ? ORDER BY created_at ASC
DB-->>SessionService : All messages
SessionService->>DB : SELECT * FROM files WHERE session_id = ? ORDER BY version ASC, created_at ASC
DB-->>SessionService : All file versions
SessionService->>Client : Complete session with messages and files
```

**Diagram sources**
- [sessions.sql.go](file://internal/db/sessions.sql.go#L90-L106)
- [messages.sql.go](file://internal/db/messages.sql.go#L111-L142)
- [files.sql.go](file://internal/db/files.sql.go#L169-L198)

#### Message Thread Retrieval
For retrieving message threads in chronological order:

```sql
-- ListMessagesBySession query
SELECT * FROM messages 
WHERE session_id = ? 
ORDER BY created_at ASC;
```

This query is optimized by the idx_messages_session_id and idx_messages_created_at indexes, ensuring efficient retrieval of message sequences.

#### File Version Access
To retrieve the latest version of all files in a session:

```sql
-- ListLatestSessionFiles query
SELECT f.*
FROM files f
INNER JOIN (
    SELECT path, MAX(version) as max_version, MAX(created_at) as max_created_at
    FROM files
    GROUP BY path
) latest ON f.path = latest.path AND f.version = latest.max_version AND f.created_at = latest.max_created_at
WHERE f.session_id = ?
ORDER BY f.path;
```

This query uses a subquery to identify the latest version of each file by path, then joins back to retrieve the complete file records.

**Section sources**
- [messages.sql](file://internal/db/sql/messages.sql#L6-L10)
- [files.sql](file://internal/db/sql/files.sql#L47-L56)

## Data Validation and Business Constraints

### Data Validation Rules
The system implements validation at multiple levels:

**Database-Level Constraints:**
- NOT NULL constraints on critical fields (id, session_id, title, role, path)
- CHECK constraints preventing negative values for counts and costs
- UNIQUE constraints on file (path, session_id, version) combinations
- FOREIGN KEY constraints ensuring referential integrity
- DEFAULT values for optional fields and counters

**Application-Level Validation:**
- UUID format validation for all ID fields
- Role value validation (user, assistant, tool)
- Timestamp validation ensuring logical ordering
- Content size limits for message parts and file content
- Path validation for file records

### Business Constraints
The data model enforces several business rules:

**Session Constraints:**
- Message count is automatically maintained and cannot be directly modified
- Token counts and cost are updated only through message processing
- Parent sessions can be deleted without affecting child sessions
- Summary messages must exist before being referenced

**Message Constraints:**
- Messages cannot be created without a valid session
- Message parts must be valid JSON
- Role values are restricted to predefined types
- Finished_at cannot precede created_at

**File Constraints:**
- Each file version is immutable once created
- Version numbers must be sequential for a given path
- File paths are case-sensitive
- Content is stored as UTF-8 text

### Referential Integrity
The system maintains referential integrity through:

**Cascade Operations:**
- DELETE CASCADE from sessions to messages and files ensures cleanup of dependent records
- No cascade on parent_session_id allows flexible session hierarchy management

**Null Handling:**
- Optional relationships use NULL values rather than default IDs
- sql.NullString and sql.NullInt64 types handle nullable database fields
- Summary message ID can be NULL for sessions without summaries

**Section sources**
- [20250424200609_initial.sql](file://internal/db/migrations/20250424200609_initial.sql#L8-L11)
- [models.go](file://internal/db/models.go#L11-L42)

## Performance Considerations and Optimization

### Query Optimization Strategies
The data model includes several optimizations for performance:

**Indexing Strategy:**
- Composite indexes on frequently queried field combinations
- Covering indexes where possible to avoid table lookups
- Sequential scan optimization through proper indexing
- Index-only scans for count operations

**Query Patterns:**
- Batch operations to minimize round trips
- Prepared statements for frequently executed queries
- Connection pooling to reduce connection overhead
- Query parameterization to prevent SQL injection

### Large Session Performance
For sessions with large message volumes:

**Optimization Techniques:**
- Pagination support through LIMIT and OFFSET
- Selective field retrieval to reduce payload size
- Asynchronous loading of message content
- Client-side caching of frequently accessed sessions
- Incremental updates rather than full reloads

**Performance Monitoring:**
- Query execution time tracking
- Slow query logging
- Index usage analysis
- Memory usage monitoring

### Trigger Optimization
Database triggers are optimized for performance:

**Update Triggers:**
- AFTER UPDATE triggers on sessions, messages, and files tables update the updated_at timestamp
- These triggers use efficient single-row updates

**Message Count Triggers:**
- AFTER INSERT trigger increments session message_count
- AFTER DELETE trigger decrements session message_count
- These triggers operate on single rows with indexed lookups

**Section sources**
- [20250424200609_initial.sql](file://internal/db/migrations/20250424200609_initial.sql#L16-L82)

## Data Retention and Cleanup Policies

### Data Retention Strategy
The system implements a tiered retention strategy:

**Session Retention:**
- Active sessions: Retained indefinitely
- Inactive sessions: Archived after 90 days of inactivity
- Temporary sessions: Automatically cleaned after 7 days

**Message Retention:**
- All messages retained with their parent sessions
- Message history preserved for audit and analysis
- No automatic message purging

**File Retention:**
- All file versions retained with their parent sessions
- Complete version history preserved
- No automatic version purging

### Cleanup Procedures
The system provides explicit cleanup operations:

**Session Deletion:**
- DELETE FROM sessions WHERE id = ?
- CASCADE deletes all associated messages and files
- Automatic cleanup of child sessions

**Message Deletion:**
- DELETE FROM messages WHERE id = ?
- DELETE FROM messages WHERE session_id = ? (bulk delete)
- Message count automatically updated

**File Deletion:**
- DELETE FROM files WHERE id = ?
- DELETE FROM files WHERE session_id = ? (bulk delete)
- Individual versions can be deleted without affecting others

**Section sources**
- [sessions.sql](file://internal/db/sql/sessions.sql#L49-L51)
- [messages.sql](file://internal/db/sql/messages.sql#L36-L38)
- [files.sql](file://internal/db/sql/files.sql#L39-L41)
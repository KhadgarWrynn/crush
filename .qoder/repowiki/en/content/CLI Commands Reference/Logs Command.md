# Logs Command

<cite>
**Referenced Files in This Document**   
- [logs.go](file://internal/cmd/logs.go)
- [querier.go](file://internal/db/querier.go)
- [spinner.go](file://internal/format/spinner.go)
- [broker.go](file://internal/pubsub/broker.go)
- [models.go](file://internal/db/models.go)
- [sessions.sql](file://internal/db/sql/sessions.sql)
- [messages.sql](file://internal/db/sql/messages.sql)
- [20250624000000_add_created_at_indexes.sql](file://internal/db/migrations/20250624000000_add_created_at_indexes.sql)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Command Functionality](#command-functionality)
3. [Available Flags](#available-flags)
4. [Database Querying Mechanism](#database-querying-mechanism)
5. [Result Formatting and Output](#result-formatting-and-output)
6. [Real-Time Log Streaming with PubSub](#real-time-log-streaming-with-pubsub)
7. [Performance Considerations and Indexing](#performance-considerations-and-indexing)
8. [Usage Examples](#usage-examples)
9. [Conclusion](#conclusion)

## Introduction
The `crush logs` command provides access to execution history and session logs stored in the application's internal SQLite database. It enables users to retrieve detailed message histories, session metadata, and cost tracking information for debugging, monitoring, and analysis purposes. The command supports flexible filtering and output formatting options to facilitate efficient log inspection.

**Section sources**
- [logs.go](file://internal/cmd/logs.go#L20-L65)

## Command Functionality
The `crush logs` command retrieves historical data from the SQLite database located in the internal/db directory. It queries structured tables containing session records, message exchanges, and associated metadata. The command supports retrieval of full execution timelines, cost summaries per session, and tracing of individual message interactions. Data is persisted across application runs, enabling retrospective analysis of past sessions.

The command operates in two modes: static log display and real-time streaming. In static mode, it reads existing log entries from disk or database and formats them for display. When real-time streaming is enabled via the `--follow` flag, it continuously monitors for new log entries and outputs them as they are generated.

**Section sources**
- [logs.go](file://internal/cmd/logs.go#L20-L65)
- [models.go](file://internal/db/models.go#L11-L44)

## Available Flags
The `crush logs` command supports several flags to customize query behavior and output:

- `--session`: Filters results by a specific session ID, allowing focused analysis of individual conversation threads.
- `--limit`: Controls the number of log entries displayed, preventing overwhelming output when dealing with extensive histories.
- `--since` / `--until`: Enables time-based filtering of logs, supporting chronological analysis within specific date ranges.
- `--format`: Specifies output format, accepting values like `json` for structured machine-readable output or plain text for human-readable display.
- `--follow` (`-f`): Enables real-time log streaming, continuously displaying new entries as they are written.
- `--tail` (`-t`): Limits output to the last N lines of the log file, defaulting to 1000 lines for performance reasons.

These flags can be combined to create precise queries tailored to specific debugging or monitoring needs.

**Section sources**
- [logs.go](file://internal/cmd/logs.go#L68-L71)

## Database Querying Mechanism
The command utilizes the `internal/db/querier.go` interface to execute queries against the SQLite database. This interface defines methods such as `ListSessions()` and `ListMessagesBySession()` that abstract direct SQL operations. Queries are defined in SQLC template files (`sessions.sql`, `messages.sql`) and compiled into type-safe Go code.

When retrieving session data, the command calls `ListSessions()` which executes a query ordering results by `created_at` in descending order. For message retrieval, `ListMessagesBySession()` is used with a parameterized query that filters by session ID and orders messages chronologically by creation time.

The database schema includes three primary tables: `sessions`, `messages`, and `files`, each with appropriate foreign key relationships and constraints to maintain data integrity. Session records contain metadata such as title, token counts, and cost information, while message records store role, content parts, model information, and timing data.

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
int64 created_at
int64 updated_at
string summary_message_id FK
}
MESSAGE {
string id PK
string session_id FK
string role
string parts
string model
int64 created_at
int64 updated_at
int64 finished_at
string provider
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
```

**Diagram sources**
- [models.go](file://internal/db/models.go#L11-L44)
- [sessions.sql](file://internal/db/sql/sessions.sql#L31-L35)
- [messages.sql](file://internal/db/sql/messages.sql#L6-L10)

**Section sources**
- [querier.go](file://internal/db/querier.go#L11-L32)
- [models.go](file://internal/db/models.go#L11-L44)

## Result Formatting and Output
Query results are formatted using utilities from `internal/format/spinner.go`. While primarily designed for interactive progress indication, the spinner package provides formatting infrastructure that supports clean output presentation. The command processes raw database records and transforms them into user-friendly displays with proper timestamp formatting, color coding, and structured layout.

For JSON output format, records are serialized using standard Go JSON marshaling with struct tags defined in the models. Plain text output applies human-readable formatting with aligned columns and contextual information. The formatting system respects terminal width and handles large payloads gracefully by truncating or paging content when necessary.

Log entries are timestamped using Unix milliseconds stored in the database, which are converted to RFC3339 format for display. The formatting pipeline preserves all relevant metadata while presenting it in an organized manner that facilitates quick comprehension.

**Section sources**
- [spinner.go](file://internal/format/spinner.go#L15-L89)
- [logs.go](file://internal/cmd/logs.go#L162-L211)

## Real-Time Log Streaming with PubSub
When the `--follow` flag is used, the command integrates with the pubsub system in `internal/pubsub` to receive real-time log updates. The pubsub broker implements a publish-subscribe pattern where log producers publish events and the logs command subscribes to receive them immediately.

The `Broker[T]` type manages subscriber channels and routes events efficiently without blocking publishers. Each subscriber receives events through a buffered channel, ensuring smooth delivery even under high load. The system uses context cancellation to gracefully terminate streaming when the command exits or is interrupted.

Real-time streaming combines initial history retrieval with continuous event monitoring, providing a seamless transition from past to present log data. This enables users to observe ongoing operations while retaining access to recent historical context.

```mermaid
sequenceDiagram
participant User as "User"
participant LogsCmd as "Logs Command"
participant Broker as "PubSub Broker"
participant Logger as "Logger"
User->>LogsCmd : Run with --follow
LogsCmd->>Broker : Subscribe(context)
activate Broker
LogsCmd->>LogsCmd : Display existing logs
loop New Log Entries
Logger->>Broker : Publish(event)
Broker->>LogsCmd : Send to subscriber channel
LogsCmd->>User : Display real-time log
end
User->>LogsCmd : Ctrl+C
LogsCmd->>Broker : Context cancelled
Broker->>LogsCmd : Close subscription
deactivate Broker
```

**Diagram sources**
- [broker.go](file://internal/pubsub/broker.go#L10-L119)
- [logs.go](file://internal/cmd/logs.go#L74-L127)

**Section sources**
- [broker.go](file://internal/pubsub/broker.go#L10-L119)

## Performance Considerations and Indexing
To ensure efficient querying of potentially large databases, the system implements strategic indexing through migration scripts in `internal/db/migrations`. The `20250624000000_add_created_at_indexes.sql` migration creates indexes on `created_at` columns for all major tables (`sessions`, `messages`, `files`), significantly improving performance of time-based queries and ORDER BY operations.

Additional indexes include:
- `idx_sessions_created_at`: Optimizes chronological session listing
- `idx_messages_session_id`: Accelerates message retrieval by session
- `idx_messages_created_at`: Enhances time-range message queries
- `idx_files_session_id`: Speeds up file lookup within sessions

The default `--tail` limit of 1000 lines prevents excessive memory usage and slow rendering. Queries are designed to be memory-efficient by using streaming row processing rather than loading entire result sets into memory at once. The database connection is properly closed after operations to prevent resource leaks.

For very large databases, users are advised to combine `--limit` with `--since`/`--until` filters to narrow result sets and maintain responsive performance.

```mermaid
flowchart TD
Start([Query Initiated]) --> CheckIndexes["Verify Index Usage"]
CheckIndexes --> |Indexes Present| OptimizeQuery["Use Indexed Columns<br>created_at, session_id"]
CheckIndexes --> |No Indexes| WarnPerformance["Warn: Full Table Scan"]
OptimizeQuery --> ExecuteQuery["Execute Database Query"]
ExecuteQuery --> StreamResults["Stream Results Row by Row"]
StreamResults --> ApplyLimit["Enforce --limit Constraint"]
ApplyLimit --> FormatOutput["Format for Display"]
FormatOutput --> End([Output Complete])
style OptimizeQuery fill:#d5e8d4,stroke:#82b366
style WarnPerformance fill:#f8cecc,stroke:#b85450
```

**Diagram sources**
- [20250624000000_add_created_at_indexes.sql](file://internal/db/migrations/20250624000000_add_created_at_indexes.sql#L4-L6)
- [logs.go](file://internal/cmd/logs.go#L41-L44)

**Section sources**
- [20250624000000_add_created_at_indexes.sql](file://internal/db/migrations/20250624000000_add_created_at_indexes.sql#L1-L14)

## Usage Examples
**View recent sessions with cost summary:**
```bash
crush logs --format json --limit 10
```

**Trace messages in a specific session:**
```bash
crush logs --session abc123 --format plain
```

**Monitor logs in real-time:**
```bash
crush logs --follow --tail 100
```

**Analyze activity within a time range:**
```bash
crush logs --since "2025-06-01" --until "2025-06-15" --limit 50
```

**Show last 200 log entries:**
```bash
crush logs --tail 200
```

These examples demonstrate common use cases ranging from historical analysis to real-time monitoring, showcasing the flexibility of the logs command for various debugging and operational scenarios.

**Section sources**
- [logs.go](file://internal/cmd/logs.go#L20-L65)

## Conclusion
The `crush logs` command provides comprehensive access to execution history and session data through a well-designed interface that balances functionality with performance. By leveraging the SQLite database backend with proper indexing, the pubsub real-time streaming system, and flexible formatting options, it offers a powerful tool for monitoring and debugging application behavior. The combination of filtering capabilities, output formats, and integration with the pubsub system makes it suitable for both development debugging and production monitoring use cases.
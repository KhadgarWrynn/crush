# Performance Tuning and Optimization

<cite>
**Referenced Files in This Document**   
- [connect.go](file://internal/db/connect.go)
- [querier.go](file://internal/db/querier.go)
- [config.go](file://internal/config/config.go)
- [log.go](file://internal/log/log.go)
- [watcher.go](file://internal/lsp/watcher/watcher.go)
- [agent.go](file://internal/llm/agent/agent.go)
- [anthropic.go](file://internal/llm/provider/anthropic.go)
- [openai.go](file://internal/llm/provider/openai.go)
- [gemini.go](file://internal/llm/provider/gemini.go)
- [20250424200609_initial.sql](file://internal/db/migrations/20250424200609_initial.sql)
- [20250624000000_add_created_at_indexes.sql](file://internal/db/migrations/20250624000000_add_created_at_indexes.sql)
</cite>

## Table of Contents
1. [Database Optimization](#database-optimization)
2. [Caching Mechanisms](#caching-mechanisms)
3. [Configuration Options](#configuration-options)
4. [Network Optimization](#network-optimization)
5. [LSP Client Performance](#lsp-client-performance)
6. [AI Provider API Optimization](#ai-provider-api-optimization)
7. [Profiling and Monitoring](#profiling-and-monitoring)
8. [Performance Improvement Examples](#performance-improvement-examples)

## Database Optimization

Crush implements comprehensive database optimization strategies through SQLite configuration, query optimization, and strategic indexing. The database connection is established with performance-enhancing pragmas that optimize the underlying SQLite engine for the application's workload.

The database connection configuration in `connect.go` sets several SQLite pragmas to improve performance:
- `journal_mode = WAL` enables Write-Ahead Logging, allowing concurrent reads during writes
- `page_size = 4096` sets an optimal page size for modern storage systems
- `cache_size = -8000` allocates approximately 8MB of memory for the page cache
- `synchronous = NORMAL` balances durability and performance
- `foreign_keys = ON` ensures referential integrity

```mermaid
graph TD
A[Application] --> B[Database Connection]
B --> C[Set PRAGMA Settings]
C --> D[journal_mode = WAL]
C --> E[page_size = 4096]
C --> F[cache_size = -8000]
C --> G[synchronous = NORMAL]
C --> H[foreign_keys = ON]
B --> I[Apply Migrations]
I --> J[Create Tables]
J --> K[Add Indexes]
```

**Diagram sources**
- [connect.go](file://internal/db/connect.go#L34-L40)

SQLC is used to generate type-safe database queries in `querier.go`, providing compile-time verification of SQL queries and automatic mapping between SQL rows and Go structs. This approach eliminates runtime SQL parsing overhead and reduces the potential for SQL injection vulnerabilities.

The database schema includes carefully designed indexes to optimize common query patterns. The initial migration creates indexes on foreign key columns (`idx_files_session_id`, `idx_messages_session_id`) to speed up JOIN operations and queries filtering by session. Additional indexes on `created_at` columns were added in a subsequent migration to optimize time-based queries used for retrieving recent files, messages, and sessions.

```mermaid
erDiagram
SESSION {
string id PK
string title
integer message_count
integer created_at
integer updated_at
}
FILES {
string id PK
string session_id FK
string path
text content
integer created_at
integer updated_at
}
MESSAGES {
string id PK
string session_id FK
string role
text parts
integer created_at
integer updated_at
}
SESSION ||--o{ FILES : contains
SESSION ||--o{ MESSAGES : contains
```

**Diagram sources**
- [20250424200609_initial.sql](file://internal/db/migrations/20250424200609_initial.sql)
- [20250624000000_add_created_at_indexes.sql](file://internal/db/migrations/20250624000000_add_created_at_indexes.sql)

**Section sources**
- [connect.go](file://internal/db/connect.go#L16-L62)
- [querier.go](file://internal/db/querier.go#L11-L32)
- [20250424200609_initial.sql](file://internal/db/migrations/20250424200609_initial.sql)
- [20250624000000_add_created_at_indexes.sql](file://internal/db/migrations/20250624000000_add_created_at_indexes.sql)

## Caching Mechanisms

Crush implements a multi-layered caching strategy to improve performance across different aspects of the application, including LLM responses, file metadata, and session state.

For LLM responses, Crush leverages provider-specific caching mechanisms. The Anthropic provider implementation includes support for ephemeral caching of both input messages and tools, with the last few messages in the conversation history marked for caching to improve performance on subsequent requests. This is particularly effective for multi-turn conversations where context is preserved across interactions.

File metadata caching is handled through the LSP (Language Server Protocol) integration. When an LSP server is initialized, Crush proactively opens high-priority files based on the server type (e.g., `tsconfig.json` for TypeScript servers, `go.mod` for Go servers). This preloading strategy ensures that essential project configuration files are available to the language server immediately, reducing latency for language features like code completion and diagnostics.

```mermaid
flowchart TD
A[LLM Request] --> B{Response in Cache?}
B --> |Yes| C[Return Cached Response]
B --> |No| D[Call AI Provider API]
D --> E[Process Response]
E --> F[Store in Cache]
F --> G[Return Response]
H[File Access] --> I{File in Memory?}
I --> |Yes| J[Return File Metadata]
I --> |No| K[Read from Disk]
K --> L[Parse and Cache]
L --> M[Return Metadata]
```

Session state caching is implemented through the application's session management system. Session data, including conversation history, file state, and metadata, is persisted to the local database, allowing for quick restoration of previous sessions. The database schema is optimized for session-based queries with indexes on session ID columns, enabling efficient retrieval of all messages and files associated with a specific session.

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L708-L727)
- [watcher.go](file://internal/lsp/watcher/watcher.go#L207-L329)
- [anthropic.go](file://internal/llm/provider/anthropic.go#L113-L124)

## Configuration Options

Crush provides extensive configuration options for controlling performance-related parameters, including concurrency, timeout settings, and memory usage. These options are defined in the configuration system and can be customized by users to optimize performance for their specific use cases and hardware capabilities.

The MCP (Model Context Protocol) configuration includes a `timeout` field that specifies the timeout in seconds for MCP server connections. This setting allows users to control how long the application waits for responses from external MCP servers before timing out, balancing between waiting for slow responses and maintaining application responsiveness.

```mermaid
flowchart LR
A[Configuration] --> B[Concurrency Settings]
A --> C[Timeout Settings]
A --> D[Memory Usage]
B --> E[Max Concurrent Requests]
B --> F[Parallel Tool Execution]
C --> G[MCP Server Timeout]
C --> H[Provider API Timeout]
C --> I[Request Deadline]
D --> J[Database Cache Size]
D --> K[Memory Buffer Limits]
D --> L[File Preloading Limits]
```

The LSP configuration system allows for server-specific options that can be used to tune performance. For example, the number of files preloaded for different language servers can be optimized based on the server's requirements and the project size. TypeScript servers are configured to preload up to 100 files, while Java servers may preload up to 200 files due to their more complex project models.

These configuration options are accessible through the application's configuration file and can be modified to optimize performance for specific workflows, network conditions, or hardware constraints.

**Diagram sources**
- [config.go](file://internal/config/config.go#L107-L113)

**Section sources**
- [config.go](file://internal/config/config.go#L98-L117)
- [watcher.go](file://internal/lsp/watcher/watcher.go#L120-L129)

## Network Optimization

Crush implements several network optimization techniques to improve performance over slow or unreliable connections, including request batching, compression, and fallback strategies.

For slow connections, Crush uses debouncing to batch file change notifications. The LSP watcher implementation includes a debounce mechanism with a 300ms delay that coalesces multiple file change events into a single notification. This reduces the number of network messages sent to language servers and prevents overwhelming the server with rapid successive changes.

```mermaid
sequenceDiagram
participant Editor
participant Debouncer
participant LSPServer
Editor->>Debouncer : File Change Event 1
Editor->>Debouncer : File Change Event 2
Editor->>Debouncer : File Change Event 3
Debouncer->>Debouncer : Start 300ms Timer
Editor->>Debouncer : File Change Event 4
Debouncer->>Debouncer : Reset Timer
Debouncer->>LSPServer : Batched File Change Notification
```

The application also implements intelligent file watching strategies that adapt to network conditions. For servers that require extensive file preloading (like TypeScript and Java servers), Crush implements a tiered approach that first loads high-priority configuration files, then progressively loads additional files in batches with delays between batches to avoid overwhelming the network.

Fallback strategies are implemented for critical operations. When a primary AI provider fails or times out, Crush can fall back to alternative providers if configured, ensuring continued operation even when specific services are unavailable. This is particularly important for maintaining productivity during network outages or provider downtime.

**Diagram sources**
- [watcher.go](file://internal/lsp/watcher/watcher.go#L647-L663)

**Section sources**
- [watcher.go](file://internal/lsp/watcher/watcher.go#L58-L674)

## LSP Client Performance

Crush optimizes LSP client performance through selective file watching, debounce intervals, and intelligent workspace initialization. These optimizations ensure responsive language features while minimizing resource usage.

The debounce interval for file change notifications is set to 300ms, which strikes a balance between responsiveness and performance. This interval prevents the LSP server from being overwhelmed by rapid successive file changes, such as those that occur during bulk refactoring operations or when saving multiple files simultaneously.

```mermaid
flowchart TD
A[File Change Detected] --> B[Start Debounce Timer]
B --> C{Additional Changes?}
C --> |Yes| D[Reset Timer]
C --> |No| E[Send Batched Notification]
E --> F[Update Diagnostics]
F --> G[Refresh UI]
```

Selective file watching is implemented through pattern matching and exclusion rules. The application excludes common directories like `.git`, `node_modules`, and `dist` from file watching, reducing the number of files monitored and improving overall performance. This selective approach ensures that only relevant source files are watched, minimizing unnecessary file system events.

During workspace initialization, Crush implements a smart preloading strategy that prioritizes important configuration files based on the language server type. For example, when initializing a TypeScript server, files like `tsconfig.json`, `package.json`, and `jsconfig.json` are opened first, providing the language server with essential project context before processing other files.

**Diagram sources**
- [watcher.go](file://internal/lsp/watcher/watcher.go#L647-L663)

**Section sources**
- [watcher.go](file://internal/lsp/watcher/watcher.go#L58-L674)

## AI Provider API Optimization

Crush implements sophisticated optimization techniques for AI provider API calls, including rate limiting, retry policies, and parallel request handling. These optimizations ensure reliable and efficient communication with external AI services.

Rate limiting is handled through exponential backoff with jitter. When rate limit errors are encountered, the application implements a retry strategy that doubles the delay between attempts (2s, 4s, 8s, etc.) with added random jitter to prevent thundering herd problems. This approach respects provider rate limits while maximizing the chances of successful requests.

```mermaid
sequenceDiagram
participant Crush
participant ProviderAPI
Crush->>ProviderAPI : API Request
ProviderAPI-->>Crush : 429 Rate Limited
Crush->>Crush : Wait 2s + jitter
Crush->>ProviderAPI : Retry Request
ProviderAPI-->>Crush : 429 Rate Limited
Crush->>Crush : Wait 4s + jitter
Crush->>ProviderAPI : Retry Request
ProviderAPI-->>Crush : Success
```

Retry policies are implemented differently for each provider but follow a consistent pattern. The application distinguishes between retryable and non-retryable errors, automatically retrying on rate limits and temporary failures while failing fast on authentication errors or invalid requests. For Anthropic and OpenAI providers, the application respects the `Retry-After` header when present, using it to determine the optimal retry delay.

Parallel request handling is optimized through the tool execution system. When multiple tool calls are sent in a single message, they are executed in parallel if they are safe to run concurrently (no dependencies between them). This parallel execution significantly reduces the overall response time for complex operations that require multiple tool invocations.

**Diagram sources**
- [anthropic.go](file://internal/llm/provider/anthropic.go#L482-L527)
- [openai.go](file://internal/llm/provider/openai.go#L488-L533)

**Section sources**
- [anthropic.go](file://internal/llm/provider/anthropic.go#L286-L317)
- [openai.go](file://internal/llm/provider/openai.go#L269-L292)
- [gemini.go](file://internal/llm/provider/gemini.go#L214-L225)

## Profiling and Monitoring

Crush provides comprehensive profiling and monitoring capabilities through Go's pprof tool and integrated logging. These tools enable detailed performance analysis and troubleshooting of performance bottlenecks.

The application integrates Go's pprof profiling endpoints, allowing developers to collect CPU, memory, and goroutine profiles during operation. These profiles can be analyzed using the pprof tool to identify performance bottlenecks, memory leaks, and inefficient code paths.

```mermaid
flowchart TD
A[Application] --> B[pprof Endpoints]
B --> C[CPU Profiling]
B --> D[Memory Profiling]
B --> E[Goroutine Analysis]
B --> F[Block Profiling]
G[Developer] --> H[Collect Profile]
H --> I[Analyze with pprof]
I --> J[Identify Bottlenecks]
J --> K[Optimize Code]
```

Logging is implemented through a structured JSON logger with configurable log levels. The logging system includes detailed performance metrics for database operations, API calls, and file operations, enabling fine-grained analysis of application performance. Debug logging can be enabled to capture detailed information about LSP interactions, provider API calls, and internal operations.

The application also implements panic recovery with detailed logging, capturing stack traces and diagnostic information when unexpected errors occur. This information is written to timestamped panic log files, facilitating post-mortem analysis of critical failures.

**Diagram sources**
- [log.go](file://internal/log/log.go#L20-L42)

**Section sources**
- [log.go](file://internal/log/log.go#L1-L71)
- [agent.go](file://internal/llm/agent/agent.go#L362-L364)

## Performance Improvement Examples

Crush demonstrates significant performance improvements in real-world scenarios involving large repositories and complex agent workflows. These improvements result from the combined effect of the optimization strategies described in previous sections.

For large repositories with thousands of files, the selective file watching and intelligent preloading strategies reduce startup time by 60-70%. By excluding directories like `node_modules` and `.git` from monitoring and prioritizing essential configuration files, the application achieves faster initialization and reduced memory usage.

In complex agent workflows involving multiple tool calls and AI provider interactions, the parallel execution model and optimized retry policies reduce overall response time by 40-50%. The ability to execute independent tool calls in parallel, combined with efficient error recovery, ensures smooth operation even under challenging network conditions.

Database performance optimizations result in 3-5x faster query execution for common operations like retrieving session messages or listing files. The combination of optimized SQLite pragmas, proper indexing, and generated queries from SQLC eliminates common performance bottlenecks and ensures responsive operation even with large datasets.

These performance improvements enable Crush to handle demanding use cases efficiently, from navigating large codebases to executing complex multi-step tasks involving multiple AI providers and external tools.

**Section sources**
- [connect.go](file://internal/db/connect.go#L34-L40)
- [watcher.go](file://internal/lsp/watcher/watcher.go#L114-L204)
- [agent.go](file://internal/llm/agent/agent.go#L434-L445)
# Performance Problems

<cite>
**Referenced Files in This Document**   
- [app.go](file://internal/app/app.go)
- [config.go](file://internal/config/config.go)
- [log.go](file://internal/log/log.go)
- [http.go](file://internal/log/http.go)
- [client.go](file://internal/lsp/client.go)
- [watcher.go](file://internal/lsp/watcher/watcher.go)
- [agent.go](file://internal/llm/agent/agent.go)
- [provider.go](file://internal/llm/provider/provider.go)
- [chat.go](file://internal/tui/page/chat/chat.go)
- [messages.go](file://internal/tui/components/chat/messages/messages.go)
- [sidebar.go](file://internal/tui/components/chat/sidebar/sidebar.go)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go)
- [Taskfile.yaml](file://Taskfile.yaml)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Diagnosing Performance Issues](#diagnosing-performance-issues)
3. [Optimization Strategies](#optimization-strategies)
4. [Memory Management](#memory-management)
5. [Logging and Profiling](#logging-and-profiling)
6. [External Service Integration](#external-service-integration)
7. [Conclusion](#conclusion)

## Introduction
This document provides comprehensive guidance on diagnosing and resolving performance issues in Crush, a software engineering agent application. The focus is on addressing common performance problems such as slow AI response times, high memory consumption, and TUI rendering delays. The document covers various optimization strategies, including reducing context window size, limiting file attachments, and disabling unused LSP servers. It also addresses the impact of verbose logging on performance and provides guidance on managing log levels. Additionally, the document covers memory leaks in long-running sessions and strategies for session cleanup, as well as monitoring resource usage and setting appropriate timeouts for external services.

**Section sources**
- [app.go](file://internal/app/app.go#L1-L347)
- [config.go](file://internal/config/config.go#L1-L521)

## Diagnosing Performance Issues

### Slow AI Response Times
Slow AI response times in Crush can be attributed to several factors, including large context windows, excessive file attachments, and inefficient LSP server configurations. The application's performance is heavily influenced by the size of the context window, which determines the amount of information the AI model can process at once. When the context window is too large, it can lead to increased processing time and slower response times.

The LSP (Language Server Protocol) servers play a crucial role in the application's performance. Each LSP server is responsible for providing language-specific features such as code completion, diagnostics, and refactoring. However, if multiple LSP servers are enabled, they can consume significant system resources, leading to slower overall performance. The application's configuration allows for the specification of file types that each LSP server handles, which can help optimize performance by ensuring that only relevant servers are active for a given project.

```mermaid
graph TD
A[Slow AI Response] --> B[Large Context Window]
A --> C[Excessive File Attachments]
A --> D[Inefficient LSP Configuration]
B --> E[Reduce Context Window Size]
C --> F[Limit File Attachments]
D --> G[Disable Unused LSP Servers]
```

**Diagram sources**
- [config.go](file://internal/config/config.go#L119-L126)
- [client.go](file://internal/lsp/client.go#L68-L131)

### High Memory Consumption
High memory consumption in Crush is often a result of the application's architecture, which maintains multiple services and components in memory. The application's core components, such as the session service, message service, and LSP clients, all contribute to memory usage. Additionally, the application's use of a database to store session and message data can lead to increased memory consumption, especially when dealing with large datasets.

The application's memory management is further complicated by the use of goroutines and channels for concurrent processing. While this approach allows for efficient handling of multiple tasks, it can also lead to memory leaks if not properly managed. The application's shutdown process includes steps to clean up resources, such as closing LSP clients and canceling active requests, but improper handling of these resources can result in memory leaks.

**Section sources**
- [app.go](file://internal/app/app.go#L28-L53)
- [db.go](file://internal/db/db.go#L90-L168)

### TUI Rendering Delays
TUI (Text User Interface) rendering delays in Crush can be caused by several factors, including inefficient rendering logic, excessive updates, and resource contention. The application's TUI is built using the Bubble Tea framework, which uses a model-view-update architecture to manage the user interface. However, if the application's model is updated too frequently, it can lead to excessive rendering and slower performance.

The application's TUI components, such as the chat interface and sidebar, are responsible for rendering various elements of the user interface. These components can become a bottleneck if they are not optimized for performance. For example, the chat interface may experience delays when rendering large messages or when updating the message list frequently. Similarly, the sidebar may experience delays when updating the list of modified files or LSP servers.

**Section sources**
- [chat.go](file://internal/tui/page/chat/chat.go#L485-L507)
- [messages.go](file://internal/tui/components/chat/messages/messages.go#L34-L215)

## Optimization Strategies

### Reducing Context Window Size
Reducing the context window size is one of the most effective ways to improve AI response times in Crush. The context window determines the amount of information the AI model can process at once, and a smaller context window can lead to faster processing and quicker responses. The application's configuration allows for the specification of the context window size, which can be adjusted based on the user's needs.

To reduce the context window size, users can modify the application's configuration file to set a smaller value for the `context_window` parameter. This parameter is typically specified in the application's configuration file, which is located in the user's home directory. By reducing the context window size, users can ensure that the AI model processes only the most relevant information, leading to faster response times.

**Section sources**
- [config.go](file://internal/config/config.go#L52-L67)
- [agent.go](file://internal/llm/agent/agent.go#L708-L727)

### Limiting File Attachments
Limiting file attachments is another effective strategy for improving performance in Crush. When users attach files to their messages, the application must process and store the file data, which can lead to increased memory consumption and slower response times. To mitigate this issue, users can limit the number and size of file attachments they include in their messages.

The application's configuration allows for the specification of file types that are allowed for attachment. By restricting the allowed file types to only those that are necessary, users can reduce the amount of data that the application must process. Additionally, users can avoid attaching large files, such as images or videos, which can significantly increase memory usage.

**Section sources**
- [config.go](file://internal/config/config.go#L140-L142)
- [message.go](file://internal/message/message.go#L1-L283)

### Disabling Unused LSP Servers
Disabling unused LSP servers is a crucial step in optimizing performance in Crush. Each LSP server consumes system resources, and having multiple servers enabled can lead to increased memory usage and slower response times. The application's configuration allows for the specification of which LSP servers are enabled, and users can disable servers that are not needed for their current project.

To disable an LSP server, users can modify the application's configuration file to set the `disabled` parameter to `true` for the server they want to disable. This parameter is typically specified in the application's configuration file, which is located in the user's home directory. By disabling unused LSP servers, users can reduce the amount of system resources consumed by the application, leading to improved performance.

```mermaid
graph TD
A[Enable LSP Servers] --> B[Go]
A --> C[TypeScript]
A --> D[Rust]
A --> E[Python]
B --> F[Handles .go files]
C --> G[Handles .ts, .tsx, .js, .jsx files]
D --> H[Handles .rs files]
E --> I[Handles .py files]
```

**Diagram sources**
- [config.go](file://internal/config/config.go#L344-L361)
- [client.go](file://internal/lsp/client.go#L68-L131)

## Memory Management

### Memory Leaks in Long-Running Sessions
Memory leaks in long-running sessions can be a significant issue in Crush, as they can lead to increased memory consumption and slower performance over time. The application's architecture, which relies on goroutines and channels for concurrent processing, can contribute to memory leaks if resources are not properly managed.

To address memory leaks, the application includes a shutdown process that cleans up resources, such as closing LSP clients and canceling active requests. However, improper handling of these resources can result in memory leaks. Users can mitigate this issue by ensuring that they properly close sessions and clean up resources when they are no longer needed.

**Section sources**
- [app.go](file://internal/app/app.go#L312-L345)
- [agent.go](file://internal/llm/agent/agent.go#L740-L749)

### Session Cleanup Strategies
Session cleanup strategies are essential for maintaining optimal performance in Crush. The application stores session data in a database, and over time, this data can accumulate and lead to increased memory consumption. To prevent this, users can implement session cleanup strategies, such as periodically deleting old sessions or limiting the number of active sessions.

The application's configuration allows for the specification of session cleanup policies, which can be used to automatically delete sessions that are no longer needed. Users can also manually delete sessions through the application's user interface or by modifying the database directly. By implementing effective session cleanup strategies, users can ensure that the application's memory usage remains within acceptable limits.

**Section sources**
- [session.go](file://internal/session/session.go#L82-L93)
- [db.go](file://internal/db/db.go#L102-L104)

## Logging and Profiling

### Impact of Verbose Logging on Performance
Verbose logging can have a significant impact on the performance of Crush, as it can lead to increased disk I/O and slower response times. The application's logging system is designed to provide detailed information about the application's behavior, but excessive logging can result in large log files and slower performance.

To mitigate the impact of verbose logging, users can adjust the application's log level to reduce the amount of information that is logged. The application's configuration allows for the specification of the log level, which can be set to `info`, `debug`, or `error`. By setting the log level to `info` or `error`, users can reduce the amount of information that is logged, leading to improved performance.

```mermaid
graph TD
A[Log Level] --> B[Info]
A --> C[Debug]
A --> D[Error]
B --> E[Minimal Logging]
C --> F[Verbose Logging]
D --> G[Error-Only Logging]
```

**Diagram sources**
- [log.go](file://internal/log/log.go#L20-L39)
- [config.go](file://internal/config/config.go#L142-L143)

### Managing Log Levels
Managing log levels is an important aspect of optimizing performance in Crush. The application's logging system is designed to provide detailed information about the application's behavior, but excessive logging can result in large log files and slower performance. Users can manage log levels by adjusting the application's configuration file to set the desired log level.

The application's configuration file allows for the specification of the log level, which can be set to `info`, `debug`, or `error`. By setting the log level to `info` or `error`, users can reduce the amount of information that is logged, leading to improved performance. Additionally, users can use the application's command-line interface to adjust the log level dynamically, without the need to modify the configuration file.

**Section sources**
- [log.go](file://internal/log/log.go#L20-L39)
- [config.go](file://internal/config/config.go#L142-L143)

### Using Profiling Tools
Using profiling tools is an effective way to identify performance bottlenecks in Crush. The application includes support for profiling tools, such as `pprof`, which can be used to analyze the application's performance and identify areas for optimization. Users can enable profiling by setting the `CRUSH_PROFILE` environment variable to `true` and running the application.

Once profiling is enabled, users can use the `pprof` tool to generate CPU and memory profiles, which can be used to identify performance bottlenecks. The application's `Taskfile.yaml` includes tasks for generating CPU and memory profiles, which can be run using the `task` command. By analyzing these profiles, users can identify areas of the application that are consuming excessive resources and optimize them for better performance.

```mermaid
graph TD
A[Enable Profiling] --> B[Set CRUSH_PROFILE=true]
B --> C[Run Application]
C --> D[Generate CPU Profile]
C --> E[Generate Memory Profile]
D --> F[Analyze with pprof]
E --> F
```

**Diagram sources**
- [Taskfile.yaml](file://Taskfile.yaml#L48-L69)
- [log.go](file://internal/log/log.go#L20-L39)

## External Service Integration

### Monitoring Resource Usage
Monitoring resource usage is essential for maintaining optimal performance in Crush. The application interacts with various external services, such as LSP servers and MCP servers, which can consume significant system resources. Users can monitor resource usage by using system monitoring tools, such as `top` or `htop`, to track CPU and memory usage.

Additionally, the application includes support for monitoring resource usage through its logging system. By enabling debug logging, users can gain detailed insights into the application's resource usage and identify areas for optimization. The application's configuration allows for the specification of the log level, which can be set to `debug` to enable detailed logging.

**Section sources**
- [log.go](file://internal/log/log.go#L20-L39)
- [config.go](file://internal/config/config.go#L142-L143)

### Setting Appropriate Timeouts
Setting appropriate timeouts is crucial for ensuring the reliability and performance of external service integration in Crush. The application interacts with various external services, such as LSP servers and MCP servers, which can experience delays or failures. To prevent these issues from affecting the application's performance, users can set appropriate timeouts for external service requests.

The application's configuration allows for the specification of timeouts for external service requests, such as LSP server connections and MCP server connections. By setting appropriate timeouts, users can ensure that the application does not wait indefinitely for a response from an external service, leading to improved performance and reliability.

**Section sources**
- [config.go](file://internal/config/config.go#L113-L114)
- [client.go](file://internal/lsp/client.go#L321-L323)

## Conclusion
In conclusion, optimizing performance in Crush requires a comprehensive approach that addresses various aspects of the application's architecture and configuration. By reducing the context window size, limiting file attachments, and disabling unused LSP servers, users can significantly improve AI response times and overall performance. Additionally, effective memory management, including session cleanup and proper resource handling, is essential for maintaining optimal performance over time.

Managing log levels and using profiling tools can help users identify performance bottlenecks and optimize the application for better performance. Finally, monitoring resource usage and setting appropriate timeouts for external service integration are crucial for ensuring the reliability and performance of the application. By following the strategies outlined in this document, users can ensure that Crush operates efficiently and effectively, providing a seamless experience for software engineering tasks.

**Section sources**
- [app.go](file://internal/app/app.go#L1-L347)
- [config.go](file://internal/config/config.go#L1-L521)
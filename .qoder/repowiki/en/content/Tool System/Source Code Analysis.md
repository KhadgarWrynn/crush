# Source Code Analysis

<cite>
**Referenced Files in This Document**   
- [diagnostics.go](file://internal/llm/tools/diagnostics.go)
- [sourcegraph.go](file://internal/llm/tools/sourcegraph.go)
- [header.go](file://internal/tui/components/chat/header/header.go)
- [status.go](file://internal/tui/components/core/status/status.go)
- [lsp.go](file://internal/tui/components/lsp/lsp.go)
- [client.go](file://internal/lsp/client.go)
- [handlers.go](file://internal/lsp/handlers.go)
- [config.go](file://internal/config/config.go)
- [tool.go](file://internal/tui/components/chat/messages/tool.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Diagnostics Tool Implementation](#diagnostics-tool-implementation)
3. [Sourcegraph Integration](#sourcegraph-integration)
4. [TUI Interface Integration](#tui-interface-integration)
5. [Configuration and Severity Levels](#configuration-and-severity-levels)
6. [Performance Considerations](#performance-considerations)
7. [Usage Examples](#usage-examples)
8. [Conclusion](#conclusion)

## Introduction
This document provides a comprehensive analysis of the source code analysis tools within the Crush application, focusing on diagnostics and Sourcegraph integration. The diagnostics tool leverages the Language Server Protocol (LSP) to provide real-time code analysis, error detection, and suggestion generation. The integration with Sourcegraph enables cross-repository code search and semantic understanding. The document explains how diagnostic messages are retrieved and formatted for display in the TUI interface, along with configuration options for diagnostic severity levels and Sourcegraph instance selection.

## Diagnostics Tool Implementation

The diagnostics tool is implemented as a Go struct that interacts with LSP clients to retrieve diagnostic information from various language servers. It provides functionality to analyze both individual files and entire projects for errors, warnings, and hints.

The tool operates by first notifying the LSP server that a file has been opened (if a specific file path is provided), then waiting for diagnostic information to be published by the server. It collects diagnostics from all available LSP clients and formats them according to severity levels.

Diagnostic messages are structured with the following components:
- **Severity level**: Error, Warn, Info, or Hint
- **Location**: File path with line and character position
- **Source**: The LSP client that generated the diagnostic
- **Code**: Optional diagnostic code identifier
- **Tags**: Additional metadata such as "unnecessary" or "deprecated"
- **Message**: The diagnostic description

The tool sorts diagnostics by severity (errors first) and then alphabetically, providing a consistent and prioritized view of issues. For large result sets, it limits the output to the first 10 diagnostics of each type and indicates when additional diagnostics are available.

**Section sources**
- [diagnostics.go](file://internal/llm/tools/diagnostics.go#L48-L309)
- [client.go](file://internal/lsp/client.go#L794-L800)
- [handlers.go](file://internal/lsp/handlers.go#L98-L119)

## Sourcegraph Integration

The Sourcegraph integration enables cross-repository code search using Sourcegraph's GraphQL API. This tool allows users to search across public repositories to find code examples, implementations, and best practices.

The integration works by constructing a GraphQL query with the provided search parameters and sending it to Sourcegraph's API endpoint. The tool supports various query syntax features including:
- Basic search terms and exact phrase matching
- File, repository, and language filters
- Boolean operators (AND, OR, NOT)
- Regular expressions
- Advanced filters for commits, diffs, and symbols

Search parameters include:
- **Query**: The main search query using Sourcegraph's syntax
- **Count**: Optional number of results to return (default: 10, max: 20)
- **ContextWindow**: Number of lines of context to show around matches (default: 10)
- **Timeout**: Optional request timeout in seconds (max: 120)

The results are formatted with repository name, file path, URL, and code snippets showing the matches with surrounding context. The tool handles API errors and rate limiting, providing appropriate feedback to the user.

**Section sources**
- [sourcegraph.go](file://internal/llm/tools/sourcegraph.go#L1-L395)
- [tool.go](file://internal/tui/components/chat/messages/tool.go#L346-L358)

## TUI Interface Integration

The diagnostic and Sourcegraph tools are integrated into the TUI (Text User Interface) through dedicated components that handle rendering and user interaction. The interface displays diagnostic information in multiple locations with different levels of detail.

In the header component, a summary of diagnostic errors is displayed as a count indicator, allowing users to quickly see the number of errors in their codebase. This provides immediate feedback without requiring navigation to detailed views.

The main chat interface displays tool results in a structured format. For diagnostics, the output is organized into sections:
- **File diagnostics**: Issues found in the currently active file
- **Project diagnostics**: Issues found in other files across the project
- **Diagnostic summary**: A summary count of errors and warnings

The TUI uses color coding to distinguish between different severity levels:
- **Errors**: Red indicators and text
- **Warnings**: Yellow indicators and text
- **Information**: Muted indicators and text

Status messages are displayed in the status bar, providing feedback about tool execution, errors, and completion. The interface supports copying tool output to the clipboard for easy sharing.

```mermaid
graph TD
A[TUI Interface] --> B[Header Component]
A --> C[Chat Messages]
A --> D[Status Bar]
B --> E[Error Count Display]
C --> F[Diagnostics Renderer]
C --> G[Sourcegraph Renderer]
D --> H[Execution Status]
D --> I[Error Messages]
F --> J[File Diagnostics]
F --> K[Project Diagnostics]
F --> L[Summary]
G --> M[Search Results]
G --> N[Code Snippets]
```

**Diagram sources **
- [header.go](file://internal/tui/components/chat/header/header.go#L106-L119)
- [tool.go](file://internal/tui/components/chat/messages/tool.go#L578-L590)
- [status.go](file://internal/tui/components/core/status/status.go#L69-L90)

**Section sources**
- [header.go](file://internal/tui/components/chat/header/header.go#L63-L167)
- [tool.go](file://internal/tui/components/chat/messages/tool.go#L177-L190)
- [status.go](file://internal/tui/components/core/status/status.go#L60-L91)

## Configuration and Severity Levels

The diagnostics and Sourcegraph tools are configured through the application's configuration system, which allows users to customize behavior and integrate with different services.

Diagnostic severity levels are mapped from the LSP protocol to user-friendly labels:
- **SeverityError** → "Error"
- **SeverityWarning** → "Warn" 
- **SeverityHint** → "Hint"
- **SeverityInformation** → "Info"

The configuration supports specifying which LSP servers to use for different file types, allowing targeted analysis based on the project's technology stack. LSP configurations include:
- Command to execute the LSP server
- Arguments to pass to the server
- Environment variables
- File types the server should handle

Sourcegraph integration is configured through the tool parameters, with default values for count (10), context window (10 lines), and timeout (30 seconds). The tool automatically limits results to 20 per query to prevent excessive API usage.

The TUI interface can be configured to display diagnostic information in various ways, including compact mode and different diff display modes. Users can also configure data directories and context paths for AI assistance.

**Section sources**
- [config.go](file://internal/config/config.go#L119-L126)
- [diagnostics.go](file://internal/llm/tools/diagnostics.go#L171-L179)
- [sourcegraph.go](file://internal/llm/tools/sourcegraph.go#L181-L189)

## Performance Considerations

The implementation includes several performance optimizations for analyzing large codebases:

**Incremental Analysis**: The diagnostics tool uses LSP's incremental analysis capabilities, where servers only re-analyze files that have changed rather than the entire codebase. When a file is modified, the tool notifies the LSP server of the change, triggering targeted re-analysis.

**Asynchronous Processing**: Diagnostic retrieval is handled asynchronously, with the tool waiting for diagnostic information to be published by the LSP server rather than polling. This reduces CPU usage and provides more responsive UI behavior.

**Result Limiting**: Both the diagnostics and Sourcegraph tools limit the number of results displayed to prevent overwhelming the user and consuming excessive memory. The diagnostics tool shows only the first 10 results of each type, while Sourcegraph limits queries to 20 results maximum.

**Caching**: The LSP client maintains a cache of diagnostic information for each file, preventing the need to re-fetch diagnostics when switching between files. The cache is updated incrementally as new diagnostic information arrives.

**Timeouts**: Operations have appropriate timeouts to prevent hanging:
- Diagnostic waiting: 5 seconds
- Sourcegraph requests: 30 seconds (configurable up to 120 seconds)
- LSP server readiness: 30 seconds

**Resource Management**: The application manages LSP server processes efficiently, closing files when they are no longer needed and shutting down servers gracefully when the application exits.

**Section sources**
- [diagnostics.go](file://internal/llm/tools/diagnostics.go#L149-L153)
- [client.go](file://internal/lsp/client.go#L320-L322)
- [sourcegraph.go](file://internal/llm/tools/sourcegraph.go#L191-L201)

## Usage Examples

### Debugging with Diagnostics
To debug a specific file, users can invoke the diagnostics tool with a file path parameter. The tool will open the file in the LSP server, wait for diagnostics, and display any issues found. For example:

```json
{
  "file_path": "main.go"
}
```

This returns diagnostics for main.go, highlighting syntax errors, type mismatches, and other issues with precise location information.

### Code Comprehension with Sourcegraph
To understand how a particular function is used across different projects, users can search Sourcegraph:

```json
{
  "query": "file:.go context.WithTimeout",
  "count": 15,
  "context_window": 5
}
```

This returns examples of Go code using context.WithTimeout from various repositories, helping users understand different usage patterns.

### Refactoring Assistance
For refactoring, users can combine both tools:
1. Use diagnostics to identify deprecated functions in their codebase
2. Use Sourcegraph to find modern alternatives and best practices
3. Apply fixes and verify with diagnostics

### Cross-Repository Research
To research implementation patterns for a feature:

```json
{
  "query": "lang:typescript useState type:symbol repo:^github\\.com/react",
  "context_window": 15
}
```

This finds TypeScript React useState hook implementations in React-related repositories, providing insight into proper usage.

**Section sources**
- [diagnostics.go](file://internal/llm/tools/diagnostics.go#L72-L91)
- [sourcegraph.go](file://internal/llm/tools/sourcegraph.go#L171-L264)

## Conclusion
The source code analysis tools in Crush provide powerful capabilities for diagnostics and cross-repository research through LSP integration and Sourcegraph connectivity. The diagnostics tool offers real-time code analysis by leveraging multiple LSP servers, providing detailed error reporting and suggestions. The Sourcegraph integration enables broad code search across public repositories, facilitating knowledge discovery and best practice identification.

These tools are seamlessly integrated into the TUI interface, presenting information in a user-friendly format with appropriate visual cues for severity levels. The implementation considers performance implications, using incremental analysis, caching, and result limiting to handle large codebases efficiently.

Configuration options allow users to customize the behavior of both tools, including severity level handling and Sourcegraph query parameters. Together, these features create a comprehensive development assistance system that supports debugging, code comprehension, and refactoring workflows.
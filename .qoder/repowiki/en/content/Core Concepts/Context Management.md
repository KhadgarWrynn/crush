# Context Management

<cite>
**Referenced Files in This Document**   
- [app.go](file://internal/app/app.go)
- [lsp.go](file://internal/app/lsp.go)
- [ls.go](file://internal/fsext/ls.go)
- [client.go](file://internal/lsp/client.go)
- [prompt.go](file://internal/llm/prompt/prompt.go)
- [diagnostics.go](file://internal/llm/tools/diagnostics.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Context Preparation Pipeline](#context-preparation-pipeline)
3. [File Discovery and Indexing](#file-discovery-and-indexing)
4. [Relevance Scoring and Context Selection](#relevance-scoring-and-context-selection)
5. [LSP-Enhanced Code Intelligence](#lsp-enhanced-code-intelligence)
6. [Prompt Assembly and Template Integration](#prompt-assembly-and-template-integration)
7. [Context Window Optimization](#context-window-optimization)
8. [Common Issues and Troubleshooting](#common-issues-and-troubleshooting)
9. [Configuration Options](#configuration-options)
10. [Conclusion](#conclusion)

## Introduction
Context Management in Crush is a sophisticated system designed to automatically gather, process, and deliver relevant code context to AI agents. This system leverages file indexing, Language Server Protocol (LSP) integration, and semantic analysis to provide comprehensive code intelligence. The context management pipeline begins with file discovery through the fsext.ls module, proceeds through relevance scoring, and culminates in prompt assembly with LSP diagnostics and symbols. This documentation details how context is managed within the App struct, injected into prompts using templates, and optimized for efficient AI processing.

## Context Preparation Pipeline
The context preparation pipeline in Crush follows a systematic approach to gather and process code context for AI agents. The pipeline begins with file discovery using the fsext.ls module, which recursively scans the working directory while respecting ignore patterns. Once files are discovered, they undergo relevance scoring based on various factors including file type, modification history, and semantic importance. The most relevant files are then processed to extract content and metadata, which is combined with real-time LSP diagnostics and symbols. This enriched context is assembled into structured prompts using predefined templates, with careful attention to token usage and context window limitations. The entire pipeline is orchestrated through the App struct, which coordinates between the file system, LSP clients, and prompt generation components.

**Section sources**
- [app.go](file://internal/app/app.go#L28-L53)
- [prompt.go](file://internal/llm/prompt/prompt.go#L14-L22)
- [client.go](file://internal/lsp/client.go#L25-L65)

## File Discovery and Indexing
File discovery in Crush is handled by the fsext.ls module, which provides comprehensive directory listing capabilities. The system uses the ListDirectory function to recursively traverse the file system, applying multiple layers of filtering to exclude irrelevant files. The discovery process respects common ignore patterns including version control directories (.git, .svn), IDE configurations (.vscode, .idea), build artifacts (node_modules, target, dist), and temporary files (*.log, *.tmp). Additionally, the system reads and applies project-specific ignore rules from .gitignore and .crushignore files at various directory levels. The discovery process is optimized for performance using the fastwalk library, which efficiently traverses large directory structures while maintaining proper sorting and filtering.

```mermaid
flowchart TD
Start([Directory Scan Initiated]) --> ReadConfig["Read Configuration Files"]
ReadConfig --> CheckIgnore["Apply Ignore Patterns"]
CheckIgnore --> ListFiles["List Files and Directories"]
ListFiles --> FilterFiles["Filter by Type and Permissions"]
FilterFiles --> SortFiles["Sort Results"]
SortFiles --> ReturnResults["Return File List"]
ReturnResults --> End([File Discovery Complete])
```

**Diagram sources**
- [ls.go](file://internal/fsext/ls.go#L189-L232)
- [ls.go](file://internal/fsext/ls.go#L15-L72)

## Relevance Scoring and Context Selection
Relevance scoring in Crush determines which files and code segments should be included in the AI agent's context. The system evaluates multiple factors to assign relevance scores, including file modification frequency, semantic importance, and relationship to the current task. Files that have been recently modified or are frequently accessed receive higher relevance scores. The system also considers file types, giving priority to source code files over configuration or documentation files. When multiple files are available, the system applies a prioritization algorithm that balances comprehensiveness with context window limitations. The final context selection process ensures that the most relevant information is included while respecting token constraints and performance considerations.

**Section sources**
- [app.go](file://internal/app/app.go#L56-L99)
- [prompt.go](file://internal/llm/prompt/prompt.go#L71-L144)

## LSP-Enhanced Code Intelligence
Crush integrates with Language Server Protocol (LSP) to provide real-time code intelligence as context for AI agents. The system initializes multiple LSP clients based on the project configuration, with each client handling specific file types. LSP clients provide comprehensive code analysis including error diagnostics, reference finding, code completion, and symbol information. The integration is managed through the App struct, which maintains a map of LSP clients and coordinates their lifecycle. When a file is accessed, the relevant LSP client is used to gather up-to-date diagnostics and code intelligence, which is then formatted and included in the context provided to AI agents. This real-time analysis ensures that AI agents have access to accurate, current information about the codebase.

```mermaid
sequenceDiagram
participant App as App Struct
participant LSPClient as LSP Client
participant Server as Language Server
participant Agent as AI Agent
App->>LSPClient : InitializeLSPClient()
LSPClient->>Server : initialize request
Server-->>LSPClient : initialize response
LSPClient->>Server : initialized notification
LSPClient->>Server : workspace/didChangeConfiguration
loop Periodic Updates
Server->>LSPClient : textDocument/publishDiagnostics
LSPClient->>App : Update diagnostics cache
end
App->>Agent : Provide context with diagnostics
```

**Diagram sources**
- [client.go](file://internal/lsp/client.go#L144-L246)
- [lsp.go](file://internal/app/lsp.go#L22-L86)
- [diagnostics.go](file://internal/llm/tools/diagnostics.go#L165-L298)

## Prompt Assembly and Template Integration
Prompt assembly in Crush combines discovered files, relevance scores, and LSP-enhanced intelligence into structured prompts for AI agents. The system uses template-based prompt generation, with different templates for various agent types (coder, title, task, summarizer). The prompt assembly process begins by gathering the working directory context and environment information, then incorporates project-specific context from relevant files. LSP diagnostics and code intelligence are formatted and included in designated sections of the prompt. The final prompt structure follows a consistent format with clear section delimiters, making it easy for AI agents to parse and utilize the provided context. The App struct manages this process through the BuildContext method, which coordinates between the file system, LSP clients, and prompt templates.

**Section sources**
- [prompt.go](file://internal/llm/prompt/prompt.go#L24-L38)
- [prompt.go](file://internal/llm/prompt/coder.go#L16-L39)
- [app.go](file://internal/app/app.go#L253-L278)

## Context Window Optimization
Context window optimization in Crush employs several strategies to maximize the effectiveness of limited token budgets. The system implements token counting to track the size of context being assembled, ensuring it stays within the constraints of the target AI model. Prioritization algorithms rank context elements by relevance, allowing the system to include the most important information first. When the context exceeds available tokens, truncation strategies are applied, with preference given to preserving complete code segments over partial ones. The system also employs intelligent summarization techniques for large files, extracting key information while minimizing token usage. These optimization techniques work together to ensure that AI agents receive the most valuable context possible within the available token budget.

**Section sources**
- [prompt.go](file://internal/llm/prompt/prompt.go#L71-L144)
- [diagnostics.go](file://internal/llm/tools/diagnostics.go#L165-L298)

## Common Issues and Troubleshooting
Several common issues can arise in the context management system of Crush. Irrelevant context inclusion may occur when ignore patterns are not properly configured or when the relevance scoring algorithm fails to accurately assess file importance. Performance overhead can become problematic with large codebases or when multiple LSP clients are active simultaneously. Stale LSP data may be provided if the LSP clients fail to properly synchronize with file changes or if diagnostic updates are delayed. To troubleshoot these issues, users should verify their ignore patterns, monitor LSP client status, and ensure proper configuration of context sensitivity settings. The system provides diagnostic tools to inspect LSP client health and context assembly processes, aiding in the identification and resolution of context management problems.

**Section sources**
- [lsp.go](file://internal/app/lsp.go#L89-L98)
- [client.go](file://internal/lsp/client.go#L313-L366)
- [diagnostics.go](file://internal/llm/tools/diagnostics.go#L102-L153)

## Configuration Options
Crush provides several configuration options to customize context sensitivity and behavior. Users can specify file exclusion patterns through .crushignore files or configuration settings, allowing fine-grained control over which files are included in context discovery. LSP client configuration allows users to enable or disable specific language servers, adjust initialization parameters, and set environment variables. Context sensitivity can be adjusted through configuration settings that control relevance scoring thresholds and token budget limits. The system also supports configuration of diagnostic reporting levels, allowing users to filter the severity of issues included in context. These configuration options are managed through the App struct's configuration system, providing a centralized interface for context management settings.123123123

**Section sources**
- [app.go](file://internal/app/app.go#L56-L99)
- [client.go](file://internal/lsp/client.go#L68-L101)
- [lsp.go](file://internal/app/lsp.go#L14-L19)

## Conclusion
The context management system in Crush provides a comprehensive solution for gathering and delivering relevant code context to AI agents. By combining file indexing, LSP-enhanced awareness, and semantic analysis, the system ensures that AI agents have access to accurate, current, and relevant information about the codebase. The context preparation pipeline efficiently discovers files, scores their relevance, and assembles them into structured prompts using templates. Integration with Language Server Protocol provides real-time code intelligence, while context window optimization techniques ensure efficient use of token budgets. The system is configurable and extensible, allowing users to tailor context management to their specific needs and workflows.
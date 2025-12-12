# Code Search Tools

<cite>
**Referenced Files in This Document**   
- [grep.go](file://internal/llm/tools/grep.go)
- [glob.go](file://internal/llm/tools/glob.go)
- [ls.go](file://internal/llm/tools/ls.go)
- [fileutil.go](file://internal/fsext/fileutil.go)
- [ls.go](file://internal/fsext/ls.go)
- [client.go](file://internal/lsp/client.go)
- [config.go](file://internal/config/config.go)
- [commands.go](file://internal/tui/components/dialogs/commands/commands.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Core Search Tools](#core-search-tools)
3. [Pattern Matching and File Filtering](#pattern-matching-and-file-filtering)
4. [Recursive Directory Traversal](#recursive-directory-traversal)
5. [Ignore File Handling](#ignore-file-handling)
6. [Integration with LSP](#integration-with-lsp)
7. [Regular Expressions in Search Queries](#regular-expressions-in-search-queries)
8. [Combining Search Tools with Other Operations](#combining-search-tools-with-other-operations)
9. [Performance Considerations](#performance-considerations)
10. [Configuration Options](#configuration-options)
11. [TUI Command Palette Integration](#tui-command-palette-integration)

## Introduction
The code search tools in this system provide comprehensive capabilities for exploring and analyzing codebases through pattern matching, file filtering, and semantic search. These tools are designed to help developers efficiently navigate large repositories, find relevant code, and understand project structure. The implementation includes grep, rg, glob, and ls tools that work together to provide a powerful search experience with support for regular expressions, ignore files, and integration with Language Server Protocol (LSP) for semantic search capabilities.

## Core Search Tools
The system implements four primary search tools: grep, glob, ls, and rg, each serving a specific purpose in code exploration. The grep tool searches file contents for text patterns, while glob finds files by name patterns. The ls tool provides directory listing capabilities, and rg integrates with the ripgrep command for enhanced performance. These tools are implemented as Go structs that conform to the BaseTool interface, providing consistent methods for execution and metadata retrieval.

```mermaid
classDiagram
class BaseTool {
+Info() ToolInfo
+Name() string
+Run(ctx context.Context, params ToolCall) (ToolResponse, error)
}
class GrepTool {
-workingDir string
+Run(ctx context.Context, call ToolCall) (ToolResponse, error)
}
class GlobTool {
-workingDir string
+Run(ctx context.Context, call ToolCall) (ToolResponse, error)
}
class LsTool {
-workingDir string
-permissions permission.Service
+Run(ctx context.Context, call ToolCall) (ToolResponse, error)
}
BaseTool <|-- GrepTool
BaseTool <|-- GlobTool
BaseTool <|-- LsTool
```

**Diagram sources**
- [grep.go](file://internal/llm/tools/grep.go#L91-L93)
- [glob.go](file://internal/llm/tools/glob.go#L70-L72)
- [ls.go](file://internal/llm/tools/ls.go#L37-L40)

**Section sources**
- [grep.go](file://internal/llm/tools/grep.go#L1-L478)
- [glob.go](file://internal/llm/tools/glob.go#L1-L188)
- [ls.go](file://internal/llm/tools/ls.go#L1-L307)

## Pattern Matching and File Filtering
The search tools support sophisticated pattern matching and file filtering capabilities. The glob tool uses glob patterns to match file paths, supporting wildcards like * and ** for flexible file discovery. The grep tool supports regular expressions for content searching, with options to treat patterns as literal text. Both tools allow filtering by file patterns and respect ignore files to exclude irrelevant results.

```mermaid
flowchart TD
Start([Pattern Matching]) --> GlobPattern{"Glob Pattern?"}
GlobPattern --> |Yes| ConvertToRegex["Convert glob pattern to regex"]
GlobPattern --> |No| UseAsRegex["Use pattern as regex"]
ConvertToRegex --> CompileRegex["Compile regex pattern"]
UseAsRegex --> CompileRegex
CompileRegex --> CacheRegex["Store in regex cache"]
CacheRegex --> ExecuteSearch["Execute search with compiled regex"]
ExecuteSearch --> ReturnResults["Return matching files"]
```

**Diagram sources**
- [glob.go](file://internal/llm/tools/glob.go#L140-L152)
- [grep.go](file://internal/llm/tools/grep.go#L332-L349)

**Section sources**
- [glob.go](file://internal/llm/tools/glob.go#L1-L188)
- [grep.go](file://internal/llm/tools/grep.go#L1-L478)

## Recursive Directory Traversal
The system implements efficient recursive directory traversal using the fastwalk library, which provides faster directory walking compared to standard Go libraries. The traversal algorithm processes directories and files in a single pass, applying ignore patterns and permission checks during the walk. The implementation includes caching mechanisms to avoid redundant processing of ignore files in parent directories.

```mermaid
flowchart TD
Start([Start Directory Walk]) --> CheckPath{"Valid path?"}
CheckPath --> |No| ReturnError["Return path error"]
CheckPath --> |Yes| InitializeWalker["Initialize directory walker"]
InitializeWalker --> WalkDirectory["Walk directory with fastwalk"]
WalkDirectory --> CheckIgnore{"Should ignore?"}
CheckIgnore --> |Yes| SkipFile["Skip file/directory"]
CheckIgnore --> |No| ProcessFile["Process file/directory"]
ProcessFile --> CheckLimit{"Reached limit?"}
CheckLimit --> |Yes| TruncateResults["Truncate results"]
CheckLimit --> |No| ContinueWalk["Continue walking"]
ContinueWalk --> WalkDirectory
TruncateResults --> ReturnResults["Return results"]
ReturnResults --> End([End])
```

**Diagram sources**
- [ls.go](file://internal/fsext/ls.go#L189-L232)
- [fileutil.go](file://internal/fsext/fileutil.go#L116-L181)

**Section sources**
- [ls.go](file://internal/fsext/ls.go#L1-L234)
- [fileutil.go](file://internal/fsext/fileutil.go#L1-L252)

## Ignore File Handling
The system supports comprehensive ignore file handling through the fsext/ignore package, which respects both .gitignore and .crushignore files. The implementation checks for ignore patterns in the current directory and parent directories, applying rules recursively. Common patterns for build artifacts, dependencies, and temporary files are automatically ignored to reduce noise in search results.

```mermaid
classDiagram
class DirectoryLister {
-ignores Map[string, IgnoreParser]
-rootPath string
+shouldIgnore(path string, ignorePatterns []string) bool
+checkParentIgnores(path string) bool
+getIgnore(path string) IgnoreParser
}
class IgnoreParser {
+MatchesPath(path string) bool
}
DirectoryLister --> IgnoreParser : "uses"
```

**Diagram sources**
- [ls.go](file://internal/fsext/ls.go#L90-L172)
- [fileutil.go](file://internal/fsext/fileutil.go#L66-L114)

**Section sources**
- [ls.go](file://internal/fsext/ls.go#L1-L234)
- [fileutil.go](file://internal/fsext/fileutil.go#L1-L252)
- [README.md](file://README.md#L237-L246)

## Integration with LSP
The search tools integrate with Language Server Protocol (LSP) to provide semantic search capabilities beyond simple text matching. The LSP client implementation manages connections to language servers, handles initialization, and processes diagnostics. This integration enables features like symbol search, definition finding, and code navigation based on language semantics rather than just text patterns.

```mermaid
sequenceDiagram
participant Client as "LSP Client"
participant Server as "Language Server"
participant Tools as "Search Tools"
Tools->>Client : InitializeLSPClient()
Client->>Server : initialize request
Server-->>Client : initialize response
Client->>Server : initialized notification
Tools->>Client : Request symbol information
Client->>Server : workspace/symbol request
Server-->>Client : Symbol results
Client-->>Tools : Return semantic search results
```

**Diagram sources**
- [client.go](file://internal/lsp/client.go#L67-L247)
- [methods.go](file://internal/lsp/methods.go#L335-L341)

**Section sources**
- [client.go](file://internal/lsp/client.go#L1-L850)
- [methods.go](file://internal/lsp/methods.go#L1-L555)
- [handlers.go](file://internal/lsp/handlers.go#L1-L120)

## Regular Expressions in Search Queries
The grep tool provides robust support for regular expressions in search queries, with a caching mechanism to improve performance for repeated patterns. The implementation compiles regex patterns once and reuses them across searches, significantly reducing processing time. Users can choose between regex mode and literal text mode, with automatic escaping of special characters in literal mode.

```mermaid
flowchart TD
Start([Regex Search]) --> CheckMode{"Literal text mode?"}
CheckMode --> |Yes| EscapePattern["Escape special characters"]
CheckMode --> |No| UsePattern["Use pattern as-is"]
EscapePattern --> GetFromCache["Get from regex cache"]
UsePattern --> GetFromCache
GetFromCache --> CacheHit{"Pattern in cache?"}
CacheHit --> |Yes| UseCached["Use cached regex"]
CacheHit --> |No| CompileNew["Compile new regex"]
CompileNew --> StoreInCache["Store in cache"]
StoreInCache --> UseCached
UseCached --> SearchFiles["Search files with regex"]
SearchFiles --> ReturnMatches["Return matching lines"]
```

**Diagram sources**
- [grep.go](file://internal/llm/tools/grep.go#L22-L62)
- [grep.go](file://internal/llm/tools/grep.go#L203-L207)

**Section sources**
- [grep.go](file://internal/llm/tools/grep.go#L1-L478)

## Combining Search Tools with Other Operations
The search tools can be combined with other operations like file viewing and editing to create powerful workflows. For example, users can first use glob to find relevant files, then use grep to search their contents, and finally use the view tool to examine specific files. This chaining of tools enables efficient exploration and modification of codebases.

```mermaid
flowchart LR
A[Glob: Find files by pattern] --> B[Grep: Search file contents]
B --> C[View: Examine specific files]
C --> D[Edit: Modify files]
D --> E[Write: Save changes]
```

**Diagram sources**
- [tools.go](file://internal/llm/tools/tools.go#L68-L73)
- [grep.go](file://internal/llm/tools/grep.go#L144-L148)
- [glob.go](file://internal/llm/tools/glob.go#L73-L77)

**Section sources**
- [tools.go](file://internal/llm/tools/tools.go#L1-L86)
- [grep.go](file://internal/llm/tools/grep.go#L1-L478)
- [glob.go](file://internal/llm/tools/glob.go#L1-L188)

## Performance Considerations
The system implements several performance optimizations for handling large repositories. These include caching of compiled regular expressions, parallel execution of independent operations, and result limiting to prevent excessive memory usage. The implementation falls back to built-in Go tools when external dependencies like ripgrep are not available, ensuring consistent performance across different environments.

```mermaid
flowchart TD
Start([Performance Optimization]) --> CheckExternal{"External tool available?"}
CheckExternal --> |Yes| UseExternal["Use external tool (e.g., ripgrep)"]
CheckExternal --> |No| UseInternal["Use internal Go implementation"]
UseExternal --> CacheResults["Cache results and patterns"]
UseInternal --> CacheResults
CacheResults --> LimitResults["Limit results to prevent overload"]
LimitResults --> Parallelize["Process directories in parallel"]
Parallelize --> ReturnResults["Return optimized results"]
```

**Diagram sources**
- [rg.go](file://internal/llm/tools/rg.go#L13-L23)
- [grep.go](file://internal/llm/tools/grep.go#L255-L262)
- [grep.go](file://internal/llm/tools/grep.go#L268-L271)

**Section sources**
- [rg.go](file://internal/llm/tools/rg.go#L1-L54)
- [grep.go](file://internal/llm/tools/grep.go#L1-L478)
- [grep_test.go](file://internal/llm/tools/grep_test.go#L169-L192)

## Configuration Options
The search behavior can be configured through various options in the system configuration. These include settings for debug logging, result limits, and default search paths. The configuration system supports both global settings and tool-specific options, allowing users to customize the behavior of each search tool according to their needs.

```mermaid
erDiagram
CONFIG ||--o{ OPTIONS : contains
CONFIG ||--o{ PROVIDERS : contains
CONFIG ||--o{ MCP : contains
CONFIG ||--o{ LSP : contains
CONFIG {
string Schema
map[SelectedModelType]SelectedModel Models
Map[string, ProviderConfig] Providers
MCPs MCP
LSPs LSP
Options Options
Permissions Permissions
}
OPTIONS {
string[] ContextPaths
TUIOptions TUI
boolean Debug
boolean DebugLSP
boolean DisableAutoSummarize
string DataDirectory
}
```

**Diagram sources**
- [config.go](file://internal/config/config.go#L239-L264)
- [config.go](file://internal/config/config.go#L134-L146)

**Section sources**
- [config.go](file://internal/config/config.go#L1-L521)

## TUI Command Palette Integration
The search tools are integrated into the TUI's command palette, allowing users to access them through a unified interface. The command palette provides a list of available commands, including search operations, with descriptions and keyboard shortcuts. This integration enables quick access to search functionality without requiring users to remember specific command syntax.

```mermaid
flowchart TD
Start([Command Palette]) --> ShowCommands["Show available commands"]
ShowCommands --> UserInput["User selects command"]
UserInput --> CheckPermissions{"Requires permission?"}
CheckPermissions --> |Yes| RequestPermission["Request user permission"]
CheckPermissions --> |No| ExecuteCommand["Execute command"]
RequestPermission --> UserGrants{"User grants permission?"}
UserGrants --> |Yes| ExecuteCommand
UserGrants --> |No| CancelCommand["Cancel command"]
ExecuteCommand --> ReturnResults["Return command results"]
```

**Diagram sources**
- [commands.go](file://internal/tui/components/dialogs/commands/commands.go#L44-L47)
- [commands.go](file://internal/tui/components/dialogs/commands/commands.go#L109-L157)

**Section sources**
- [commands.go](file://internal/tui/components/dialogs/commands/commands.go#L1-L408)
- [ls.go](file://internal/llm/tools/ls.go#L112-L187)
# Code Completion and Hover Support

<cite>
**Referenced Files in This Document**   
- [methods.go](file://internal/lsp/methods.go)
- [completions.go](file://internal/tui/components/completions/completions.go)
- [editor.go](file://internal/tui/components/chat/editor/editor.go)
- [tsprotocol.go](file://internal/lsp/protocol/tsprotocol.go)
- [theme.go](file://internal/tui/styles/theme.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [LSP Request Implementation](#lsp-request-implementation)
3. [Completion Item Processing](#completion-item-processing)
4. [Hover Information Rendering](#hover-information-rendering)
5. [TUI Integration](#tui-integration)
6. [Performance Considerations](#performance-considerations)
7. [Caching Strategies](#caching-strategies)
8. [Limitations and Troubleshooting](#limitations-and-troubleshooting)

## Introduction
This document details the implementation of code completion and hover functionality in the Crush application. The system integrates Language Server Protocol (LSP) capabilities with a Bubble Tea-based TUI (Text User Interface) to provide intelligent code suggestions and contextual documentation. The implementation handles LSP requests for completion and hover information, processes the responses, and presents them in a user-friendly interface with proper filtering, sorting, and rendering capabilities.

## LSP Request Implementation

The LSP client implementation provides methods to send `textDocument/completion` and `textDocument/hover` requests to the language server. These methods are defined in the LSP client and handle the communication protocol with the server.

```mermaid
sequenceDiagram
participant Editor as "Editor Component"
participant LSPClient as "LSP Client"
participant LanguageServer as "Language Server"
Editor->>LSPClient : Request completion/hover
LSPClient->>LanguageServer : Send LSP request
LanguageServer-->>LSPClient : Return completion/hover data
LSPClient-->>Editor : Process and return results
```

**Diagram sources**
- [methods.go](file://internal/lsp/methods.go#L256-L277)

### Completion Request
The `Completion` method sends a `textDocument/completion` request to the LSP server, requesting completion items at a specific position in the document. The method takes context and completion parameters as input and returns either a completion item, an array of completion items, or a completion list.

**Section sources**
- [methods.go](file://internal/lsp/methods.go#L256-L262)

### Hover Request
The `Hover` method sends a `textDocument/hover` request to the LSP server, requesting hover information at a specific position in the document. The response contains the hover content and an optional range for visualization.

**Section sources**
- [methods.go](file://internal/lsp/methods.go#L272-L277)

## Completion Item Processing

The completion system processes LSP responses and presents them in the TUI interface with filtering, sorting, and selection capabilities. The completions component manages the display and interaction with completion items.

### Completion Data Structure
The completion system uses a simple structure to represent completion items, containing a title for display and a value for the underlying data.

```go
type Completion struct {
    Title string // The title of the completion item
    Value any    // The value of the completion item
}
```

**Section sources**
- [completions.go](file://internal/tui/components/completions/completions.go#L16-L19)

### Filtering and Sorting
The completions component implements efficient filtering of completion items based on user input. The system includes performance optimizations to avoid unnecessary re-filtering when the query hasn't changed.

```mermaid
flowchart TD
Start([User Types]) --> CheckQuery{"Query Changed?"}
CheckQuery --> |No| ReturnEarly["Return immediately"]
CheckQuery --> |Yes| ApplyFilter["Apply filter to items"]
ApplyFilter --> CheckResults{"Results Exist?"}
CheckResults --> |No| CloseCompletions["Close completions"]
CheckResults --> |Yes| UpdateDisplay["Update display"]
UpdateDisplay --> End([Display Results])
```

**Section sources**
- [completions.go](file://internal/tui/components/completions/completions.go#L200-L233)

## Hover Information Rendering

The hover functionality provides contextual information about code elements when the user hovers over them. The system renders hover content using markdown formatting for rich text display.

### Hover Response Structure
The hover response from the LSP server contains the content to display and an optional range for visualization in the document.

```go
Hover struct {
    // The hover's content
    Contents MarkupContent `json:"contents"`
    // An optional range inside the text document that is used to
    // visualize the hover, e.g. by changing the background color.
    Range Range `json:"range,omitempty"`
}
```

**Section sources**
- [tsprotocol.go](file://internal/lsp/protocol/tsprotocol.go#L2579-L2585)

### Markdown Rendering
The system uses the glamour library to render markdown content in the terminal interface, supporting various formatting options including code blocks, lists, and syntax highlighting.

**Section sources**
- [theme.go](file://internal/tui/styles/theme.go#L212-L419)

## TUI Integration

The completions and hover functionality is integrated into the Bubble Tea UI framework, providing a seamless user experience within the terminal interface.

### Component Architecture
The TUI components are organized in a hierarchical structure, with the editor component managing the completions display and interaction.

```mermaid
classDiagram
class Editor {
+textarea *textarea.Model
+completions Open()
+Update() (tea.Model, tea.Cmd)
+View() string
}
class Completions {
+list FilterableList[CompletionItem]
+Update() (tea.Model, tea.Cmd)
+View() string
+Open() bool
}
Editor --> Completions : "manages"
Editor --> textarea : "contains"
```

**Diagram sources**
- [editor.go](file://internal/tui/components/chat/editor/editor.go#L52-L70)
- [completions.go](file://internal/tui/components/completions/completions.go#L61-L74)

### Message Flow
The system uses Tea's message passing mechanism to coordinate between components, with specific message types for opening, filtering, and selecting completions.

```mermaid
sequenceDiagram
participant Editor as "Editor"
participant Completions as "Completions"
Editor->>Completions : OpenCompletionsMsg
Completions-->>Editor : CompletionsOpenedMsg
Editor->>Completions : FilterCompletionsMsg
Completions->>Completions : Update filter
Completions-->>Editor : CompletionsClosedMsg
Editor->>Completions : SelectCompletionMsg
Completions-->>Editor : Selected value
```

**Diagram sources**
- [completions.go](file://internal/tui/components/completions/completions.go#L21-L47)
- [editor.go](file://internal/tui/components/chat/editor/editor.go#L186-L192)

## Performance Considerations

The system implements several performance optimizations to handle large completion lists and network latency effectively.

### Large Completion Lists
For large completion lists, the system limits the display height and implements efficient filtering algorithms to maintain responsiveness.

```go
const maxCompletionsHeight = 10
// ...
c.height = max(min(maxCompletionsHeight, len(items)), 1)
```

**Section sources**
- [completions.go](file://internal/tui/components/completions/completions.go#L14)

### Network Latency
The system handles network latency by implementing asynchronous processing and providing immediate feedback to user interactions, even when waiting for LSP responses.

**Section sources**
- [methods.go](file://internal/lsp/methods.go#L259-L261)
- [methods.go](file://internal/lsp/methods.go#L275-L277)

## Caching Strategies

The system implements caching strategies to improve performance and reduce redundant LSP requests for frequently accessed content.

### Hover Content Caching
While the current implementation doesn't show explicit caching, the architecture supports caching hover content to avoid repeated requests for the same symbol.

**Section sources**
- [methods.go](file://internal/lsp/methods.go#L272-L277)

### Completion Item Caching
The completions component maintains the current list of items in memory, allowing for quick filtering and display without re-requesting from the LSP server.

```go
type completionsCmp struct {
    list  listModel
    query string // The current filter query
}
```

**Section sources**
- [completions.go](file://internal/tui/components/completions/completions.go#L72-L74)

## Limitations and Troubleshooting

The completion and hover functionality has certain limitations based on LSP server capabilities and project configuration. This section addresses common issues and their solutions.

### Limitations
- Completion accuracy depends on the LSP server's capabilities and the project's configuration
- Performance may degrade with very large completion lists
- Network latency can affect response times for hover information
- Some LSP servers may not support all completion features

### Troubleshooting Steps

#### Delayed or Missing Completions
1. Verify the LSP server is running and properly initialized
2. Check that the file type is supported by the LSP server
3. Ensure the file is opened in the editor (LSP servers often require files to be "opened")
4. Verify the cursor position is valid for completion requests
5. Check for errors in the LSP server logs

#### Incorrect Hover Information
1. Ensure the LSP server supports hover requests for the language
2. Verify the symbol at the cursor position is correctly identified
3. Check that the hover content is properly formatted as markdown
4. Confirm the LSP server has parsed the file correctly

#### Performance Issues
1. For large completion lists, consider implementing pagination or additional filtering
2. Optimize LSP server configuration for better performance
3. Implement client-side caching for frequently accessed completion items
4. Consider debouncing completion requests to reduce server load

**Section sources**
- [methods.go](file://internal/lsp/methods.go#L256-L277)
- [completions.go](file://internal/tui/components/completions/completions.go#L1-L307)
- [editor.go](file://internal/tui/components/chat/editor/editor.go#L1-L587)
# LSP Integration

<cite>
**Referenced Files in This Document**   
- [client.go](file://internal/lsp/client.go)
- [language.go](file://internal/lsp/language.go)
- [handlers.go](file://internal/lsp/handlers.go)
- [methods.go](file://internal/lsp/methods.go)
- [protocol/tsprotocol.go](file://internal/lsp/protocol/tsprotocol.go)
- [app/lsp.go](file://internal/app/lsp.go)
- [config/config.go](file://internal/config/config.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [LSP Client Architecture and Connection Management](#lsp-client-architecture-and-connection-management)
4. [Protocol Handling for Key LSP Methods](#protocol-handling-for-key-lsp-methods)
5. [LSP Server Auto-Discovery and Configuration](#lsp-server-auto-discovery-and-configuration)
6. [Diagnostic Integration and Inline Error Reporting](#diagnostic-integration-and-inline-error-reporting)
7. [Code Completion and Hover Support](#code-completion-and-hover-support)
8. [Language Detection and Server Mapping](#language-detection-and-server-mapping)
9. [LSP Message Flow from Server to UI](#lsp-message-flow-from-server-to-ui)
10. [Performance Considerations for Large Projects](#performance-considerations-for-large-projects)
11. [Configuration Examples for Popular LSP Servers](#configuration-examples-for-popular-lsp-servers)
12. [Limitations and Fallback Strategies](#limitations-and-fallback-strategies)

## Introduction
This document provides comprehensive architectural documentation for Crush's Language Server Protocol (LSP) integration. It details the implementation of LSP client functionality, including connection management, protocol handling, diagnostic reporting, code completion, hover support, and language detection. The system enables rich IDE-like features within Crush's terminal user interface (TUI), such as inline error reporting, intelligent code suggestions, and real-time diagnostics. This documentation is designed to be accessible to both technical and non-technical users, providing clear explanations of how Crush interacts with external language servers to enhance developer productivity.

## Project Structure
The LSP integration is primarily located within the `internal/lsp` directory of the Crush repository. This modular structure separates concerns such as protocol definitions, client implementation, and handlers.

```mermaid
graph TB
subgraph "LSP Module"
client[client.go<br/>LSP Client Core]
protocol[protocol/<br/>LSP Definitions]
handlers[handlers.go<br/>Notification Handlers]
methods[methods.go<br/>Request Methods]
language[language.go<br/>Language Detection]
util[util/<br/>Utilities]
watcher[watcher/<br/>File Watching]
end
subgraph "Integration Points"
app[lsp.go<br/>App Integration]
config[config.go<br/>LSP Configuration]
end
client --> |Uses| protocol
client --> |Registers| handlers
client --> |Calls| methods
client --> |Uses| language
app --> |Manages| client
config --> |Provides| client
```

**Diagram sources**
- [client.go](file://internal/lsp/client.go)
- [language.go](file://internal/lsp/language.go)
- [handlers.go](file://internal/lsp/handlers.go)
- [methods.go](file://internal/lsp/methods.go)
- [app/lsp.go](file://internal/app/lsp.go)
- [config/config.go](file://internal/config/config.go)

**Section sources**
- [client.go](file://internal/lsp/client.go)
- [language.go](file://internal/lsp/language.go)

## LSP Client Architecture and Connection Management
The LSP client architecture in Crush is designed to manage multiple language servers efficiently while maintaining robust communication through standard input/output streams. The core component is the `Client` struct defined in `client.go`, which encapsulates the lifecycle and interaction with external LSP processes.

```mermaid
classDiagram
class Client {
+Cmd *exec.Cmd
+stdin io.WriteCloser
+stdout *bufio.Reader
+stderr io.ReadCloser
+name string
+fileTypes []string
+onDiagnosticsChanged func(string, int)
+nextID atomic.Int32
+handlers map[int32]chan *Message
+serverState atomic.Value
+diagnostics map[DocumentURI][]Diagnostic
+openFiles map[string]*OpenFileInfo
+NewClient(ctx, name, config) (*Client, error)
+InitializeLSPClient(ctx, workspaceDir) (*InitializeResult, error)
+Close() error
+GetServerState() ServerState
+SetServerState(state ServerState)
+WaitForServerReady(ctx) error
+HandlesFile(path string) bool
+OpenFile(ctx, filepath string) error
+NotifyChange(ctx, filepath string) error
+CloseFile(ctx, filepath string) error
+IsFileOpen(filepath string) bool
+CloseAllFiles(ctx)
+GetFileDiagnostics(uri DocumentURI) []Diagnostic
}
class Message {
+Method string
+Params json.RawMessage
+ID int32
+Result json.RawMessage
+Error *ResponseError
}
class OpenFileInfo {
+Version int32
+URI DocumentURI
}
Client --> Message : "sends/receives"
Client --> OpenFileInfo : "tracks"
```

**Diagram sources**
- [client.go](file://internal/lsp/client.go#L25-L150)

**Section sources**
- [client.go](file://internal/lsp/client.go#L25-L850)

### Connection Lifecycle
The LSP client manages the entire lifecycle of language server processes:
1. **Initialization**: Created via `NewClient()` with context, name, and configuration
2. **Process Spawning**: Uses `exec.CommandContext()` to launch the LSP server process
3. **Stream Management**: Establishes stdin, stdout, and stderr pipes for JSON-RPC communication
4. **Message Handling**: Runs a background goroutine (`handleMessages()`) to process incoming messages
5. **Error Handling**: Captures stderr output for logging and debugging
6. **Graceful Shutdown**: Implements proper cleanup with timeouts and process killing as fallback

The client maintains thread-safe state using sync primitives like `sync.RWMutex` for concurrent access to diagnostics, open files, and response handlers. It also tracks server state through atomic operations, transitioning from `StateStarting` to `StateReady` upon successful initialization.

## Protocol Handling for Key LSP Methods
Crush implements essential LSP protocol methods to enable core editor functionality. These methods are exposed through the `Client` interface and handle both requests and notifications according to the LSP specification.

### textDocument/didOpen Handling
When a file is opened in the editor, Crush sends a `textDocument/didOpen` notification to the appropriate LSP server:

```go
func (c *Client) OpenFile(ctx context.Context, filepath string) error {
    if !c.HandlesFile(filepath) {
        return nil
    }

    uri := string(protocol.URIFromPath(filepath))
    
    // Skip if already open
    c.openFilesMu.Lock()
    if _, exists := c.openFiles[uri]; exists {
        c.openFilesMu.Unlock()
        return nil
    }
    c.openFilesMu.Unlock()

    // Read file content
    content, err := os.ReadFile(filepath)
    if err != nil {
        return fmt.Errorf("error reading file: %w", err)
    }

    params := protocol.DidOpenTextDocumentParams{
        TextDocument: protocol.TextDocumentItem{
            URI:        protocol.DocumentURI(uri),
            LanguageID: DetectLanguageID(uri),
            Version:    1,
            Text:       string(content),
        },
    }

    if err := c.Notify(ctx, "textDocument/didOpen", params); err != nil {
        return err
    }

    // Track open file
    c.openFilesMu.Lock()
    c.openFiles[uri] = &OpenFileInfo{
        Version: 1,
        URI:     protocol.DocumentURI(uri),
    }
    c.openFilesMu.Unlock()

    return nil
}
```

This process involves detecting the language ID from the file extension, reading the file content, and sending the notification with proper versioning.

### textDocument/completion Handling
Code completion is implemented through the `Completion()` method in `methods.go`:

```mermaid
sequenceDiagram
participant Editor as "TUI Editor"
participant LSPClient as "LSP Client"
participant LanguageServer as "Language Server"
Editor->>LSPClient : Request completion at position
LSPClient->>LanguageServer : textDocument/completion request
LanguageServer-->>LSPClient : Return completion items
LSPClient-->>Editor : Display completion suggestions
Editor->>LSPClient : Request resolve for selected item
LSPClient->>LanguageServer : completionItem/resolve request
LanguageServer-->>LSPClient : Return detailed information
LSPClient-->>Editor : Show detailed completion info
```

**Diagram sources**
- [methods.go](file://internal/lsp/methods.go#L350-L370)
- [handlers.go](file://internal/lsp/handlers.go)

**Section sources**
- [methods.go](file://internal/lsp/methods.go#L350-L370)

The completion flow supports both basic completion and lazy resolution of additional details through the `ResolveCompletionItem()` method, optimizing performance by only fetching detailed information when needed.

### textDocument/publishDiagnostics Handling
Diagnostic reporting is handled through the `HandleDiagnostics()` function in `handlers.go`:

```go
func HandleDiagnostics(client *Client, params json.RawMessage) {
    var diagParams protocol.PublishDiagnosticsParams
    if err := json.Unmarshal(params, &diagParams); err != nil {
        slog.Error("Error unmarshaling diagnostics params", "error", err)
        return
    }

    client.diagnosticsMu.Lock()
    client.diagnostics[diagParams.URI] = diagParams.Diagnostics

    // Calculate total diagnostic count
    totalCount := 0
    for _, diagnostics := range client.diagnostics {
        totalCount += len(diagnostics)
    }
    client.diagnosticsMu.Unlock()

    // Trigger callback if set
    if client.onDiagnosticsChanged != nil {
        client.onDiagnosticsChanged(client.name, totalCount)
    }
}
```

This handler processes incoming diagnostic notifications, updates the internal diagnostics cache, and triggers the registered callback to notify the UI of changes.

**Section sources**
- [handlers.go](file://internal/lsp/handlers.go#L50-L70)

## LSP Server Auto-Discovery and Configuration
LSP server configuration is managed through the `lsp` section in Crush's configuration system. The architecture supports multiple language servers with flexible configuration options.

### Configuration Structure
The LSP configuration is defined in `config.go` and allows users to specify:
- **Command**: The executable name or path to the LSP server
- **Args**: Command-line arguments for the server
- **FileTypes**: List of file extensions the server should handle
- **Environment Variables**: Additional environment variables to pass to the server

```json
{
  "lsp": {
    "gopls": {
      "command": "gopls",
      "args": ["-v"],
      "fileTypes": [".go"],
      "env": {
        "GOFLAGS": "-mod=readonly"
      }
    },
    "tsserver": {
      "command": "typescript-language-server",
      "args": ["--stdio"],
      "fileTypes": [".ts", ".tsx", ".js", ".jsx"]
    }
  }
}
```

### Server Auto-Discovery
The system automatically detects and initializes appropriate LSP servers based on file types. When a file is opened, Crush:
1. Determines the language ID from the file extension
2. Finds all configured LSP servers that handle that file type
3. Starts the server if not already running
4. Sends the `textDocument/didOpen` notification

The `HandlesFile()` method in `client.go` implements this logic:

```go
func (c *Client) HandlesFile(path string) bool {
    if len(c.fileTypes) == 0 {
        return true // Handle all files if no types specified
    }

    name := strings.ToLower(filepath.Base(path))
    for _, filetype := range c.fileTypes {
        suffix := strings.ToLower(filetype)
        if !strings.HasPrefix(suffix, ".") {
            suffix = "." + suffix
        }
        if strings.HasSuffix(name, suffix) {
            return true
        }
    }
    return false
}
```

**Section sources**
- [client.go](file://internal/lsp/client.go#L400-L420)
- [config/config.go](file://internal/config/config.go)

## Diagnostic Integration and Inline Error Reporting in TUI
Crush integrates LSP diagnostics directly into its terminal user interface, providing real-time feedback on code quality and errors.

### Diagnostic Architecture
The diagnostic system follows this flow:
1. LSP server sends `textDocument/publishDiagnostics` notifications
2. `HandleDiagnostics()` processes and stores diagnostics
3. Callback notifies TUI components of changes
4. TUI renders inline error indicators and diagnostic panels

```mermaid
flowchart TD
A[LSP Server] --> |publishDiagnostics| B[HandleDiagnostics]
B --> C[Update Diagnostics Cache]
C --> D[Trigger onDiagnosticsChanged]
D --> E[TUI Component]
E --> F[Render Inline Errors]
E --> G[Update Status Bar]
E --> H[Show Diagnostic Panel]
```

**Diagram sources**
- [handlers.go](file://internal/lsp/handlers.go#L50-L70)
- [client.go](file://internal/lsp/client.go#L150-L160)

**Section sources**
- [handlers.go](file://internal/lsp/handlers.go#L50-L70)

### TUI Implementation
The TUI components in `internal/tui/components/lsp/lsp.go` render diagnostics using:
- **Inline indicators**: Symbols in the gutter showing error/warning locations
- **Underline styling**: Colored underlines for error spans
- **Status bar**: Summary of total errors and warnings
- **Diagnostic panel**: Detailed list of all issues with file locations

The system uses the `GetFileDiagnostics()` method to retrieve diagnostics for a specific file and maps them to visual elements in the editor interface.

## Code Completion and Hover Support
Crush provides intelligent code completion and hover documentation through LSP integration.

### Code Completion
The completion system supports:
- **Context-aware suggestions**: Variables, functions, types based on scope
- **Snippet support**: Template expansions with tab stops
- **Commit characters**: Automatic triggering on characters like `.` or `(`

The `Completion()` method returns either `CompletionItem` objects or a `CompletionList`, with support for lazy resolution of detailed information through `ResolveCompletionItem()`.

### Hover Support
Hover functionality is implemented through the `Hover()` method:

```go
func (c *Client) Hover(ctx context.Context, params protocol.HoverParams) (protocol.Hover, error) {
    var result protocol.Hover
    err := c.Call(ctx, "textDocument/hover", params, &result)
    return result, err
}
```

When a user hovers over code, Crush:
1. Sends `textDocument/hover` request with position
2. Receives hover information with contents and range
3. Renders formatted documentation in a popup
4. Supports multiple content formats (plaintext, markdown)

The hover content typically includes:
- Function/method signatures
- Type information
- Documentation comments
- Parameter descriptions

**Section sources**
- [methods.go](file://internal/lsp/methods.go#L375-L385)

## Language Detection and Server Mapping in language.go
The `language.go` file contains the `DetectLanguageID()` function that maps file extensions to LSP language identifiers.

```go
func DetectLanguageID(uri string) protocol.LanguageKind {
    ext := strings.ToLower(filepath.Ext(uri))
    switch ext {
    case ".go":
        return protocol.LangGo
    case ".rs":
        return protocol.LangRust
    case ".py":
        return protocol.LangPython
    case ".ts":
        return protocol.LangTypeScript
    case ".tsx":
        return protocol.LangTypeScriptReact
    // ... other cases
    default:
        return protocol.LanguageKind("") // Unknown language
    }
}
```

This function supports over 50 programming languages and configuration file types. The mapping is comprehensive and includes:
- **Common extensions**: `.js`, `.html`, `.css`
- **Language variants**: `.jsx`, `.tsx`, `.c++`
- **Configuration files**: `.json`, `.yaml`, `.toml`
- **Markup languages**: `.md`, `.tex`, `.xml`

The language detection is used by both the LSP client and syntax highlighting system, ensuring consistent language identification across the application.

**Section sources**
- [language.go](file://internal/lsp/language.go#L10-L130)

## LSP Message Flow from Server to UI
The complete message flow from LSP server to UI involves multiple components working together:

```mermaid
sequenceDiagram
participant Server as "LSP Server"
participant Transport as "Transport Layer"
participant Client as "LSP Client"
participant Handlers as "Notification Handlers"
participant TUI as "TUI Components"
Server->>Transport : JSON-RPC message
Transport->>Client : Parse message
Client->>Handlers : Dispatch notification
alt Diagnostic Message
Handlers->>Client : Update diagnostics cache
Client->>TUI : Notify diagnostics changed
TUI->>TUI : Render inline errors
else Completion Request
Client->>Server : Forward completion request
Server->>Client : Return completion items
Client->>TUI : Provide completions
TUI->>TUI : Show completion menu
else Hover Request
Client->>Server : Forward hover request
Server->>Client : Return hover info
Client->>TUI : Provide hover content
TUI->>TUI : Show hover popup
end
```

**Diagram sources**
- [client.go](file://internal/lsp/client.go)
- [handlers.go](file://internal/lsp/handlers.go)
- [methods.go](file://internal/lsp/methods.go)

**Section sources**
- [client.go](file://internal/lsp/client.go)
- [handlers.go](file://internal/lsp/handlers.go)

The flow demonstrates how Crush maintains a clean separation between protocol handling, business logic, and UI presentation while enabling rich interactive features.

## Performance Considerations for Large Projects and Multiple LSP Instances
Crush implements several performance optimizations for handling large projects and multiple LSP instances:

### Resource Management
- **Lazy initialization**: LSP servers start only when needed
- **Connection pooling**: Reuses server instances across sessions
- **Memory-efficient caching**: Stores only essential diagnostic data
- **Rate limiting**: Prevents excessive message processing

### Large Project Optimization
- **Selective file opening**: Only opens files that match server file types
- **Background processing**: Runs LSP communication in goroutines
- **Incremental updates**: Uses versioned text documents for efficient change notification
- **Timeout handling**: Implements context timeouts for all LSP operations

### Multiple LSP Instance Management
Crush can manage multiple LSP servers simultaneously:
- **Isolated communication**: Each server has independent stdin/stdout pipes
- **Concurrent processing**: Multiple servers operate in parallel
- **Resource monitoring**: Tracks server health and responsiveness
- **Error isolation**: Failures in one server don't affect others

The `WaitForServerReady()` method includes specialized initialization for different server types, improving startup performance:

```go
func (c *Client) WaitForServerReady(ctx context.Context) error {
    // Special handling for TypeScript servers
    if serverType == ServerTypeTypeScript {
        c.openKeyConfigFiles(ctx)
        c.openTypeScriptFiles(ctx, workDir)
    }
    // ... polling logic
}
```

This ensures servers like `tsserver` have the necessary context to initialize quickly.

**Section sources**
- [client.go](file://internal/lsp/client.go#L200-L350)

## Configuration Examples for Popular Servers like rust-analyzer and tsserver
Here are configuration examples for popular LSP servers:

### rust-analyzer Configuration
```json
{
  "lsp": {
    "rust-analyzer": {
      "command": "rust-analyzer",
      "args": [],
      "fileTypes": [".rs"],
      "env": {
        "RUST_BACKTRACE": "1"
      }
    }
  }
}
```

### tsserver Configuration
```json
{
  "lsp": {
    "typescript": {
      "command": "typescript-language-server",
      "args": ["--stdio"],
      "fileTypes": [".ts", ".tsx", ".js", ".jsx"],
      "env": {
        "NODE_OPTIONS": "--max-old-space-size=4096"
      }
    }
  }
}
```

### gopls Configuration
```json
{
  "lsp": {
    "gopls": {
      "command": "gopls",
      "args": ["-remote.debug=localhost:6060"],
      "fileTypes": [".go"],
      "env": {
        "GOFLAGS": "-mod=readonly"
      }
    }
  }
}
```

### pyright Configuration
```json
{
  "lsp": {
    "pyright": {
      "command": "pyright-langserver",
      "args": ["--stdio"],
      "fileTypes": [".py"],
      "env": {
        "PYRIGHT_PYTHON_PATH": "/usr/bin/python3"
      }
    }
  }
}
```

These configurations demonstrate how to set up common language servers with appropriate commands, arguments, and file type mappings.

**Section sources**
- [config/config.go](file://internal/config/config.go)

## Limitations and Fallback Strategies when LSP is Unavailable
Crush implements several fallback strategies when LSP functionality is unavailable:

### Limitations
- **Server startup failures**: Some LSP servers may fail to start due to missing dependencies
- **Performance issues**: Large projects may experience slow response times
- **Protocol incompatibility**: Servers may not fully implement the LSP specification
- **Resource constraints**: Memory or CPU limitations may affect server performance

### Fallback Strategies
1. **Graceful degradation**: Editor continues to function without LSP features
2. **Error logging**: Detailed logs help diagnose server issues
3. **Retry mechanism**: Automatically retries failed server initialization
4. **Health monitoring**: Detects unresponsive servers and attempts restart
5. **Configuration validation**: Validates LSP configuration before startup

When an LSP server fails, Crush:
- Continues basic editing functionality
- Disables advanced features like completion and diagnostics
- Displays status messages indicating LSP is unavailable
- Allows manual restart through configuration changes

The system uses atomic state tracking to monitor server health and provides clear feedback to users about the availability of language intelligence features.

**Section sources**
- [client.go](file://internal/lsp/client.go#L150-L200)
- [handlers.go](file://internal/lsp/handlers.go)
# LSP Client Architecture

<cite>
**Referenced Files in This Document**   
- [client.go](file://internal/lsp/client.go)
- [transport.go](file://internal/lsp/transport.go)
- [protocol.go](file://internal/lsp/protocol.go)
- [handlers.go](file://internal/lsp/handlers.go)
- [language.go](file://internal/lsp/language.go)
- [lsp.go](file://internal/app/lsp.go)
- [lsp_events.go](file://internal/app/lsp_events.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Client Lifecycle Management](#client-lifecycle-management)
7. [Transport Layer and Message Serialization](#transport-layer-and-message-serialization)
8. [Session Binding and Event Propagation](#session-binding-and-event-propagation)
9. [Error Recovery and Reconnection Strategies](#error-recovery-and-reconnection-strategies)
10. [Concurrency and Goroutine Management](#concurrency-and-goroutine-management)
11. [Performance and Memory Optimization](#performance-and-memory-optimization)

## Introduction
This document provides a comprehensive architectural overview of the LSP (Language Server Protocol) client implementation in the Crush application. The LSP client enables rich language features such as diagnostics, code completion, and refactoring by communicating with external language servers using the JSON-RPC protocol over stdio. The architecture emphasizes resilience, concurrency, and integration with the application's pub/sub system for real-time event propagation.

## Project Structure
The LSP functionality is organized under the `internal/lsp` directory, with supporting components in `internal/app`. The modular structure separates concerns such as transport, protocol handling, client lifecycle, and event management.

```mermaid
graph TB
subgraph "LSP Module"
Client[Client]
Transport[transport.go]
Protocol[protocol.go]
Handlers[handlers.go]
Language[language.go]
Watcher[watcher]
end
subgraph "Application Layer"
AppLSP[lsp.go]
LSPEvents[lsp_events.go]
end
Client --> Transport
Client --> Protocol
Client --> Handlers
Client --> Language
AppLSP --> Client
AppLSP --> Watcher
LSPEvents --> Client
```

**Diagram sources**
- [client.go](file://internal/lsp/client.go)
- [transport.go](file://internal/lsp/transport.go)
- [lsp.go](file://internal/app/lsp.go)

**Section sources**
- [client.go](file://internal/lsp/client.go#L1-L850)
- [lsp.go](file://internal/app/lsp.go#L1-L130)

## Core Components
The LSP client architecture consists of several core components:
- **Client**: Manages the lifecycle of an LSP server process and handles bidirectional communication.
- **Transport**: Implements the LSP message framing protocol over stdio.
- **Protocol**: Defines JSON-RPC message structures and serialization.
- **Handlers**: Processes incoming server requests and notifications.
- **App Integration**: Binds LSP clients to application sessions and propagates events.

These components work together to provide a robust interface between Crush and external language servers.

**Section sources**
- [client.go](file://internal/lsp/client.go#L1-L850)
- [transport.go](file://internal/lsp/transport.go#L1-L276)
- [protocol.go](file://internal/lsp/protocol.go#L1-L49)

## Architecture Overview
The LSP client architecture follows a layered design with clear separation between transport, protocol, and application logic. The client communicates with language servers via stdio using JSON-RPC 2.0 with LSP-specific message framing.

```mermaid
graph TB
App[Crush Application]
LSPClient[LSP Client]
TransportLayer[Transport Layer]
Stdio[Stdin/Stdout]
LanguageServer[External Language Server]
App --> |Initialize| LSPClient
LSPClient --> |Serialize| TransportLayer
TransportLayer --> |Write| Stdio
Stdio --> |Send| LanguageServer
LanguageServer --> |Response| Stdio
Stdio --> |Read| TransportLayer
TransportLayer --> |Parse| LSPClient
LSPClient --> |Notify| App
subgraph "Internal Components"
LSPClient --> Handlers[Request/Notification Handlers]
LSPClient --> Diagnostics[Diagnostics Cache]
LSPClient --> State[Server State Management]
end
```

**Diagram sources**
- [client.go](file://internal/lsp/client.go#L1-L850)
- [transport.go](file://internal/lsp/transport.go#L1-L276)

## Detailed Component Analysis

### Client Implementation
The `Client` struct manages the entire lifecycle of a language server process, including startup, communication, and shutdown.

```mermaid
classDiagram
class Client {
+Cmd *exec.Cmd
+name string
+fileTypes []string
+stdin io.WriteCloser
+stdout *bufio.Reader
+stderr io.ReadCloser
+nextID atomic.Int32
+handlers map[int32]chan *Message
+notificationHandlers map[string]NotificationHandler
+serverRequestHandlers map[string]ServerRequestHandler
+diagnostics map[DocumentURI][]Diagnostic
+openFiles map[string]*OpenFileInfo
+serverState atomic.Value
+NewClient(ctx, name, config) (*Client, error)
+InitializeLSPClient(ctx, workspaceDir) (*InitializeResult, error)
+Call(ctx, method, params, result) error
+Notify(ctx, method, params) error
+OpenFile(ctx, filepath) error
+CloseFile(ctx, filepath) error
+Close() error
+WaitForServerReady(ctx) error
+GetServerState() ServerState
+SetServerState(state ServerState)
+HandlesFile(path string) bool
}
class Message {
+JSONRPC string
+ID int32
+Method string
+Params json.RawMessage
+Result json.RawMessage
+Error *ResponseError
}
class ResponseError {
+Code int
+Message string
}
Client --> Message : "sends/receives"
Client --> ResponseError : "uses"
```

**Diagram sources**
- [client.go](file://internal/lsp/client.go#L1-L850)

**Section sources**
- [client.go](file://internal/lsp/client.go#L1-L850)

### Transport Layer
The transport layer implements the LSP message framing protocol, which uses HTTP-like headers to specify message length followed by JSON-RPC content.

```mermaid
sequenceDiagram
participant Client
participant Transport
participant Server
Client->>Transport : Call("textDocument/completion", params)
Transport->>Transport : Serialize request to JSON
Transport->>Transport : Format : "Content-Length : N\r\n\r\n{json}"
Transport->>Server : Write to stdin
Server->>Transport : Write response to stdout
Transport->>Transport : Read headers to get Content-Length
Transport->>Transport : Read exactly N bytes
Transport->>Transport : Parse JSON to Message
Transport->>Client : Return response via channel
```

**Diagram sources**
- [transport.go](file://internal/lsp/transport.go#L1-L276)

**Section sources**
- [transport.go](file://internal/lsp/transport.go#L1-L276)

## Client Lifecycle Management
The LSP client manages the complete lifecycle of language server processes, from initialization to graceful shutdown.

### Initialization Process
When a new LSP client is created, it:
1. Launches the language server process using `exec.CommandContext`
2. Sets up stdio pipes for bidirectional communication
3. Starts the message handling loop in a goroutine
4. Initializes the server with `initialize` request
5. Sends `initialized` notification
6. Registers request and notification handlers

```go
func NewClient(ctx context.Context, name string, config config.LSPConfig) (*Client, error) {
    cmd := exec.CommandContext(ctx, config.Command, config.Args...)
    // Setup pipes
    stdin, _ := cmd.StdinPipe()
    stdout, _ := cmd.StdoutPipe()
    stderr, _ := cmd.StderrPipe()
    
    client := &Client{ /* initialize fields */ }
    
    // Start server
    if err := cmd.Start(); err != nil {
        return nil, err
    }
    
    // Handle stderr
    go func() { /* log stderr */ }()
    
    // Start message loop
    go func() { client.handleMessages() }()
    
    return client, nil
}
```

### Server Readiness Detection
The client implements a sophisticated readiness detection mechanism that:
- Detects server type based on command path
- Opens key configuration files (e.g., go.mod, tsconfig.json)
- Sends ping requests appropriate to server type
- Uses different strategies for different language servers

```mermaid
flowchart TD
Start([Start]) --> DetectType["Detect Server Type"]
DetectType --> OpenConfig["Open Key Config Files"]
OpenConfig --> Ping["Send Ping Request"]
Ping --> Success{Success?}
Success --> |Yes| Ready([Server Ready])
Success --> |No| Wait["Wait 500ms"]
Wait --> Ping
Start --> Timeout["Timeout after 30s?"]
Timeout --> |Yes| Error([Server Error])
Timeout --> |No| Ping
```

**Section sources**
- [client.go](file://internal/lsp/client.go#L300-L500)

## Transport Layer and Message Serialization
The transport layer handles the low-level details of LSP communication over stdio.

### Message Framing
LSP messages are framed using the format:
```
Content-Length: <length>\r\n
\r\n
<JSON-RPC message>
```

The `WriteMessage` function implements this:
```go
func WriteMessage(w io.Writer, msg *Message) error {
    data, _ := json.Marshal(msg)
    fmt.Fprintf(w, "Content-Length: %d\r\n\r\n", len(data))
    w.Write(data)
    return nil
}
```

### Message Handling Loop
The `handleMessages` method runs in a goroutine and processes incoming messages:
- Requests from server: handled by registered request handlers
- Notifications: dispatched to notification handlers
- Responses: delivered to waiting channels by request ID

```mermaid
flowchart TD
A([Read Message]) --> B{Has Method and ID?}
B --> |Yes| C[Server Request]
C --> D[Look up handler]
D --> E[Execute handler]
E --> F[Send response]
B --> |No| G{Has Method only?}
G --> |Yes| H[Notification]
H --> I[Look up handler]
I --> J[Execute handler in goroutine]
G --> |No| K{Has ID only?}
K --> |Yes| L[Response]
L --> M[Find waiting channel]
M --> N[Send response]
N --> A
```

**Section sources**
- [transport.go](file://internal/lsp/transport.go#L1-L276)

## Session Binding and Event Propagation
LSP clients are bound to Crush sessions and integrated with the pub/sub system for event propagation.

### App Layer Integration
The `App` struct manages multiple LSP clients and binds them to the application session:

```go
func (app *App) initLSPClients(ctx context.Context) {
    for name, clientConfig := range app.config.LSP {
        go app.createAndStartLSPClient(ctx, name, clientConfig)
    }
}
```

### Event System
The LSP system uses a pub/sub broker to propagate events:
- State changes (starting, ready, error)
- Diagnostic count updates
- Server messages

```mermaid
graph LR
Client[LSP Client] --> |updateLSPState| Broker[Pub/Sub Broker]
Client --> |updateLSPDiagnostics| Broker
Broker --> Subscriber1[UI Component]
Broker --> Subscriber2[Status Bar]
Broker --> Subscriber3[Log System]
```

**Section sources**
- [lsp.go](file://internal/app/lsp.go#L1-L130)
- [lsp_events.go](file://internal/app/lsp_events.go#L1-L103)

## Error Recovery and Reconnection Strategies
The architecture includes robust error recovery mechanisms.

### Client Restart Mechanism
When an LSP client fails, the system attempts to restart it:

```go
func (app *App) restartLSPClient(ctx context.Context, name string) {
    // Get original config
    clientConfig, exists := app.config.LSP[name]
    if !exists { return }
    
    // Clean up old client
    if oldClient, exists := app.LSPClients[name]; exists {
        delete(app.LSPClients, name)
        oldClient.Shutdown(shutdownCtx)
    }
    
    // Create new client
    app.createAndStartLSPClient(ctx, name, clientConfig)
}
```

The restart process is triggered by:
- Panic recovery in the message handler
- Explicit error conditions
- Server process termination

### Graceful Shutdown
The `Close` method implements graceful shutdown:
1. Attempts to close all open files
2. Closes stdin to signal server
3. Waits for process exit with timeout
4. Kills process if timeout occurs

```go
func (c *Client) Close() error {
    c.CloseAllFiles(ctx)
    c.stdin.Close()
    // Wait with timeout, then kill
}
```

**Section sources**
- [client.go](file://internal/lsp/client.go#L200-L250)
- [lsp.go](file://internal/app/lsp.go#L100-L130)

## Concurrency and Goroutine Management
The LSP client uses goroutines strategically to handle concurrent operations.

### Goroutine Usage
- **Message handling loop**: One goroutine per client for reading messages
- **Notification handling**: Goroutines for executing notification handlers
- **Client initialization**: One goroutine per client
- **Workspace watching**: One goroutine per client

### Synchronization
The client uses appropriate synchronization primitives:
- `sync.RWMutex` for handlers and notification maps
- `atomic.Value` for server state
- `atomic.Int32` for request ID counter
- Channel-based synchronization for request responses

```go
// Response handling with channels
ch := make(chan *Message, 1)
c.handlersMu.Lock()
c.handlers[id] = ch
c.handlersMu.Unlock()
defer func() { delete(c.handlers, id) }()

// Send request
WriteMessage(c.stdin, msg)

// Wait for response
select {
case <-ctx.Done(): return ctx.Err()
case resp := <-ch: processResponse(resp)
}
```

**Section sources**
- [client.go](file://internal/lsp/client.go#L1-L850)
- [transport.go](file://internal/lsp/transport.go#L1-L276)

## Performance and Memory Optimization
The implementation includes several performance optimizations.

### Memory Usage
- **Diagnostics cache**: Maps URIs to diagnostic arrays
- **Open files tracking**: Prevents duplicate file opening
- **Handler maps**: Efficient lookup by method name and request ID

### Optimization Strategies
- **Lazy file opening**: Files are only opened when needed
- **Batched operations**: Diagnostics are processed in batches
- **Efficient string handling**: Uses `strings.Builder` and avoids unnecessary allocations
- **Connection pooling**: Reuses client instances when possible

### Performance Monitoring
The system includes debug logging that can be enabled to monitor:
- Message send/receive times
- Handler execution times
- Memory usage patterns
- Connection states

```go
if cfg.Options.DebugLSP {
    slog.Debug("Sending message to server", "method", msg.Method, "id", msg.ID)
}
```

**Section sources**
- [client.go](file://internal/lsp/client.go#L1-L850)
- [transport.go](file://internal/lsp/transport.go#L1-L276)
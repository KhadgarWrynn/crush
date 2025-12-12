# LSP Protocol Handling

<cite>
**Referenced Files in This Document**   
- [client.go](file://internal/lsp/client.go)
- [handlers.go](file://internal/lsp/handlers.go)
- [methods.go](file://internal/lsp/methods.go)
- [protocol.go](file://internal/lsp/protocol.go)
- [transport.go](file://internal/lsp/transport.go)
- [interface.go](file://internal/lsp/protocol/interface.go)
- [tsprotocol.go](file://internal/lsp/protocol/tsprotocol.go)
- [lsp.go](file://internal/app/lsp.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Core LSP Method Implementation](#core-lsp-method-implementation)
3. [Message Routing and Transport](#message-routing-and-transport)
4. [LSP Service Contracts and TypeScript Extensions](#lsp-service-contracts-and-typescript-extensions)
5. [Parameter Parsing and Response Formatting](#parameter-parsing-and-response-formatting)
6. [Version Compatibility and Capability Handling](#version-compatibility-and-capability-handling)
7. [Extensibility for Future LSP Methods](#extensibility-for-future-lsp-methods)
8. [Conclusion](#conclusion)

## Introduction
The Crush application implements the Language Server Protocol (LSP) to provide intelligent code editing features such as diagnostics, completions, and hover information. This document details the implementation of core LSP methods, the routing mechanism for JSON-RPC messages, and the architecture that enables seamless integration with language servers. The system is designed to handle multiple LSP clients concurrently, each managing specific file types and providing rich language features through standardized protocol interactions.

**Section sources**
- [lsp.go](file://internal/app/lsp.go#L14-L86)

## Core LSP Method Implementation
The Crush LSP implementation handles essential notification methods including textDocument/didOpen, textDocument/didChange, and textDocument/publishDiagnostics. The `Client` struct in the LSP package manages state for each language server connection, maintaining diagnostic caches, open file tracking, and request/response handling through atomic operations and mutex-protected data structures. When a document is opened, the `DidOpen` method sends a notification to the language server with document content and version information. Subsequent changes are communicated via `DidChange` notifications that include incremental or full content updates.

The `HandleDiagnostics` function processes incoming publishDiagnostics notifications from language servers, updating the client's diagnostic cache and triggering UI updates through registered callbacks. This handler unmarshals the diagnostic parameters, stores them indexed by document URI, calculates the total diagnostic count across all documents, and invokes the diagnostics changed callback if configured. For workspace configuration requests, the handler returns an empty configuration response, while capability registration is handled by parsing registration parameters and storing file watcher configurations for later use.

**Section sources**
- [client.go](file://internal/lsp/client.go#L24-L64)
- [handlers.go](file://internal/lsp/handlers.go#L97-L118)
- [handlers.go](file://internal/lsp/handlers.go#L14-L16)
- [handlers.go](file://internal/lsp/handlers.go#L18-L47)

## Message Routing and Transport
The LSP message routing system in Crush follows the JSON-RPC 2.0 specification with the standard Content-Length header framing. The `transport.go` file implements the core messaging infrastructure with `WriteMessage` and `ReadMessage` functions that handle the LSP transport protocol. `WriteMessage` serializes JSON-RPC messages with proper Content-Length headers, while `ReadMessage` parses incoming messages by first reading headers to determine content length, then reading the specified number of bytes for message content.

The `handleMessages` method implements the central message dispatch loop, processing three types of messages: server-to-client requests (with both method and ID), notifications (with method but no ID), and responses to client requests (with ID but no method). For incoming requests from the server, the system looks up the appropriate handler in the `serverRequestHandlers` map, executes it, and sends back a properly formatted response. Notifications are dispatched to registered handlers in goroutines to prevent blocking the main message loop. Client-initiated request responses are routed through a map of response channels indexed by request ID, allowing concurrent requests to be properly correlated with their responses.

```mermaid
flowchart TD
A[Incoming Message] --> B{Message Type?}
B --> |Request| C[Look up Handler]
C --> D[Execute Handler]
D --> E[Send Response]
B --> |Notification| F[Dispatch to Handler]
F --> G[Process Async]
B --> |Response| H[Find Response Channel]
H --> I[Send to Waiting Goroutine]
E --> J[Message Loop]
G --> J
I --> J
```

**Diagram sources **
- [transport.go](file://internal/lsp/transport.go#L92-L186)

**Section sources**
- [transport.go](file://internal/lsp/transport.go#L15-L37)
- [transport.go](file://internal/lsp/transport.go#L40-L89)
- [transport.go](file://internal/lsp/transport.go#L92-L186)

## LSP Service Contracts and TypeScript Extensions
The LSP protocol implementation in Crush uses the `interface.go` file to define service contracts through Go interfaces that represent LSP capabilities. The `WorkspaceSymbolResult` interface provides a unified way to handle different symbol types returned by workspace symbol searches, with implementations for both `WorkspaceSymbol` and `SymbolInformation` types. Similarly, the `DocumentSymbolResult` interface abstracts over document symbol representations, allowing consistent processing of symbol search results regardless of their underlying type.

The `tsprotocol.go` file contains TypeScript-specific extensions to the LSP protocol, defining types and capabilities that enhance the editing experience for TypeScript and JavaScript files. These extensions include support for features like semantic tokens, inlay hints, and call hierarchy navigation. The protocol definitions follow the LSP specification version 3.17.0, with proper JSON tags and type definitions that ensure compatibility with standard LSP clients and servers. The interface system enables polymorphic handling of LSP responses while maintaining type safety through Go's interface mechanism.

**Section sources**
- [interface.go](file://internal/lsp/protocol/interface.go#L5-L118)
- [tsprotocol.go](file://internal/lsp/protocol/tsprotocol.go#L1-L800)

## Parameter Parsing and Response Formatting
The LSP client implementation in Crush handles parameter parsing and response formatting through the methods defined in `methods.go`. Each LSP method is implemented as a method on the `Client` struct that takes appropriately typed parameters and returns typed results. For example, the `Completion` method takes `CompletionParams` and returns an `Or_Result_textDocument_completion` type, which can represent either a `CompletionList` or an array of `CompletionItem` objects as defined by the LSP specification.

The `Call` method serves as the foundation for request-response interactions, generating unique request IDs, creating response channels, sending requests via `WriteMessage`, and waiting for responses on the appropriate channel. It handles error conditions including context cancellation and JSON unmarshaling errors, providing clear error messages for debugging. The `Notify` method implements one-way notifications without response handling, used for events like document opening and changes. Response formatting is handled automatically through Go's JSON marshaling, with the LSP message structure ensuring proper JSON-RPC 2.0 compliance.

```mermaid
sequenceDiagram
participant Client
participant Transport
participant Server
Client->>Transport : Call("textDocument/completion", params)
Transport->>Transport : Generate ID, Create Channel
Transport->>Server : Send Request (Content-Length + JSON)
Server->>Transport : Send Response
Transport->>Transport : Parse JSON, Find Channel
Transport->>Client : Return Result
```

**Diagram sources **
- [methods.go](file://internal/lsp/methods.go#L257-L261)
- [transport.go](file://internal/lsp/transport.go#L189-L250)
- [transport.go](file://internal/lsp/transport.go#L253-L269)

**Section sources**
- [methods.go](file://internal/lsp/methods.go#L257-L261)
- [methods.go](file://internal/lsp/methods.go#L511-L513)
- [methods.go](file://internal/lsp/methods.go#L517-L519)

## Version Compatibility and Capability Handling
The Crush LSP implementation maintains compatibility with the LSP specification through careful handling of optional capabilities and version differences. The client capabilities are defined in the protocol package, supporting features from LSP 3.16.0 and later, including call hierarchy, semantic tokens, and inlay hints. The system handles optional capabilities by checking for their presence in server responses and gracefully degrading functionality when unsupported features are requested.

The `tsprotocol.go` file includes support for proposed and experimental LSP features, allowing Crush to take advantage of cutting-edge language server capabilities while maintaining backward compatibility. The client negotiates capabilities during the initialize request and adjusts its behavior based on the server's reported capabilities. For example, if a server does not support semantic tokens, the client will fall back to simpler syntax highlighting mechanisms. The implementation follows the LSP specification's guidelines for capability registration and dynamic registration, allowing servers to register and unregister capabilities during the session.

**Section sources**
- [tsprotocol.go](file://internal/lsp/protocol/tsprotocol.go#L1-L800)

## Extensibility for Future LSP Methods
The Crush LSP architecture is designed for extensibility, allowing new LSP methods to be added with minimal changes to the core infrastructure. The handler registration system uses maps to store function pointers for both request handlers and notification handlers, enabling dynamic registration of new methods at runtime. The `RegisterFileWatchHandler` function demonstrates this extensibility pattern, allowing external code to register callbacks for specific events.

New LSP methods can be added by implementing the corresponding method on the `Client` struct in `methods.go` and ensuring the appropriate protocol types are defined in the protocol package. The JSON-RPC based transport layer automatically handles message framing and routing, requiring only the business logic implementation for new methods. The interface-based design of symbol results and other protocol extensions provides a clean abstraction layer that can be extended to support new LSP features without breaking existing code.

**Section sources**
- [handlers.go](file://internal/lsp/handlers.go#L65-L81)

## Conclusion
The LSP protocol handling in Crush provides a robust foundation for integrating language servers and delivering rich code editing features. The implementation follows the LSP specification closely while providing a clean, extensible architecture that supports both current and future protocol features. Through careful message routing, proper error handling, and thoughtful abstraction layers, the system enables seamless integration with various language servers, delivering a consistent and responsive editing experience across different programming languages.
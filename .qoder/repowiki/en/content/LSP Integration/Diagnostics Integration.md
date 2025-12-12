# Diagnostics Integration

<cite>
**Referenced Files in This Document**   
- [handlers.go](file://internal/lsp/handlers.go#L83-L119)
- [lsp.go](file://internal/tui/components/lsp/lsp.go#L17-L160)
- [diagnostics.go](file://internal/llm/tools/diagnostics.go#L262-L309)
- [renderer.go](file://internal/tui/components/chat/messages/renderer.go#L574-L590)
- [editor.go](file://internal/tui/components/chat/editor/editor.go#L1-L587)
- [status.go](file://internal/tui/components/core/status/status.go#L1-L110)
- [client.go](file://internal/lsp/client.go#L24-L64)
- [client.go](file://internal/lsp/client.go#L801-L806)
- [tsprotocol.go](file://internal/lsp/protocol/tsprotocol.go#L1423-L1455)
- [tsprotocol.go](file://internal/lsp/protocol/tsprotocol.go#L4263-L4272)
- [permission.go](file://internal/permission/permission.go#L1-L235)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [LSP Diagnostics Processing](#lsp-diagnostics-processing)
3. [Data Flow from LSP to UI](#data-flow-from-lsp-to-ui)
4. [Diagnostic Filtering and Grouping](#diagnostic-filtering-and-grouping)
5. [UI Rendering Components](#ui-rendering-components)
6. [Diagnostic Range Mapping](#diagnostic-range-mapping)
7. [Performance Considerations](#performance-considerations)
8. [Troubleshooting Diagnostic Issues](#troubleshooting-diagnostic-issues)
9. [Permission System Integration](#permission-system-integration)
10. [Conclusion](#conclusion)

## Introduction
This document details the integration of LSP (Language Server Protocol) diagnostics within the application, focusing on how diagnostic notifications are processed and rendered in the user interface. The system handles diagnostic information from language servers, processes it through various components, and displays it in multiple UI elements including inline indicators, status bars, and chat interfaces. The integration includes sophisticated filtering, grouping, and rendering mechanisms to provide developers with clear and actionable feedback about their code.

## LSP Diagnostics Processing

The LSP diagnostics processing begins with the `HandleDiagnostics` function in the LSP package, which receives `publishDiagnostics` notifications from language servers. This function unmarshals the diagnostic parameters and stores them in the client's diagnostic cache, maintaining a mapping of document URIs to their respective diagnostic arrays. The processing includes calculating the total diagnostic count across all files and triggering a callback to notify interested components of diagnostic changes.

```mermaid
sequenceDiagram
participant LSPServer as LSP Server
participant Handlers as handlers.go
participant Client as Client
participant Callback as onDiagnosticsChanged
LSPServer->>Handlers : publishDiagnostics notification
Handlers->>Handlers : Unmarshal params
Handlers->>Client : Store diagnostics in cache
Handlers->>Handlers : Calculate total count
Handlers->>Callback : Trigger onDiagnosticsChanged
```

**Diagram sources**
- [handlers.go](file://internal/lsp/handlers.go#L83-L119)
- [client.go](file://internal/lsp/client.go#L24-L64)

**Section sources**
- [handlers.go](file://internal/lsp/handlers.go#L83-L119)
- [client.go](file://internal/lsp/client.go#L24-L64)

## Data Flow from LSP to UI

The data flow for diagnostics begins with the LSP server sending diagnostic notifications, which are processed by the `HandleDiagnostics` function. These diagnostics are stored in the client's diagnostic cache and made accessible through the `GetDiagnostics` method. The TUI components retrieve this diagnostic information and transform it into UI-visible elements. The flow includes multiple stages of data transformation from raw LSP protocol objects to rendered UI components.

```mermaid
flowchart TD
A[LSP Server] --> B[HandleDiagnostics]
B --> C[Client Diagnostic Cache]
C --> D[GetDiagnostics]
D --> E[TUI Components]
E --> F[Status Bar Indicators]
E --> G[Inline Error Display]
E --> H[Chat Interface]
```

**Diagram sources**
- [handlers.go](file://internal/lsp/handlers.go#L83-L119)
- [client.go](file://internal/lsp/client.go#L801-L806)
- [lsp.go](file://internal/tui/components/lsp/lsp.go#L17-L160)

**Section sources**
- [handlers.go](file://internal/lsp/handlers.go#L83-L119)
- [client.go](file://internal/lsp/client.go#L801-L806)
- [lsp.go](file://internal/tui/components/lsp/lsp.go#L17-L160)

## Diagnostic Filtering and Grouping

Diagnostic messages are filtered and grouped by file and severity level through the `RenderLSPList` function in the LSP component. This function processes diagnostics from all LSP clients, categorizing them by severity levels including error, warning, hint, and information. The grouping mechanism counts diagnostics of each severity type and displays them with appropriate icons and color coding in the UI.

```mermaid
flowchart TD
A[Raw Diagnostics] --> B{Filter by File}
B --> C[File 1 Diagnostics]
B --> D[File 2 Diagnostics]
B --> E[File N Diagnostics]
C --> F{Group by Severity}
D --> F
E --> F
F --> G[Errors]
F --> H[Warnings]
F --> I[Hints]
F --> J[Information]
G --> K[Count and Display]
H --> K
I --> K
J --> K
```

**Diagram sources**
- [lsp.go](file://internal/tui/components/lsp/lsp.go#L84-L116)
- [tsprotocol.go](file://internal/lsp/protocol/tsprotocol.go#L1423-L1455)

**Section sources**
- [lsp.go](file://internal/tui/components/lsp/lsp.go#L84-L116)

## UI Rendering Components

The UI rendering components transform diagnostic data into visual indicators across multiple interface elements. The status bar displays summary information with severity-based icons, while the chat interface incorporates diagnostic information through specialized renderers. Inline error display is implemented through syntax highlighting and positioning mechanisms that map diagnostic ranges to source code locations.

```mermaid
classDiagram
class StatusComponent {
+RenderStatus()
+ShowErrorIndicator()
+ShowWarningIndicator()
}
class ChatComponent {
+RenderDiagnostics()
+DisplayInlineErrors()
+ShowDiagnosticSummary()
}
class EditorComponent {
+HighlightDiagnosticRanges()
+ShowErrorTooltips()
+UpdateSyntaxHighlighting()
}
StatusComponent --> ChatComponent : "displays summary"
ChatComponent --> EditorComponent : "provides context"
EditorComponent --> StatusComponent : "reports status"
```

**Diagram sources**
- [lsp.go](file://internal/tui/components/lsp/lsp.go#L17-L160)
- [renderer.go](file://internal/tui/components/chat/messages/renderer.go#L574-L590)
- [editor.go](file://internal/tui/components/chat/editor/editor.go#L1-L587)

**Section sources**
- [lsp.go](file://internal/tui/components/lsp/lsp.go#L17-L160)
- [renderer.go](file://internal/tui/components/chat/messages/renderer.go#L574-L590)

## Diagnostic Range Mapping

Diagnostic ranges are mapped to source code positions through the LSP protocol's range system, which defines start and end positions using line and character offsets. The editor component renders these ranges with proper syntax highlighting by converting the LSP range format to the editor's coordinate system and applying appropriate styling based on diagnostic severity. The mapping ensures that diagnostic indicators align precisely with the relevant code segments.

```mermaid
sequenceDiagram
participant LSP as LSP Protocol
participant Editor as Editor
participant Renderer as Syntax Renderer
LSP->>Editor : Send range (line, character)
Editor->>Editor : Convert to editor coordinates
Editor->>Renderer : Request syntax highlighting
Renderer->>Renderer : Apply error/warning styles
Renderer->>Editor : Return highlighted content
Editor->>Editor : Display inline indicators
```

**Diagram sources**
- [tsprotocol.go](file://internal/lsp/protocol/tsprotocol.go#L1423-L1455)
- [editor.go](file://internal/tui/components/chat/editor/editor.go#L1-L587)

**Section sources**
- [tsprotocol.go](file://internal/lsp/protocol/tsprotocol.go#L1423-L1455)

## Performance Considerations

When handling large numbers of diagnostics, the system implements several performance optimizations. The diagnostic cache uses read-write mutexes to ensure thread-safe access without blocking concurrent operations. The UI rendering components limit the display of diagnostic details, showing only summary information by default and providing mechanisms to expand details on demand. This approach prevents UI slowdowns when processing projects with extensive diagnostic output.

```mermaid
flowchart TD
A[Large Diagnostic Set] --> B{Performance Strategy}
B --> C[Throttled Updates]
B --> D[Lazy Loading]
B --> E[Summary Display]
B --> F[Background Processing]
C --> G[Update UI at intervals]
D --> H[Load details on demand]
E --> I[Show counts only]
F --> J[Process in worker threads]
```

**Diagram sources**
- [handlers.go](file://internal/lsp/handlers.go#L105-L113)
- [client.go](file://internal/lsp/client.go#L24-L64)

**Section sources**
- [handlers.go](file://internal/lsp/handlers.go#L105-L113)

## Troubleshooting Diagnostic Issues

Troubleshooting missing or incorrect diagnostic information involves verifying the LSP server connection, checking diagnostic processing callbacks, and validating the diagnostic data flow. The system provides debug logging capabilities that can be enabled to trace diagnostic notifications from receipt to UI rendering. Common issues include misconfigured LSP servers, network connectivity problems, and incorrect file path mappings that prevent diagnostics from being associated with the correct source files.

```mermaid
flowchart TD
A[Diagnostic Issue] --> B{Check LSP Connection}
B --> C[Connected?]
C --> |No| D[Restart LSP Server]
C --> |Yes| E{Check Diagnostics Received}
E --> F[Received?]
F --> |No| G[Verify LSP Configuration]
F --> |Yes| H{Check UI Rendering}
H --> I[Displayed?]
I --> |No| J[Debug Rendering Pipeline]
I --> |Yes| K[Issue Resolved]
```

**Diagram sources**
- [handlers.go](file://internal/lsp/handlers.go#L85-L96)
- [status.go](file://internal/tui/components/core/status/status.go#L1-L110)

**Section sources**
- [handlers.go](file://internal/lsp/handlers.go#L85-L96)

## Permission System Integration

The permission system integrates with diagnostic-related file access by validating permissions before allowing diagnostic tools to read or analyze files. The permission service checks whether the diagnostic operation is allowed based on the session context, tool name, and file path. This integration ensures that diagnostic operations comply with the application's security policies and user-defined permission rules.

```mermaid
sequenceDiagram
participant Diagnostics as Diagnostic Tool
participant Permission as Permission Service
participant File as File System
Diagnostics->>Permission : Request file access
Permission->>Permission : Check session permissions
Permission->>Permission : Validate tool action
alt Permission granted
Permission-->>Diagnostics : Approval
Diagnostics->>File : Read file for diagnostics
else Permission denied
Permission-->>Diagnostics : Denial
Diagnostics->>Diagnostics : Handle error
end
```

**Diagram sources**
- [permission.go](file://internal/permission/permission.go#L1-L235)
- [diagnostics.go](file://internal/llm/tools/diagnostics.go#L262-L309)

**Section sources**
- [permission.go](file://internal/permission/permission.go#L1-L235)

## Conclusion
The LSP diagnostics integration provides a comprehensive system for processing, transforming, and displaying diagnostic information from language servers. The architecture separates concerns between diagnostic processing, data flow management, and UI rendering, allowing for efficient handling of diagnostic data across different interface components. The implementation includes sophisticated filtering, grouping, and performance optimization strategies to ensure a responsive user experience even with large diagnostic sets. Integration with the permission system ensures that diagnostic operations respect security boundaries while providing developers with valuable code analysis feedback.
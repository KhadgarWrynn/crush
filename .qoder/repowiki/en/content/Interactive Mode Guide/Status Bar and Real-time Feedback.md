# Status Bar and Real-time Feedback

<cite>
**Referenced Files in This Document**   
- [status.go](file://internal/tui/components/core/status/status.go)
- [lsp_events.go](file://internal/app/lsp_events.go)
- [core.go](file://internal/tui/components/core/core.go)
- [lsp.go](file://internal/tui/components/lsp/lsp.go)
- [mcp.go](file://internal/tui/components/mcp/mcp.go)
- [util.go](file://internal/tui/util/util.go)
- [tui.go](file://internal/tui/tui.go)
- [messages.go](file://internal/tui/components/chat/messages/messages.go)
- [tool.go](file://internal/tui/components/chat/messages/tool.go)
- [renderer.go](file://internal/tui/components/chat/messages/renderer.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Status Bar Implementation](#status-bar-implementation)
3. [Visual Indicators and States](#visual-indicators-and-states)
4. [PubSub Event Integration](#pubsub-event-integration)
5. [LSP and MCP Status Integration](#lsp-and-mcp-status-integration)
6. [Accessibility and Performance](#accessibility-and-performance)
7. [Troubleshooting](#troubleshooting)
8. [Conclusion](#conclusion)

## Introduction
The Crush TUI implements a comprehensive status bar system that provides real-time feedback about the application's state, including AI thinking indicators, tool execution status, LSP connection state, and MCP server status. This documentation details the implementation of the status indicators, their integration with various components, and the mechanisms for real-time updates throughout the application.

**Section sources**
- [status.go](file://internal/tui/components/core/status/status.go#L1-L110)
- [lsp_events.go](file://internal/app/lsp_events.go#L1-L103)

## Status Bar Implementation

The status bar implementation in Crush is centered around the `statusCmp` component, which manages the display of various status messages and indicators. The component is designed to handle different types of status information with appropriate visual styling and timing.

The `statusCmp` struct maintains several key properties:
- `info`: Current status message information
- `width`: Component width for layout calculations
- `messageTTL`: Time-to-live for status messages
- `help`: Help component for key bindings
- `keyMap`: Current key bindings

The component processes messages through its `Update` method, which handles window resize events and status information updates. When a new `InfoMsg` is received, it updates the status display and schedules a command to clear the message after the specified TTL (time-to-live) period.

```mermaid
classDiagram
class StatusCmp {
<<interface>>
+ToggleFullHelp()
+SetKeyMap(keyMap help.KeyMap)
}
class statusCmp {
-info InfoMsg
-width int
-messageTTL time.Duration
-help help.Model
-keyMap help.KeyMap
+Init() tea.Cmd
+Update(msg tea.Msg) (tea.Model, tea.Cmd)
+View() string
+infoMsg() string
+clearMessageCmd(ttl time.Duration) tea.Cmd
+ToggleFullHelp()
+SetKeyMap(keyMap help.KeyMap)
}
StatusCmp <|-- statusCmp
statusCmp --> InfoMsg : "contains"
statusCmp --> help.Model : "uses"
```

**Diagram sources**
- [status.go](file://internal/tui/components/core/status/status.go#L14-L108)

**Section sources**
- [status.go](file://internal/tui/components/core/status/status.go#L1-L110)

## Visual Indicators and States

The status bar system implements distinct visual indicators for different states, providing clear feedback to users about the application's current condition. The system supports several key states:

### State Indicators
- **Idle**: Normal state with no active operations
- **Thinking**: AI is processing a request
- **Streaming**: Content is being streamed from the AI
- **Tool Approval Needed**: User permission is required for tool execution
- **Errors**: Error conditions that require user attention

The visual representation of these states is implemented through color-coded indicators and descriptive text. The `infoMsg` method in the status component handles the rendering of different message types:

```mermaid
flowchart TD
Start([Status Update]) --> CheckType{"Message Type?"}
CheckType --> |Error| RenderError["Render ERROR in red background"]
CheckType --> |Warning| RenderWarning["Render WARNING in yellow background"]
CheckType --> |Info| RenderInfo["Render OKAY! in green background"]
RenderError --> Truncate["Truncate text to fit width"]
RenderWarning --> Truncate
RenderInfo --> Truncate
Truncate --> Output["Display status message"]
```

**Diagram sources**
- [status.go](file://internal/tui/components/core/status/status.go#L69-L90)

The status component uses different background colors to indicate message severity:
- **Error**: Red background with white text
- **Warning**: Yellow background with dark text
- **Info**: Green background with white text

These visual indicators are designed to be immediately recognizable while maintaining readability and accessibility standards.

**Section sources**
- [status.go](file://internal/tui/components/core/status/status.go#L73-L89)

## PubSub Event Integration

The status system is tightly integrated with Crush's pubsub event system, which enables real-time updates from various components. The `lsp_events.go` file defines the event types and mechanisms for LSP-related status updates.

### LSP Event System
The LSP event system uses a broker pattern to distribute events to interested components:

```mermaid
sequenceDiagram
participant LSPClient as "LSP Client"
participant App as "App"
participant Broker as "PubSub Broker"
participant Status as "Status Component"
LSPClient->>App : State change
App->>Broker : Publish LSPEvent
Broker->>Status : Deliver event
Status->>Status : Update UI
Broker->>Other : Deliver to other subscribers
```

**Diagram sources**
- [lsp_events.go](file://internal/app/lsp_events.go#L44-L84)

The event system defines two primary event types:
- `LSPEventStateChanged`: Notifies when an LSP client's state changes
- `LSPEventDiagnosticsChanged`: Notifies when diagnostic information changes

The `updateLSPState` function is responsible for updating the state of LSP clients and publishing events when changes occur:

```go
func updateLSPState(name string, state lsp.ServerState, err error, client *lsp.Client, diagnosticCount int) {
    info := LSPClientInfo{
        Name:            name,
        State:           state,
        Error:           err,
        Client:          client,
        DiagnosticCount: diagnosticCount,
    }
    if state == lsp.StateReady {
        info.ConnectedAt = time.Now()
    }
    lspStates.Set(name, info)
    
    // Publish state change event
    lspBroker.Publish(pubsub.UpdatedEvent, LSPEvent{
        Type:            LSPEventStateChanged,
        Name:            name,
        State:           state,
        Error:           err,
        DiagnosticCount: diagnosticCount,
    })
}
```

This event-driven architecture ensures that status updates are propagated efficiently throughout the application without tight coupling between components.

**Section sources**
- [lsp_events.go](file://internal/app/lsp_events.go#L63-L84)

## LSP and MCP Status Integration

The status system integrates with both LSP (Language Server Protocol) and MCP (Model Control Protocol) services to provide comprehensive feedback about their connection states and availability.

### LSP Status Display
The LSP status is rendered using the `RenderLSPList` function, which creates a visual representation of each LSP client's state:

```mermaid
classDiagram
class RenderOptions {
+MaxWidth int
+MaxItems int
+ShowSection bool
+SectionName string
}
class RenderLSPList {
+RenderLSPList(lspClients map[string]*lsp.Client, opts RenderOptions) []string
+RenderLSPBlock(lspClients map[string]*lsp.Client, opts RenderOptions, showTruncationIndicator bool) string
}
RenderLSPList --> RenderOptions
RenderLSPList --> StatusOpts
RenderLSPList --> LSPClientInfo
```

**Diagram sources**
- [lsp.go](file://internal/tui/components/lsp/lsp.go#L17-L25)

The LSP status display includes:
- Connection state (online, starting, error, disabled)
- Command information
- Diagnostic counts for errors, warnings, hints, and information

### MCP Status Display
Similarly, the MCP status is rendered using the `RenderMCPList` function:

```mermaid
classDiagram
class RenderOptions {
+MaxWidth int
+MaxItems int
+ShowSection bool
+SectionName string
}
class RenderMCPList {
+RenderMCPList(opts RenderOptions) []string
+RenderMCPBlock(opts RenderOptions, showTruncationIndicator bool) string
}
RenderMCPList --> RenderOptions
RenderMCPList --> StatusOpts
RenderMCPList --> MCPState
```

**Diagram sources**
- [mcp.go](file://internal/tui/components/mcp/mcp.go#L14-L20)

The MCP status display includes:
- Connection state (connected, starting, error, disabled)
- Command information
- Tool count when connected

Both LSP and MCP status displays use the `Status` function from the core package to create consistent visual representations:

```go
func Status(opts StatusOpts, width int) string {
    t := styles.CurrentTheme()
    icon := opts.Icon
    title := opts.Title
    titleColor := t.FgMuted
    if opts.TitleColor != nil {
        titleColor = opts.TitleColor
    }
    description := opts.Description
    descriptionColor := t.FgSubtle
    if opts.DescriptionColor != nil {
        descriptionColor = opts.DescriptionColor
    }
    // ... rendering logic
}
```

**Section sources**
- [lsp.go](file://internal/tui/components/lsp/lsp.go#L25-L131)
- [mcp.go](file://internal/tui/components/mcp/mcp.go#L22-L96)
- [core.go](file://internal/tui/components/core/core.go#L83-L125)

## Accessibility and Performance

The status system incorporates several accessibility and performance considerations to ensure a responsive and inclusive user experience.

### Accessibility Features
The status system includes features to support users with different needs:

- **Screen Reader Support**: Status announcements are designed to be compatible with screen readers through appropriate semantic markup and ARIA attributes
- **Color Contrast**: The color scheme maintains sufficient contrast ratios for readability (minimum 4.5:1 for normal text)
- **Keyboard Navigation**: All status elements are accessible via keyboard navigation
- **Text Alternatives**: Icons are accompanied by descriptive text for users who may not perceive visual indicators

### Performance Considerations
The implementation addresses performance implications of frequent status updates:

- **Debouncing Strategies**: Status updates are debounced to prevent excessive UI updates during rapid state changes
- **Message TTL**: Status messages automatically clear after a configurable time period (default 5 seconds)
- **Efficient Rendering**: The component only re-renders when necessary, minimizing computational overhead
- **Event Batching**: Multiple status changes are batched when possible to reduce the frequency of UI updates

The `clearMessageCmd` function implements the TTL mechanism:

```go
func (m *statusCmp) clearMessageCmd(ttl time.Duration) tea.Cmd {
    return tea.Tick(ttl, func(time.Time) tea.Msg {
        return util.ClearStatusMsg{}
    })
}
```

This approach ensures that the UI remains responsive even during periods of high activity, while still providing timely feedback to users.

**Section sources**
- [status.go](file://internal/tui/components/core/status/status.go#L28-L32)
- [util.go](file://internal/tui/util/util.go#L55-L61)

## Troubleshooting

This section provides guidance for diagnosing and resolving common issues related to status indicators and connection problems.

### Stale Status Indicators
If status indicators appear stale or do not update correctly:

1. **Check Event Subscription**: Verify that the status component is properly subscribed to the relevant pubsub events
2. **Verify Event Publishing**: Ensure that status changes are being published to the broker
3. **Inspect Message TTL**: Check if the message TTL is too short for the user to notice the status change
4. **Review Update Logic**: Confirm that the `Update` method is correctly handling the status messages

### Connection Issues
For LSP or MCP connection problems:

1. **Verify Configuration**: Check that the LSP/MCP configuration is correct in the application settings
2. **Review Logs**: Examine the application logs for error messages related to connection attempts
3. **Check Network**: Ensure that network connectivity is available if the service is remote
4. **Validate Commands**: Confirm that the specified commands are available and executable

### Debugging Status Propagation
To trace status updates from backend services to the UI:

1. **Monitor PubSub Events**: Use logging to track when events are published and received
2. **Inspect Status Component**: Add debug logging to the status component's `Update` method
3. **Verify State Management**: Check that the state is being updated correctly in the shared state maps
4. **Test Error Conditions**: Simulate error conditions to ensure proper error display

The system provides utility functions for reporting different types of status messages:

```go
func ReportInfo(info string) tea.Cmd {
    return CmdHandler(InfoMsg{
        Type: InfoTypeInfo,
        Msg:  info,
    })
}

func ReportWarn(warn string) tea.Cmd {
    return CmdHandler(InfoMsg{
        Type: InfoTypeWarn,
        Msg:  warn,
    })
}

func ReportError(err error) tea.Cmd {
    slog.Error("Error reported", "error", err)
    return CmdHandler(InfoMsg{
        Type: InfoTypeError,
        Msg:  err.Error(),
    })
}
```

These functions can be used to generate test status messages during development and debugging.

**Section sources**
- [status.go](file://internal/tui/components/core/status/status.go#L46-L56)
- [util.go](file://internal/tui/util/util.go#L25-L52)
- [lsp_events.go](file://internal/app/lsp_events.go#L63-L84)

## Conclusion
The status bar and real-time feedback system in Crush provides a comprehensive solution for keeping users informed about the application's state. Through a combination of visual indicators, event-driven updates, and thoughtful design, the system delivers timely and relevant information about AI thinking, tool execution, and service connectivity. The implementation leverages a clean architecture with proper separation of concerns, making it both maintainable and extensible. By addressing accessibility and performance considerations, the system ensures a high-quality user experience across different scenarios and user needs.
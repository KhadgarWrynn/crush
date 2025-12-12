# TUI Architecture

<cite>
**Referenced Files in This Document**   
- [tui.go](file://internal/tui/tui.go)
- [lsp_events.go](file://internal/app/lsp_events.go)
- [broker.go](file://internal/pubsub/broker.go)
- [chat.go](file://internal/tui/components/chat/chat.go)
- [status.go](file://internal/tui/components/core/status/status.go)
- [commands.go](file://internal/tui/components/dialogs/commands/commands.go)
- [sidebar.go](file://internal/tui/components/chat/sidebar/sidebar.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Model-View-Update Architecture](#model-view-update-architecture)
3. [Main TUI Structure](#main-tui-structure)
4. [Key Components](#key-components)
5. [Event-Driven Architecture](#event-driven-architecture)
6. [Component Composition](#component-composition)
7. [Keyboard Navigation](#keyboard-navigation)
8. [Performance Considerations](#performance-considerations)
9. [Accessibility and Theming](#accessibility-and-theming)
10. [Extending the TUI](#extending-the-tui)
11. [Debugging UI Issues](#debugging-ui-issues)

## Introduction
The TUI (Terminal User Interface) architecture in Crush implements a modern, responsive interface using the Bubble Tea (Tea) framework with a strict model-view-update (MVU) pattern. This architecture provides a rich, interactive experience for users while maintaining a clean separation of concerns between state management, rendering, and event handling. The TUI is designed to handle complex interactions with AI agents, language servers, and file systems while providing real-time feedback through an event-driven system.

**Section sources**
- [tui.go](file://internal/tui/tui.go#L52-L74)

## Model-View-Update Architecture
The TUI architecture follows the model-view-update pattern, where the application state is managed in a single model, views are pure functions of the model, and updates are handled through message passing. The core `appModel` struct maintains the application state, including window dimensions, current page, dialog state, and references to various UI components. The `Update` method processes incoming messages and returns new commands, while the `View` method renders the current state to the terminal.

```mermaid
flowchart TD
A["User Input/Events"] --> B["Update Function"]
B --> C["Model State"]
C --> D["View Function"]
D --> E["Terminal Output"]
E --> A
F["Pub/Sub Events"] --> B
G["Background Processes"] --> F
```

**Diagram sources**
- [tui.go](file://internal/tui/tui.go#L97-L364)
- [tui.go](file://internal/tui/tui.go#L522-L598)

## Main TUI Structure
The main TUI structure is defined in the `appModel` struct, which serves as the central coordinator for all UI components. It manages page navigation, dialog handling, status display, and keyboard input. The model contains references to the current page, status component, dialog system, and completions system, allowing for coordinated updates across the entire interface. The `New` function initializes the application with the chat page as the default view and sets up the initial state.

**Section sources**
- [tui.go](file://internal/tui/tui.go#L52-L74)
- [tui.go](file://internal/tui/tui.go#L601-L623)

## Key Components
The TUI is composed of several key components that work together to provide a cohesive user experience. These include the chat interface, status bar, command palette, and sidebar, each implemented as independent components that can be composed together.

### Chat Interface
The chat interface is the primary interaction point for users, displaying conversation history and allowing message input. It uses a virtualized list to efficiently render large numbers of messages and supports features like message selection, copying, and inline tool call rendering. The interface subscribes to message events and updates in real-time as new messages arrive.

```mermaid
classDiagram
class MessageListCmp {
+SetSession(session Session) Cmd
+GoToBottom() Cmd
+GetSelectedText() string
+CopySelectedText(clear bool) Cmd
}
class messageListCmp {
-app *App
-width, height int
-session Session
-listCmp list.List[list.Item]
-promptQueue int
}
MessageListCmp <|-- messageListCmp
```

**Diagram sources**
- [chat.go](file://internal/tui/components/chat/chat.go#L44-L54)
- [chat.go](file://internal/tui/components/chat/chat.go#L60-L76)

### Status Bar
The status bar provides contextual information about the current state of the application, including keyboard shortcuts and status messages. It can toggle between compact and full help views and dynamically updates its content based on the current page's key bindings. The status component implements the `StatusCmp` interface, allowing it to be easily integrated into the main application model.

```mermaid
classDiagram
class StatusCmp {
+ToggleFullHelp()
+SetKeyMap(keyMap help.KeyMap)
}
class statusCmp {
-info InfoMsg
-width int
-messageTTL time.Duration
-help help.Model
-keyMap help.KeyMap
}
StatusCmp <|-- statusCmp
```

**Diagram sources**
- [status.go](file://internal/tui/components/core/status/status.go#L13-L17)
- [status.go](file://internal/tui/components/core/status/status.go#L20-L26)

### Command Palette
The command palette provides a unified interface for accessing application commands, organized into system and user commands. It supports keyboard navigation, filtering, and tab switching between command categories. The palette is implemented as a dialog that can be opened and closed through keyboard shortcuts, providing quick access to functionality without cluttering the main interface.

```mermaid
classDiagram
class CommandsDialog {
+SetCommandType(commandType int) Cmd
+defaultCommands() []Command
+commandTypeRadio() string
}
class commandDialogCmp {
-width, wWidth, wHeight int
-commandList listModel
-keyMap CommandsDialogKeyMap
-help help.Model
-commandType int
-userCommands []Command
-sessionID string
}
CommandsDialog <|-- commandDialogCmp
```

**Diagram sources**
- [commands.go](file://internal/tui/components/dialogs/commands/commands.go#L44-L46)
- [commands.go](file://internal/tui/components/dialogs/commands/commands.go#L49-L60)

### Sidebar
The sidebar provides contextual information about the current session, including modified files, active LSP servers, and MCP integrations. It dynamically adjusts its layout based on available space, switching between compact and expanded views. The sidebar subscribes to file history events and updates in real-time as files are modified during AI-assisted development.

```mermaid
classDiagram
class Sidebar {
+SetSession(session session.Session) tea.Cmd
+SetCompactMode(bool)
}
class sidebarCmp {
-width, height int
-session session.Session
-logo string
-cwd string
-lspClients map[string]*lsp.Client
-compactMode bool
-history history.Service
-files *csync.Map[string, SessionFile]
}
Sidebar <|-- sidebarCmp
```

**Diagram sources**
- [sidebar.go](file://internal/tui/components/chat/sidebar/sidebar.go#L59-L64)
- [sidebar.go](file://internal/tui/components/chat/sidebar/sidebar.go#L67-L76)

## Event-Driven Architecture
The TUI architecture uses a pub/sub broker system to enable real-time updates from background processes. This event-driven approach allows components to react to changes without tight coupling, promoting modularity and maintainability. Events from LSP diagnostics, AI responses, and file system changes are published to the broker and consumed by interested UI components.

### Pub/Sub Broker
The pub/sub broker is implemented as a generic `Broker[T any]` struct that manages subscriptions and event distribution. It uses goroutines to handle subscription cleanup when contexts are canceled, ensuring proper resource management. The broker is designed to be non-blocking, dropping events if subscribers are slow to prevent performance degradation.

```mermaid
classDiagram
class Broker[T] {
-subs map[chan Event[T]]struct{}
-mu sync.RWMutex
-done chan struct{}
-subCount int
-maxEvents int
+Subscribe(ctx Context) <-chan Event[T]
+Publish(t EventType, payload T)
+GetSubscriberCount() int
+Shutdown()
}
class Event[T] {
+Type EventType
+Payload T
}
Broker --> Event : "publishes"
Broker --> Event : "distributes"
```

**Diagram sources**
- [broker.go](file://internal/pubsub/broker.go#L9-L15)
- [broker.go](file://internal/pubsub/broker.go#L50-L84)
- [broker.go](file://internal/pubsub/broker.go#L92-L117)

### LSP Event System
The LSP event system provides real-time updates about language server states and diagnostics. It maintains a map of LSP client information and publishes events when server states change or diagnostic counts are updated. The system is designed to be efficient, only publishing events when there are active subscribers.

```mermaid
classDiagram
class LSPEvent {
+Type LSPEventType
+Name string
+State lsp.ServerState
+Error error
+DiagnosticCount int
}
class LSPClientInfo {
+Name string
+State lsp.ServerState
+Error error
+Client *lsp.Client
+DiagnosticCount int
+ConnectedAt time.Time
}
class LSPEventType {
+LSPEventStateChanged
+LSPEventDiagnosticsChanged
}
LSPEvent --> LSPClientInfo : "contains"
LSPEvent --> LSPEventType : "references"
```

**Diagram sources**
- [lsp_events.go](file://internal/app/lsp_events.go#L20-L26)
- [lsp_events.go](file://internal/app/lsp_events.go#L29-L37)

## Component Composition
Components in the TUI architecture are designed to be composable, allowing for flexible UI layouts and reusable functionality. The main application model coordinates between components, forwarding messages and ensuring consistent state updates. This composition pattern enables complex interactions while maintaining separation of concerns.

```mermaid
graph TD
A[appModel] --> B[Chat Page]
A --> C[Status Bar]
A --> D[Dialog System]
A --> E[Completions]
B --> F[Message List]
B --> G[Editor]
B --> H[Header]
B --> I[Sidebar]
F --> J[Message Components]
F --> K[Tool Call Components]
I --> L[LSP Status]
I --> M[MCP Status]
I --> N[File History]
D --> O[Command Palette]
D --> P[Session Dialog]
D --> Q[Model Dialog]
D --> R[File Picker]
```

**Diagram sources**
- [tui.go](file://internal/tui/tui.go#L52-L74)
- [chat.go](file://internal/tui/components/chat/chat.go#L44-L54)

## Keyboard Navigation
The TUI implements comprehensive keyboard navigation to support efficient interaction without requiring a mouse. Key bindings are organized into logical groups and can be customized through configuration. The system handles various input types including key presses, mouse events, and paste operations, ensuring a consistent user experience across different input methods.

```mermaid
flowchart TD
A[KeyPressMsg] --> B{Has Completions?}
B --> |Yes| C{Matches Completion Keys?}
B --> |No| D{Has Dialog?}
C --> |Yes| E[Handle Completion Navigation]
C --> |No| F[Close Completions]
D --> |Yes| G[Forward to Dialog]
D --> |No| H{Matches Global Keys?}
H --> |Yes| I[Handle Global Command]
H --> |No| J[Forward to Current Page]
K[Mouse Events] --> L[Filter High-Frequency Events]
L --> M[Forward to Active Component]
N[Paste Events] --> O[Forward to Active Component]
```

**Diagram sources**
- [tui.go](file://internal/tui/tui.go#L397-L496)

## Performance Considerations
The TUI architecture includes several performance optimizations to ensure smooth rendering and responsive interaction, even with large messages and complex animations. These optimizations include efficient rendering techniques, event filtering, and resource management strategies.

### Rendering Large Messages
The message list component uses a virtualized list implementation to efficiently render large numbers of messages without performance degradation. Only visible messages are rendered, and the component intelligently updates only changed portions of the interface. Message batching is used to minimize the number of render operations during rapid message receipt.

### Smooth Animations
Animations are implemented using a dedicated animation system that coordinates frame updates across multiple components. The system uses a global animation ticker to ensure synchronized animations and prevent timing issues. Animation frames are pre-computed when possible to reduce CPU usage during playback.

### Resource Management
The architecture includes several resource management features to prevent memory leaks and ensure efficient operation. The pub/sub broker automatically cleans up subscriptions when contexts are canceled, and components are designed to release resources during state transitions. Mouse event filtering prevents excessive processing of high-frequency trackpad events.

**Section sources**
- [tui.go](file://internal/tui/tui.go#L37-L48)
- [chat.go](file://internal/tui/components/chat/chat.go#L60-L76)

## Accessibility and Theming
The TUI architecture supports accessibility features and theming to accommodate different user preferences and environments. The theming system allows for customization of colors, fonts, and layout, while accessibility features ensure the interface can be used effectively by all users.

### Theming Support
The theming system is implemented through the `styles` package, which provides a current theme that can be accessed by all components. Themes define color palettes, spacing, and visual elements, allowing for consistent styling across the application. The system supports both light and dark modes and can be extended with custom themes.

### Cross-Platform Compatibility
The TUI is designed to work consistently across different platforms and terminal emulators. It handles various terminal capabilities and adapts its behavior accordingly. The architecture includes fallbacks for features that may not be supported in all environments, ensuring a consistent user experience.

**Section sources**
- [styles/theme.go](file://internal/tui/styles/theme.go)
- [tui.go](file://internal/tui/tui.go#L522-L598)

## Extending the TUI
The modular architecture of the TUI makes it easy to extend with new components and functionality. New pages, dialogs, and UI elements can be added by implementing the appropriate interfaces and registering them with the main application model.

### Adding New Components
To add a new component, implement the `util.Model` interface and any additional interfaces required for the component's functionality (e.g., `layout.Sizeable`, `layout.Focusable`). The component should handle its own state and rendering, communicating with the main model through message passing.

### Creating Custom Dialogs
Custom dialogs can be created by implementing the `dialogs.DialogModel` interface. Dialogs are automatically managed by the dialog system, which handles stacking, focus, and lifecycle events. New dialogs can be opened by sending an `OpenDialogMsg` with the dialog model.

**Section sources**
- [tui.go](file://internal/tui/tui.go#L52-L74)
- [dialogs.go](file://internal/tui/components/dialogs/dialogs.go)

## Debugging UI Issues
The TUI architecture includes several features to aid in debugging UI issues and understanding application state.

### Message Tracing
The Bubble Tea framework provides built-in message tracing that can be enabled to log all messages flowing through the update loop. This is invaluable for understanding the sequence of events and identifying issues with message handling.

### State Inspection
The model-based architecture makes it easy to inspect the current application state at any point. Components can be designed to expose their internal state for debugging purposes, and the main model provides a central point for state inspection.

### Error Reporting
The architecture includes a comprehensive error reporting system that displays error messages in the status bar and logs detailed information for debugging. Errors are categorized and displayed with appropriate severity levels to help users understand the nature of issues.

**Section sources**
- [tui.go](file://internal/tui/tui.go#L97-L364)
- [status.go](file://internal/tui/components/core/status/status.go#L38-L57)
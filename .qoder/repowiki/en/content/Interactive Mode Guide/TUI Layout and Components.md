# TUI Layout and Components

<cite>
**Referenced Files in This Document**   
- [internal/tui/components/core/layout/layout.go](file://internal/tui/components/core/layout/layout.go)
- [internal/tui/tui.go](file://internal/tui/tui.go)
- [internal/tui/components/chat/chat.go](file://internal/tui/components/chat/chat.go)
- [internal/tui/components/chat/sidebar/sidebar.go](file://internal/tui/components/chat/sidebar.go)
- [internal/tui/components/core/status/status.go](file://internal/tui/components/core/status/status.go)
- [internal/tui/components/chat/header/header.go](file://internal/tui/components/chat/header/header.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Core Layout Architecture](#core-layout-architecture)
3. [Main UI Regions](#main-ui-regions)
4. [Component Composition and Integration](#component-composition-and-integration)
5. [Responsive Behavior and Terminal Resizing](#responsive-behavior-and-terminal-resizing)
6. [Performance Considerations](#performance-considerations)
7. [Customization and Configuration](#customization-and-configuration)

## Introduction
The TUI (Text User Interface) layout in Crush's interactive mode is built using the Bubble Tea framework, providing a rich, interactive terminal experience. The layout system organizes the interface into distinct regions including the main chat area, sidebar, header, and status bar. This document details the architecture, component relationships, and functionality of the TUI system, focusing on how components are positioned, how they respond to terminal resizing, and how they integrate to create a cohesive user experience.

## Core Layout Architecture

The core layout architecture in Crush's TUI system is defined by a set of interfaces in the `layout` package that establish contracts for component behavior. These interfaces enable consistent component management across the application.

```mermaid
classDiagram
class Focusable {
+Focus() tea.Cmd
+Blur() tea.Cmd
+IsFocused() bool
}
class Sizeable {
+SetSize(width, height int) tea.Cmd
+GetSize() (int, int)
}
class Help {
+Bindings() []key.Binding
}
class Positional {
+SetPosition(x, y int) tea.Cmd
}
Focusable <|-- MessageListCmp
Focusable <|-- messageListCmp
Sizeable <|-- MessageListCmp
Sizeable <|-- messageListCmp
Sizeable <|-- Sidebar
Sizeable <|-- sidebarCmp
Sizeable <|-- StatusCmp
Sizeable <|-- statusCmp
Help <|-- MessageListCmp
Help <|-- messageListCmp
```

**Diagram sources**
- [internal/tui/components/core/layout/layout.go](file://internal/tui/components/core/layout/layout.go#L10-L27)

**Section sources**
- [internal/tui/components/core/layout/layout.go](file://internal/tui/components/core/layout/layout.go#L1-L27)

The `layout` package defines four key interfaces that form the foundation of the component system:

- **Focusable**: Manages component focus state with methods for focusing, blurring, and checking focus status
- **Sizeable**: Handles component dimensions with methods to set and get width and height
- **Help**: Provides key binding information for help display
- **Positional**: Manages component positioning within the layout

These interfaces are implemented by various UI components, enabling consistent behavior across the application. The `Focusable` interface allows components to respond to focus changes, which is crucial for keyboard navigation. The `Sizeable` interface enables components to adapt to available space, which is essential for responsive design in terminal environments.

## Main UI Regions

The TUI layout is divided into several main regions, each serving a specific purpose in the user interface. These regions work together to create a comprehensive interactive experience.

### Chat Area
The chat area is the primary workspace where message interactions occur. It is implemented by the `MessageListCmp` interface and its concrete implementation `messageListCmp`.

```mermaid
classDiagram
class MessageListCmp {
+SetSession(session Session) tea.Cmd
+GoToBottom() tea.Cmd
+GetSelectedText() string
+CopySelectedText(clear bool) tea.Cmd
}
class messageListCmp {
-app *app.App
-width, height int
-session session.Session
-listCmp list.List[list.Item]
-promptQueue int
}
MessageListCmp <|-- messageListCmp
messageListCmp --> list.List : "contains"
messageListCmp --> app.App : "uses"
```

**Diagram sources**
- [internal/tui/components/chat/chat.go](file://internal/tui/components/chat/chat.go#L45-L120)

**Section sources**
- [internal/tui/components/chat/chat.go](file://internal/tui/components/chat/chat.go#L1-L783)

The chat area is responsible for:
- Displaying message history in chronological order
- Handling real-time updates from the LLM agent
- Managing tool call visualizations and results
- Supporting text selection and copying
- Showing a queue indicator for pending prompts

The `messageListCmp` uses the `exp/list` package to efficiently render large message histories with virtualization, ensuring smooth performance even with extensive conversation histories.

### Sidebar
The sidebar provides contextual information and navigation capabilities. It is implemented by the `Sidebar` interface and `sidebarCmp` struct.

```mermaid
classDiagram
class Sidebar {
+SetSession(session session.Session) tea.Cmd
+SetCompactMode(bool)
}
class sidebarCmp {
-width, height int
-session session.Session
-files *csync.Map[string, SessionFile]
-compactMode bool
}
Sidebar <|-- sidebarCmp
sidebarCmp --> csync.Map : "manages files"
sidebarCmp --> session.Session : "displays session info"
```

**Diagram sources**
- [internal/tui/components/chat/sidebar/sidebar.go](file://internal/tui/components/chat/sidebar/sidebar.go#L45-L60)

**Section sources**
- [internal/tui/components/chat/sidebar/sidebar.go](file://internal/tui/components/chat/sidebar/sidebar.go#L1-L620)

The sidebar displays:
- Application logo and version information
- Current session title and working directory
- Active model information with token usage and cost
- Modified files with change statistics (additions/deletions)
- LSP (Language Server Protocol) client status
- MCP (Model Control Protocol) services

The sidebar adapts its layout based on available space, switching to a compact horizontal layout when appropriate. It also implements dynamic content limiting to ensure all sections remain visible regardless of terminal size.

### Header
The header region provides top-level application information and status indicators.

```mermaid
classDiagram
class Header {
+SetSession(session session.Session) tea.Cmd
+SetWidth(width int) tea.Cmd
+SetDetailsOpen(open bool)
+ShowingDetails() bool
}
class header {
-width int
-session session.Session
-detailsOpen bool
}
Header <|-- header
header --> session.Session : "displays session info"
```

**Diagram sources**
- [internal/tui/components/chat/header/header.go](file://internal/tui/components/chat/header/header.go#L25-L40)

**Section sources**
- [internal/tui/components/chat/header/header.go](file://internal/tui/components/chat/header/header.go#L1-L167)

The header displays:
- Application branding ("Charm™ CRUSH")
- Visual separator that adapts to available width
- Current working directory (truncated if necessary)
- Error count from LSP diagnostics
- Token usage percentage relative to model context window
- Keyboard shortcut indicator for toggling details

The header's separator dynamically adjusts its length based on available space, ensuring optimal use of the terminal width.

### Status Bar
The status bar provides real-time feedback and help information at the bottom of the interface.

```mermaid
classDiagram
class StatusCmp {
+ToggleFullHelp()
+SetKeyMap(keyMap help.KeyMap)
}
class statusCmp {
-info util.InfoMsg
-width int
-help help.Model
-keyMap help.KeyMap
}
StatusCmp <|-- statusCmp
statusCmp --> help.Model : "renders help"
statusCmp --> util.InfoMsg : "displays status messages"
```

**Diagram sources**
- [internal/tui/components/core/status/status.go](file://internal/tui/components/core/status/status.go#L15-L30)

**Section sources**
- [internal/tui/components/core/status/status.go](file://internal/tui/components/core/status/status.go#L1-L110)

The status bar serves multiple functions:
- Displaying help information with current key bindings
- Showing temporary status messages (success, warnings, errors)
- Providing visual feedback for user actions
- Supporting full-screen help mode toggle

Status messages automatically clear after a configurable timeout period, ensuring the interface remains uncluttered.

## Component Composition and Integration

The TUI components are composed and integrated through the main application model in `tui.go`, which orchestrates the various UI elements.

```mermaid
sequenceDiagram
participant AppModel as appModel
participant Page as Page
participant Dialog as DialogCmp
participant Status as StatusCmp
participant Completions as Completions
AppModel->>AppModel : Init()
AppModel->>Page : Init()
AppModel->>Status : Init()
AppModel->>AppModel : EnableMouseAllMotion
loop Message Processing
AppModel->>AppModel : Update(msg)
alt Dialog Active
AppModel->>Dialog : Update(msg)
else Completion Active
AppModel->>Completions : Update(msg)
else
AppModel->>Page : Update(msg)
end
AppModel->>Status : Update(msg)
end
AppModel->>AppModel : View()
AppModel->>Page : View()
AppModel->>Status : View()
AppModel->>Dialog : GetLayers()
AppModel->>Completions : View()
AppModel->>AppModel : Join components vertically
AppModel->>AppModel : Create canvas with layers
```

**Diagram sources**
- [internal/tui/tui.go](file://internal/tui/tui.go#L80-L120)

**Section sources**
- [internal/tui/tui.go](file://internal/tui/tui.go#L1-L624)

The `appModel` struct serves as the central coordinator for the TUI, managing:
- Page navigation between different views
- Dialog management for modal interactions
- Status message handling and display
- Completion menu positioning and behavior
- Window resize events and layout adjustments

Components are integrated through a layered rendering approach where the main page content is rendered first, followed by the status bar, with dialogs and completion menus overlaid as needed. This ensures proper visual hierarchy and interaction precedence.

## Responsive Behavior and Terminal Resizing

The TUI system implements sophisticated responsive behavior to adapt to different terminal sizes and user interactions.

```mermaid
flowchart TD
Start([Window Resize]) --> CheckSize["Check wWidth < 25 or wHeight < 15"]
CheckSize --> |Too Small| ShowError["Display 'Window too small!' message"]
CheckSize --> |Adequate| UpdateDimensions["Update width and height"]
UpdateDimensions --> UpdateStatus["Update status bar height"]
UpdateStatus --> UpdatePages["Update all page components"]
UpdatePages --> UpdateDialogs["Update dialog positions and sizes"]
UpdateDialogs --> ReturnCmd["Return batch command"]
subgraph "Help Mode Adjustment"
UpdateDimensions --> CheckHelp["Check showingFullHelp"]
CheckHelp --> |True| AdjustHeight["height -= 5"]
CheckHelp --> |False| AdjustNormal["height -= 2"]
end
```

**Diagram sources**
- [internal/tui/tui.go](file://internal/tui/tui.go#L400-L450)

**Section sources**
- [internal/tui/tui.go](file://internal/tui/tui.go#L400-L450)

The responsive behavior is managed through several mechanisms:

- **Minimum Size Detection**: When the terminal is too small (less than 25 columns or 15 rows), a friendly error message is displayed instead of the main interface
- **Dynamic Height Adjustment**: The available height for content is adjusted based on whether full help is displayed (reducing height by 5) or normal mode (reducing by 2)
- **Component Resizing**: All sizeable components receive the new dimensions and adjust their internal layout accordingly
- **Layout Recalculation**: The sidebar dynamically calculates how many items to display in each section based on available height, ensuring balanced content distribution

The `handleWindowResize` method in `appModel` coordinates the resizing process, ensuring all components are updated consistently. The sidebar's `calculateAvailableHeight` and `getDynamicLimits` methods work together to distribute available space optimally among its sections.

## Performance Considerations

The TUI system incorporates several performance optimizations to handle large message histories and frequent updates efficiently.

### Message History Rendering
For rendering large message histories, the system uses:

- **Virtualization**: The `exp/list` component only renders visible items, significantly reducing memory usage and rendering time
- **Efficient Updates**: Messages are updated in place when possible, minimizing re-renders
- **Batch Processing**: Multiple updates are batched together to reduce rendering overhead

```mermaid
flowchart TD
Start([New Message Event]) --> CheckExists["Check if message exists"]
CheckExists --> |Exists| Discard["Discard duplicate"]
CheckExists --> |New| RouteRole["Route by message role"]
RouteRole --> UserMsg["Handle user message"]
RouteRole --> AssistantMsg["Handle assistant message"]
RouteRole --> ToolMsg["Handle tool message"]
UserMsg --> UpdateTimestamp["Update lastUserMessageTime"]
UserMsg --> AppendItem["Append to list"]
AssistantMsg --> FindExisting["Find existing message"]
FindExisting --> |Found| UpdateContent["Update message content"]
FindExisting --> |Not Found| HandleNew["Handle new assistant message"]
ToolMsg --> FindToolCall["Find tool call by ID"]
FindToolCall --> |Found| UpdateResult["Update tool result"]
FindToolCall --> |Not Found| HandleChild["Handle child session"]
```

**Diagram sources**
- [internal/tui/components/chat/chat.go](file://internal/tui/components/chat/chat.go#L200-L300)

**Section sources**
- [internal/tui/components/chat/chat.go](file://internal/tui/components/chat/chat.go#L200-L300)

### Update Optimization
The system optimizes updates through:

- **Selective Processing**: Only messages belonging to the current session are processed in the main message list
- **Efficient Lookups**: Maps and indexes are used to quickly find existing messages and tool calls
- **Batch Commands**: Multiple UI updates are combined into single batch commands to minimize rendering cycles

### Memory Management
Memory usage is controlled by:

- **Map-based Storage**: Using `csync.Map` for thread-safe, efficient storage of file histories
- **On-demand Loading**: Session data is loaded only when needed, reducing initial memory footprint
- **Garbage Collection**: Unused components and data are properly cleaned up when navigating between sessions

## Customization and Configuration

The TUI layout and behavior can be customized through configuration options and theme overrides.

### Configuration Options
The system supports configuration through:

- **Theme Customization**: The `styles` package allows complete theme overrides for colors, fonts, and styling
- **Key Binding Configuration**: Custom key mappings can be defined to modify keyboard shortcuts
- **Layout Preferences**: Users can configure compact mode and other display preferences

### Theme System
The theme system is implemented through:

```mermaid
classDiagram
class Theme {
+BgBase string
+Primary string
+Secondary string
+Success string
+Warning string
+Error string
+S() *StyleSet
}
class StyleSet {
+Base lipgloss.Style
+Help help.Styles
+Text lipgloss.Style
+Muted lipgloss.Style
+Subtle lipgloss.Style
}
Theme --> StyleSet : "contains"
```

**Diagram sources**
- [internal/tui/styles/theme.go](file://internal/tui/styles/theme.go)

The theme system allows users to customize:
- Color palette for all UI elements
- Styling for text, borders, and backgrounds
- Help section appearance
- Status message colors and formatting

Customization can be achieved by modifying the configuration files or by creating custom theme implementations that adhere to the expected interfaces.
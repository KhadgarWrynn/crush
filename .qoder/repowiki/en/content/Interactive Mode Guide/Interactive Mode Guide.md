# Interactive Mode Guide

<cite>
**Referenced Files in This Document**   
- [main.go](file://main.go)
- [internal/tui/tui.go](file://internal/tui/tui.go)
- [internal/tui/keys.go](file://internal/tui/keys.go)
- [internal/tui/styles/theme.go](file://internal/tui/styles/theme.go)
- [internal/tui/page/chat/chat.go](file://internal/tui/page/chat/chat.go)
- [internal/tui/components/chat/chat.go](file://internal/tui/components/chat/chat.go)
- [internal/tui/components/chat/messages/messages.go](file://internal/tui/components/chat/messages/messages.go)
- [internal/tui/components/chat/messages/renderer.go](file://internal/tui/components/chat/messages/renderer.go)
</cite>

## Table of Contents
1. [Main Layout](#main-layout)
2. [Keyboard Navigation](#keyboard-navigation)
3. [Command Palette](#command-palette)
4. [Status Indicators](#status-indicators)
5. [Chat Features](#chat-features)
6. [TUI Components](#tui-components)
7. [PubSub Events](#pubsub-events)
8. [Accessibility](#accessibility)
9. [Performance Tips](#performance-tips)
10. [Customization](#customization)

## Main Layout

The Crush's Bubble Tea TUI interactive mode features a comprehensive layout designed for efficient interaction with AI agents. The interface consists of four primary components: chat interface, sidebar, status bar, and command palette.

The main layout is managed by the `appModel` struct in `internal/tui/tui.go`, which coordinates all UI components and handles state management. The layout adapts based on window size and user preferences, with a compact mode activated when the terminal width is below 120 characters or height is below 30 lines.

In standard mode, the interface displays:
- **Chat interface**: The primary area for message exchange, occupying the left portion of the screen
- **Sidebar**: Shows session details, file tree, and LSP diagnostics on the right side with a fixed width of 31 characters
- **Status bar**: Located at the bottom, displaying AI status, tool execution, and key bindings
- **Command palette**: A dialog overlay accessible via keyboard shortcuts for executing commands

When in compact mode, the sidebar is hidden and can be toggled as an overlay panel. The header displays session information and model status in this mode.

```mermaid
graph TD
A[Main Application] --> B[Chat Interface]
A --> C[Sidebar]
A --> D[Status Bar]
A --> E[Command Palette]
A --> F[Dialogs]
B --> G[Message List]
B --> H[Editor]
C --> I[Session Details]
C --> J[File Tree]
C --> K[LSP Diagnostics]
D --> L[AI Thinking Status]
D --> M[Tool Execution]
D --> N[Key Bindings]
```

**Diagram sources**
- [internal/tui/tui.go](file://internal/tui/tui.go#L1-L624)
- [internal/tui/page/chat/chat.go](file://internal/tui/page/chat/chat.go#L1-L1052)

**Section sources**
- [internal/tui/tui.go](file://internal/tui/tui.go#L1-L624)
- [internal/tui/page/chat/chat.go](file://internal/tui/page/chat/chat.go#L1-L1052)

## Keyboard Navigation

The TUI provides comprehensive keyboard navigation for efficient interaction without requiring a mouse. Navigation is implemented through the `KeyMap` struct in `internal/tui/keys.go` and integrated throughout the application components.

Movement between interface elements follows a logical flow:
- **Tab key**: Cycles focus between the chat message area and input editor
- **Arrow keys**: Navigate through message history and sidebar elements
- **Page Up/Down**: Scroll through the chat history
- **Home/End**: Jump to the beginning or end of messages

Message editing features include:
- **Arrow keys**: Move cursor within the input editor
- **Ctrl+A**: Move cursor to beginning of line
- **Ctrl+E**: Move cursor to end of line
- **Ctrl+K**: Delete from cursor to end of line
- **Ctrl+U**: Delete from cursor to beginning of line
- **Ctrl+W**: Delete previous word
- **Ctrl+H**: Delete previous character (backspace)

Tool approval is handled through dedicated key bindings:
- When a tool requires permission, the interface displays a status message
- The user can approve or deny through the command palette or by using the appropriate command binding
- Approved tools are executed immediately, while denied tools are skipped

```mermaid
graph TD
A[Keyboard Input] --> B{Focused Component}
B --> C[Chat Interface]
B --> D[Input Editor]
B --> E[Sidebar]
C --> F[Message Navigation]
C --> G[Message Selection]
D --> H[Text Editing]
D --> I[Command Entry]
E --> J[Element Selection]
J --> K[File Operations]
J --> L[Session Management]
```

**Diagram sources**
- [internal/tui/keys.go](file://internal/tui/keys.go#L1-L41)
- [internal/tui/components/chat/editor/editor.go](file://internal/tui/components/chat/editor/editor.go)

**Section sources**
- [internal/tui/keys.go](file://internal/tui/keys.go#L1-L41)
- [internal/tui/components/chat/editor/editor.go](file://internal/tui/components/chat/editor/editor.go)

## Command Palette

The command palette is a central feature for executing actions within the TUI, accessible via the `Ctrl+P` keyboard shortcut. It supports a variety of commands prefixed with `/` for quick execution.

The command system is implemented in `internal/tui/components/dialogs/commands/commands.go` and integrated with the main application through the `commands.CommandDialog` component. The available commands include:

- **/session**: Create a new chat session or switch between existing sessions
- **/clear**: Clear the current session history
- **/help**: Display help information and available commands
- **/model**: Switch between available AI models
- **/compact**: Toggle compact mode for smaller terminal windows
- **/files**: Open the file picker to attach files to messages
- **/yolo**: Toggle YOLO (You Only Let Once) mode, which skips permission requests
- **/quit**: Exit the application

The command palette also supports argument input for commands that require additional parameters. For example, `/session new-project` would create a new session named "new-project". Command history is maintained and accessible via up/down arrow keys when the command palette is open.

```mermaid
sequenceDiagram
participant User
participant TUI
participant CommandDialog
participant ActionHandler
User->>TUI : Press Ctrl+P
TUI->>CommandDialog : OpenDialogMsg
CommandDialog->>TUI : Display command palette
User->>CommandDialog : Type "/session"
CommandDialog->>CommandDialog : Show command suggestions
User->>CommandDialog : Select "/session" and enter name
CommandDialog->>ActionHandler : Execute command
ActionHandler->>TUI : Create new session
TUI->>User : Update interface with new session
```

**Diagram sources**
- [internal/tui/components/dialogs/commands/commands.go](file://internal/tui/components/dialogs/commands/commands.go)
- [internal/tui/components/dialogs/commands/arguments.go](file://internal/tui/components/dialogs/commands/arguments.go)

**Section sources**
- [internal/tui/components/dialogs/commands/commands.go](file://internal/tui/components/dialogs/commands/commands.go)
- [internal/tui/components/dialogs/commands/arguments.go](file://internal/tui/components/dialogs/commands/arguments.go)

## Status Indicators

The TUI provides comprehensive status indicators to keep users informed about system state, AI processing, and tool execution. These indicators are managed by the `status.StatusCmp` component in `internal/tui/components/core/status/status.go`.

AI thinking status is displayed in the status bar with visual indicators:
- **Thinking animation**: A spinning animation appears when the AI is processing a request
- **Thinking duration**: When thinking is complete, the duration is displayed
- **Finish reason**: Indicates how the response was completed (end turn, canceled, error)

Tool execution status is shown through color-coded icons and text:
- **Pending**: Yellow pending icon when a tool is waiting for execution
- **Success**: Green checkmark when a tool completes successfully
- **Error**: Red error icon when a tool fails
- **Canceled**: Gray pending icon when a tool is canceled

LSP (Language Server Protocol) diagnostics are displayed in the sidebar and include:
- **Online status**: Green indicator when LSP servers are connected
- **Busy status**: Yellow indicator when LSP servers are processing
- **Error status**: Red indicator when LSP servers encounter issues
- **Offline status**: Gray indicator when LSP servers are disconnected

The status bar also shows keyboard shortcuts and available actions based on the current context, providing users with guidance on available functionality.

```mermaid
stateDiagram-v2
[*] --> Idle
Idle --> Thinking : AI receives prompt
Thinking --> ToolExecution : AI calls tool
ToolExecution --> Thinking : Tool returns result
Thinking --> Complete : AI finishes response
ToolExecution --> ToolError : Tool fails
ToolError --> Thinking : AI handles error
ToolExecution --> ToolCanceled : User cancels
ToolCanceled --> Idle
Complete --> Idle
```

**Diagram sources**
- [internal/tui/components/core/status/status.go](file://internal/tui/components/core/status/status.go)
- [internal/tui/components/chat/messages/messages.go](file://internal/tui/components/chat/messages/messages.go)

**Section sources**
- [internal/tui/components/core/status/status.go](file://internal/tui/components/core/status/status.go)
- [internal/tui/components/chat/messages/messages.go](file://internal/tui/components/chat/messages/messages.go)

## Chat Features

The chat interface provides rich features for message interaction, including message streaming, code block rendering, and inline tool previews.

### Message Streaming
Messages are streamed in real-time as they are generated by the AI. The streaming is handled by the `messageListCmp` in `internal/tui/components/chat/chat.go`, which updates the display incrementally as new content arrives. This provides immediate feedback to users without waiting for complete responses.

### Code Block Rendering
Code blocks within messages are syntax-highlighted based on language type. The rendering is managed by the `highlight` package and `styles.GetMarkdownRenderer` function. Supported languages include:
- **Programming languages**: Go, Python, JavaScript, TypeScript, Java, C++, Rust
- **Configuration formats**: JSON, YAML, TOML, XML
- **Markup languages**: HTML, CSS, Markdown

Code blocks are displayed with line numbers, appropriate syntax highlighting, and copy functionality. Users can copy entire code blocks or selected portions to the clipboard.

### Inline Tool Previews
Tool calls are rendered inline within the chat interface, showing both the tool parameters and results. The `toolCallCmp` component in `internal/tui/components/chat/messages/renderer.go` handles the rendering of different tool types:

- **Bash**: Displays command and output
- **View**: Shows file content with syntax highlighting
- **Edit**: Renders diff between original and modified content
- **Write**: Displays file path and content to be written
- **Fetch**: Shows URL and fetched content
- **Download**: Displays download URL and destination path
- **Glob**: Shows pattern and matching files
- **Grep**: Displays search pattern and matching lines
- **List**: Shows directory path and contents
- **Sourcegraph**: Displays search query and results
- **Diagnostics**: Shows project diagnostic information

```mermaid
graph TD
A[Incoming Message] --> B{Message Type}
B --> C[User Message]
B --> D[Assistant Message]
B --> E[Tool Call]
C --> F[Render with user styling]
D --> G{Has content?}
G --> H[Render text with markdown]
G --> I[Show thinking animation]
E --> J{Tool type}
J --> K[Bash]
J --> L[View]
J --> M[Edit]
J --> N[Write]
J --> O[Fetch]
J --> P[Download]
J --> Q[Glob]
J --> R[Grep]
J --> S[List]
J --> T[Sourcegraph]
J --> U[Diagnostics]
K --> V[Render command and output]
L --> W[Render file with syntax highlighting]
M --> X[Render diff]
N --> Y[Render file path and content]
O --> Z[Render URL and content]
P --> AA[Render URL and path]
Q --> AB[Render pattern and files]
R --> AC[Render pattern and lines]
S --> AD[Render path and contents]
T --> AE[Render query and results]
U --> AF[Render diagnostic information]
```

**Diagram sources**
- [internal/tui/components/chat/messages/messages.go](file://internal/tui/components/chat/messages/messages.go)
- [internal/tui/components/chat/messages/renderer.go](file://internal/tui/components/chat/messages/renderer.go)

**Section sources**
- [internal/tui/components/chat/messages/messages.go](file://internal/tui/components/chat/messages/messages.go)
- [internal/tui/components/chat/messages/renderer.go](file://internal/tui/components/chat/messages/renderer.go)

## TUI Components

The TUI is built from a collection of reusable components located in `internal/tui/components`. These components follow a modular design pattern, allowing for consistent behavior and appearance across the application.

### Core Components
- **Layout**: Manages component positioning and sizing in `internal/tui/components/core/layout/layout.go`
- **Status**: Handles status bar display and updates in `internal/tui/components/core/status/status.go`
- **Core**: Provides shared utilities and styling in `internal/tui/components/core/core.go`

### Chat Components
- **Editor**: Input field for message composition in `internal/tui/components/chat/editor/editor.go`
- **Header**: Session information display in `internal/tui/components/chat/header/header.go`
- **Messages**: Message list and rendering in `internal/tui/components/chat/messages/messages.go`
- **Sidebar**: Side panel with session details in `internal/tui/components/chat/sidebar/sidebar.go`
- **Splash**: Onboarding and welcome screen in `internal/tui/components/chat/splash/splash.go`

### Dialog Components
- **Commands**: Command palette implementation in `internal/tui/components/dialogs/commands/commands.go`
- **Compact**: Session summarization dialog in `internal/tui/components/dialogs/compact/compact.go`
- **Filepicker**: File selection dialog in `internal/tui/components/dialogs/filepicker/filepicker.go`
- **Models**: Model selection dialog in `internal/tui/components/dialogs/models/models.go`
- **Permissions**: Permission request dialog in `internal/tui/components/dialogs/permissions/permissions.go`
- **Quit**: Exit confirmation dialog in `internal/tui/components/dialogs/quit/quit.go`
- **Sessions**: Session management dialog in `internal/tui/components/dialogs/sessions/sessions.go`

### Other Components
- **Animations**: Loading animations in `internal/tui/components/anim/anim.go`
- **Completions**: Auto-completion suggestions in `internal/tui/components/completions/completions.go`
- **Files**: File tree display in `internal/tui/components/files/files.go`
- **Image**: Image display in `internal/tui/components/image/image.go`
- **Logo**: Application logo in `internal/tui/components/logo/logo.go`
- **LSP**: LSP status indicators in `internal/tui/components/lsp/lsp.go`
- **MCP**: MCP status indicators in `internal/tui/components/mcp/mcp.go`

```mermaid
graph TD
A[TUI Components] --> B[Core]
A --> C[Chat]
A --> D[Dialogs]
A --> E[Other]
B --> F[Layout]
B --> G[Status]
B --> H[Core]
C --> I[Editor]
C --> J[Header]
C --> K[Messages]
C --> L[Sidebar]
C --> M[Splash]
D --> N[Commands]
D --> O[Compact]
D --> P[Filepicker]
D --> Q[Models]
D --> R[Permissions]
D --> S[Quit]
D --> T[Sessions]
E --> U[Animations]
E --> V[Completions]
E --> W[Files]
E --> X[Image]
E --> Y[Logo]
E --> Z[LSP]
E --> AA[MCP]
```

**Diagram sources**
- [internal/tui/components](file://internal/tui/components)
- [internal/tui/components/core/core.go](file://internal/tui/components/core/core.go)

**Section sources**
- [internal/tui/components](file://internal/tui/components)
- [internal/tui/components/core/core.go](file://internal/tui/components/core/core.go)

## PubSub Events

The TUI uses a publish-subscribe (PubSub) pattern for event-driven updates, implemented in `internal/pubsub`. This architecture allows components to react to state changes without direct dependencies.

The PubSub system is managed by the `Broker` in `internal/pubsub/broker.go` and supports typed events for type safety. Key event types include:

- **Session events**: Triggered when sessions are created, updated, or deleted
- **Message events**: Published when messages are created or updated
- **Permission events**: Notified when permission requests are made or resolved
- **Agent events**: Emitted when AI agent state changes (thinking, tool execution)
- **LSP events**: Broadcast when LSP server status changes
- **File events**: Published when file system changes are detected

Components subscribe to relevant events and update their state accordingly. For example, the message list component subscribes to message events and updates the display when new messages arrive. The sidebar subscribes to session events and refreshes session details when they change.

The event flow follows this pattern:
1. A component emits an event through the PubSub broker
2. The broker notifies all subscribers to that event type
3. Subscribers process the event and update their internal state
4. Components that implement the Bubble Tea `Update` method return commands to trigger UI updates

This decoupled architecture enables responsive updates while maintaining separation of concerns between components.

```mermaid
sequenceDiagram
participant ComponentA
participant Broker
participant ComponentB
participant ComponentC
ComponentA->>Broker : Publish event
Broker->>ComponentB : Notify subscribers
Broker->>ComponentC : Notify subscribers
ComponentB->>ComponentB : Update state
ComponentC->>ComponentC : Update state
ComponentB->>ComponentB : Return update command
ComponentC->>ComponentC : Return update command
ComponentB->>ComponentA : UI updated
ComponentC->>ComponentA : UI updated
```

**Diagram sources**
- [internal/pubsub/broker.go](file://internal/pubsub/broker.go)
- [internal/pubsub/events.go](file://internal/pubsub/events.go)

**Section sources**
- [internal/pubsub/broker.go](file://internal/pubsub/broker.go)
- [internal/pubsub/events.go](file://internal/pubsub/events.go)

## Accessibility

The TUI is designed with accessibility in mind, supporting screen readers and keyboard navigation for users with various needs.

Screen reader compatibility is achieved through:
- **Semantic structure**: Components are organized in a logical hierarchy that screen readers can navigate
- **Descriptive labels**: UI elements include descriptive text for screen reader interpretation
- **Focus management**: Clear focus indicators show which element is currently active
- **Keyboard navigation**: Full keyboard access to all features without requiring a mouse

Accessibility features include:
- **High contrast mode**: Theme settings provide high contrast color schemes for users with visual impairments
- **Text scaling**: Font sizes can be adjusted through terminal settings
- **Keyboard shortcuts**: All functionality is accessible via keyboard for users who cannot use a mouse
- **Status announcements**: Important state changes are announced through status messages
- **Error feedback**: Error messages are clearly presented and include guidance for resolution

The application follows accessibility best practices by:
- Ensuring all interactive elements are focusable and operable via keyboard
- Providing visible focus indicators
- Using sufficient color contrast
- Organizing content in a logical reading order
- Providing text alternatives for non-text content
- Ensuring all functionality is available from a keyboard

```mermaid
graph TD
A[Accessibility Features] --> B[Screen Reader Support]
A --> C[Keyboard Navigation]
A --> D[Visual Accessibility]
A --> E[Error Handling]
B --> F[Semantic Structure]
B --> G[Descriptive Labels]
B --> H[Status Announcements]
C --> I[Focus Management]
C --> J[Keyboard Shortcuts]
C --> K[No Mouse Required]
D --> L[High Contrast Mode]
D --> M[Text Scaling]
D --> N[Color Contrast]
E --> O[Clear Error Messages]
E --> P[Resolution Guidance]
```

**Diagram sources**
- [internal/tui/components/core/core.go](file://internal/tui/components/core/core.go)
- [internal/tui/styles/theme.go](file://internal/tui/styles/theme.go)

**Section sources**
- [internal/tui/components/core/core.go](file://internal/tui/components/core/core.go)
- [internal/tui/styles/theme.go](file://internal/tui/styles/theme.go)

## Performance Tips

To ensure optimal performance with large sessions and high-frequency updates, consider the following tips:

### Large Sessions
- **Enable compact mode**: Use `/compact` command or `Ctrl+P` then "Toggle Compact Mode" to reduce visual complexity
- **Summarize sessions**: When token usage reaches 95% of context window, the auto-summarize feature triggers to preserve important information
- **Archive old sessions**: Close completed sessions to free up memory
- **Limit message history**: Configure message retention settings to automatically remove older messages

### High-Frequency Updates
- **Throttle mouse events**: The application filters mouse wheel events to prevent excessive updates (limited to 15ms intervals)
- **Batch updates**: Multiple UI updates are batched into single render operations
- **Virtualized lists**: Message lists use virtualization to render only visible items
- **Efficient rendering**: Components only re-render when their state changes

### Resource Management
- **Close unused LSP servers**: Disable LSP servers for languages not currently in use
- **Limit file watching**: Configure file watch limits to prevent excessive file system monitoring
- **Manage attachments**: Be mindful of file attachment sizes to prevent memory issues
- **Monitor AI usage**: Track token usage to avoid hitting rate limits

### Configuration
Performance can be optimized through configuration settings in `crush.json`:
- Adjust `compactMode` setting based on terminal size
- Configure `disableAutoSummarize` to control automatic session summarization
- Set `diffMode` for inline or side-by-side diff display
- Adjust `think` setting for AI thinking mode

```mermaid
flowchart TD
A[Performance Issues] --> B{Type of Issue}
B --> C[Large Sessions]
B --> D[High-Frequency Updates]
B --> E[Resource Usage]
C --> F[Enable Compact Mode]
C --> G[Summarize Sessions]
C --> H[Archive Old Sessions]
C --> I[Limit Message History]
D --> J[Throttle Mouse Events]
D --> K[Batch Updates]
D --> L[Use Virtualized Lists]
D --> M[Efficient Rendering]
E --> N[Close Unused LSP Servers]
E --> O[Limit File Watching]
E --> P[Manage Attachments]
E --> Q[Monitor AI Usage]
```

**Diagram sources**
- [internal/tui/tui.go](file://internal/tui/tui.go)
- [internal/tui/page/chat/chat.go](file://internal/tui/page/chat/chat.go)

**Section sources**
- [internal/tui/tui.go](file://internal/tui/tui.go)
- [internal/tui/page/chat/chat.go](file://internal/tui/page/chat/chat.go)

## Customization

The TUI supports extensive customization through theme settings and key bindings, allowing users to personalize their experience.

### Theme Customization
Themes are managed in `internal/tui/styles/theme.go` and support the following customization options:

- **Color schemes**: Choose from predefined themes or create custom color combinations
- **Font styles**: Configure text formatting including bold, italic, and underline
- **Spacing**: Adjust padding and margins for UI elements
- **Borders**: Customize border styles and colors
- **Icons**: Modify icon display for various UI elements

The theme system uses the `Theme` struct which defines colors for:
- Primary, secondary, and tertiary accents
- Background and foreground colors at various intensities
- Success, error, warning, and info states
- Border and focus indicators

Users can switch themes using the theme manager API:
```go
manager := styles.DefaultManager()
manager.SetTheme("dark") // or "light", "charmtone", etc.
```

### Key Binding Customization
Key bindings are defined in the `KeyMap` struct in `internal/tui/keys.go` and can be customized to match user preferences.

Default key bindings include:
- **Ctrl+C**: Quit application
- **Ctrl+G**: Toggle help
- **Ctrl+P**: Open command palette
- **Ctrl+Z**: Suspend application
- **Ctrl+S**: Switch sessions

Custom key bindings can be implemented by:
1. Creating a new `KeyMap` instance
2. Modifying the binding properties
3. Setting it as the application key map

```go
keyMap := tui.DefaultKeyMap()
keyMap.Quit = key.NewBinding(
    key.WithKeys("esc"),
    key.WithHelp("esc", "quit"),
)
```

Additional customization options include:
- **Editor settings**: Configure input field appearance and behavior
- **Markdown rendering**: Customize how markdown content is displayed
- **Diff display**: Choose between inline or side-by-side diff formats
- **Animation settings**: Adjust animation speed and appearance
- **Status bar layout**: Configure which information is displayed

```mermaid
graph TD
A[Customization] --> B[Themes]
A --> C[Key Bindings]
A --> D[Editor Settings]
A --> E[Markdown Rendering]
A --> F[Diff Display]
A --> G[Animations]
A --> H[Status Bar]
B --> I[Color Schemes]
B --> J[Font Styles]
B --> K[Spacing]
B --> L[Borders]
B --> M[Icons]
C --> N[Default Bindings]
C --> O[Custom Bindings]
C --> P[Binding Management]
```

**Diagram sources**
- [internal/tui/styles/theme.go](file://internal/tui/styles/theme.go)
- [internal/tui/keys.go](file://internal/tui/keys.go)

**Section sources**
- [internal/tui/styles/theme.go](file://internal/tui/styles/theme.go)
- [internal/tui/keys.go](file://internal/tui/keys.go)
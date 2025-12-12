# TUI and Terminal Compatibility

<cite>
**Referenced Files in This Document**   
- [tui.go](file://internal/tui/tui.go)
- [ansi.go](file://internal/ansiext/ansi.go)
- [editor.go](file://internal/tui/components/chat/editor/editor.go)
- [layout.go](file://internal/tui/components/core/layout/layout.go)
- [renderer.go](file://internal/tui/components/chat/messages/renderer.go)
- [theme.go](file://internal/tui/styles/theme.go)
- [keys.go](file://internal/tui/keys.go)
- [status.go](file://internal/tui/components/core/status/status.go)
- [messages.go](file://internal/tui/components/chat/messages/messages.go)
- [chat.go](file://internal/tui/components/chat/chat.go)
- [header.go](file://internal/tui/components/chat/header/header.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Terminal Requirements](#terminal-requirements)
3. [Color Display Issues](#color-display-issues)
4. [Layout and Rendering Problems](#layout-and-rendering-problems)
5. [Keyboard Input Troubleshooting](#keyboard-input-troubleshooting)
6. [Terminal-Specific Compatibility](#terminal-specific-compatibility)
7. [Cursor and Animation Issues](#cursor-and-animation-issues)
8. [Configuration and Fallback Options](#configuration-and-fallback-options)
9. [Conclusion](#conclusion)

## Introduction
This document provides comprehensive guidance for diagnosing and resolving TUI (Text User Interface) rendering and terminal compatibility issues in the CRUSH application. The TUI system is built using the Bubble Tea framework and relies on ANSI escape codes, UTF-8 encoding, and proper terminal capabilities for correct operation. This guide covers common problems such as incorrect color display, broken layouts, keyboard input not registering, cursor positioning issues, screen clearing problems, and animation glitches. It also addresses compatibility with specific terminal emulators like tmux, screen, and Windows Console, providing solutions for issues like garbled output and non-functional keys.

**Section sources**
- [tui.go](file://internal/tui/tui.go#L52-L74)
- [theme.go](file://internal/tui/styles/theme.go#L27-L94)

## Terminal Requirements
The CRUSH application requires terminals with specific capabilities to function correctly. The primary requirements include ANSI escape code support and UTF-8 encoding. ANSI escape codes are essential for controlling text formatting, color, cursor positioning, and screen clearing operations. UTF-8 encoding is required for proper display of special characters, icons, and international text.

The application uses the `github.com/charmbracelet/x/ansi` package to handle ANSI escape sequences for text manipulation and the `github.com/charmbracelet/lipgloss/v2` package for styling and layout. These libraries depend on the terminal's ability to interpret standard ANSI/VT100 escape sequences for cursor movement, text formatting, and color rendering.

For optimal experience, terminals should support 256-color mode or true color (24-bit color) for accurate color representation as defined in the application's theme system. The theme system in `theme.go` defines color palettes and styling rules that rely on the terminal's color capabilities.

```mermaid
graph TD
A[Terminal Requirements] --> B[ANSI Escape Code Support]
A --> C[UTF-8 Encoding]
A --> D[256-Color or True Color Support]
B --> E[Cursor Positioning]
B --> F[Text Formatting]
B --> G[Color Rendering]
C --> H[Special Characters]
C --> I[Icons Display]
D --> J[Accurate Color Representation]
D --> K[Theme Fidelity]
```

**Diagram sources**
- [tui.go](file://internal/tui/tui.go#L10-11)
- [theme.go](file://internal/tui/styles/theme.go#L27-L94)
- [ansi.go](file://internal/ansiext/ansi.go#L6)

**Section sources**
- [tui.go](file://internal/tui/tui.go#L10-11)
- [theme.go](file://internal/tui/styles/theme.go#L27-L94)
- [ansi.go](file://internal/ansiext/ansi.go#L6)

## Color Display Issues
Color display problems in the CRUSH application typically stem from terminal incompatibility with the application's color requirements. The application uses a sophisticated theming system defined in `theme.go` that relies on ANSI escape codes for color rendering. Issues such as incorrect or missing colors occur when terminals cannot properly interpret these escape sequences.

The application's color system is implemented through the `Theme` struct which defines color properties for various UI elements including primary, secondary, success, error, and warning states. When colors appear incorrect, it's often due to the terminal's color palette differing from the expected values or the terminal operating in a limited color mode (e.g., 16-color mode instead of 256-color mode).

For control characters and special symbols, the application uses the `ansiext.Escape` function to replace control characters with their Unicode Control Picture representations. This ensures that characters like NULL (0x00) through UNIT SEPARATOR (0x1F) are displayed correctly as visible symbols (␀ through ␟) rather than causing display issues.

```mermaid
classDiagram
class Theme {
+string Name
+bool IsDark
+color.Color Primary
+color.Color Secondary
+color.Color Success
+color.Color Error
+color.Color Warning
+color.Color BgBase
+color.Color FgBase
+Styles S()
}
class Styles {
+lipgloss.Style Base
+lipgloss.Style Success
+lipgloss.Style Error
+lipgloss.Style Warning
+lipgloss.Style Info
+ansi.StyleConfig Markdown
}
Theme --> Styles : "has"
Theme --> color.Color : "defines"
Styles --> lipgloss.Style : "contains"
```

**Diagram sources**
- [theme.go](file://internal/tui/styles/theme.go#L27-L94)
- [ansi.go](file://internal/ansiext/ansi.go#L9-L25)

**Section sources**
- [theme.go](file://internal/tui/styles/theme.go#L27-L94)
- [ansi.go](file://internal/ansiext/ansi.go#L9-L25)

## Layout and Rendering Problems
Layout and rendering issues in the CRUSH application are typically related to terminal window size, character width calculations, and proper handling of Unicode characters. The application uses a responsive layout system that adjusts component sizes based on available window dimensions, as implemented in the `handleWindowResize` method in `tui.go`.

Common layout problems include broken UI elements, misaligned text, and components that don't resize properly. These issues often occur when the terminal window is too small (less than 25 characters wide or 15 characters high) or when the terminal doesn't properly report its dimensions. The application displays a "Window too small!" message when dimensions fall below the minimum requirements.

The layout system relies on the `Sizeable` interface defined in `layout.go`, which requires components to implement `SetSize` and `GetSize` methods. Components like the editor and message list use these methods to adjust their dimensions and content wrapping based on available space. Issues can arise when terminals don't properly handle character width calculations, particularly with Unicode characters that may be displayed as double-width.

```mermaid
flowchart TD
A[Layout Problem] --> B{Window Size}
B --> |Too Small| C[Display "Window too small!"]
B --> |Adequate| D{Character Width}
D --> |Incorrect| E[Unicode Rendering Issues]
D --> |Correct| F{Component Sizing}
F --> |Failed| G[Check Sizeable Interface]
F --> |Success| H[Normal Rendering]
G --> I[Verify SetSize Implementation]
I --> J[Check lipgloss.Width Calculations]
```

**Diagram sources**
- [tui.go](file://internal/tui/tui.go#L367-L404)
- [layout.go](file://internal/tui/components/core/layout/layout.go#L16-L18)

**Section sources**
- [tui.go](file://internal/tui/tui.go#L367-L404)
- [layout.go](file://internal/tui/components/core/layout/layout.go#L16-L18)

## Keyboard Input Troubleshooting
Keyboard input issues in the CRUSH application are typically related to key binding conflicts, terminal key sequence interpretation, or missing keyboard event handling. The application uses the Bubble Tea framework's keyboard event system to capture and process key presses, with default key bindings defined in `keys.go`.

Common problems include keys not registering, unexpected behavior when pressing certain keys, or key combinations not working as documented. The application defines standard key bindings such as Ctrl+C for quit, Ctrl+G for help, Ctrl+P for commands, Ctrl+Z for suspend, and Ctrl+S for sessions. Issues can occur when terminals intercept these key combinations before they reach the application (e.g., terminal multiplexers like tmux or screen) or when the terminal doesn't properly send the expected escape sequences.

The application handles keyboard input through the `handleKeyPressMsg` method in `tui.go`, which processes key events and routes them to the appropriate handlers. For components that support text input like the editor, additional key bindings are handled directly by the component. The editor component, for example, handles Enter to send messages, Ctrl+R for attachment deletion, and slash (/) to trigger command completions.

```mermaid
sequenceDiagram
participant Terminal
participant Application
participant Component
Terminal->>Application : Key Press Event
Application->>Application : handleKeyPressMsg()
Application->>Application : Check global bindings
alt Global Shortcut
Application->>Application : Execute global command
else Component Focus
Application->>Component : Forward key event
Component->>Component : Process key-specific logic
Component->>Application : Return command
end
Application->>Terminal : Update UI
```

**Diagram sources**
- [tui.go](file://internal/tui/tui.go#L407-L496)
- [keys.go](file://internal/tui/keys.go#L7-L40)
- [editor.go](file://internal/tui/components/chat/editor/editor.go#L262-L364)

**Section sources**
- [tui.go](file://internal/tui/tui.go#L407-L496)
- [keys.go](file://internal/tui/keys.go#L7-L40)
- [editor.go](file://internal/tui/components/chat/editor/editor.go#L262-L364)

## Terminal-Specific Compatibility
The CRUSH application may encounter compatibility issues with specific terminal emulators, particularly terminal multiplexers like tmux and screen, or Windows Console environments. These issues stem from differences in how these terminals handle ANSI escape codes, mouse events, and keyboard input.

For tmux and screen, common issues include color display problems, mouse event handling, and key binding conflicts. These multiplexers often have their own key bindings that can intercept input before it reaches the application. To resolve these issues, users may need to configure their multiplexer to pass through specific key combinations or adjust the terminal capabilities reported to applications.

Windows Console environments, including Windows Terminal and legacy Command Prompt, may have limitations in ANSI escape code support, particularly in older versions of Windows. The application's use of modern terminal features may not be fully supported, leading to display issues or non-functional features. Ensuring that ANSI escape code processing is enabled in the Windows Console settings can resolve many of these issues.

The application's status component, implemented in `status.go`, provides feedback on the application state and can help diagnose terminal compatibility issues by displaying error messages when operations fail due to terminal limitations.

```mermaid
graph TD
A[Terminal Type] --> B[Tmux/Screen]
A --> C[Windows Console]
A --> D[Standard Terminal]
B --> E[Key Binding Conflicts]
B --> F[Mouse Event Issues]
B --> G[Color Display Problems]
E --> H[Configure pass-through keys]
F --> I[Enable mouse support]
G --> J[Set TERM variable]
C --> K[ANSI Support Limitations]
C --> L[Font Rendering Issues]
C --> M[Legacy Console Problems]
K --> N[Enable ANSI processing]
L --> O[Use compatible font]
M --> P[Upgrade to Windows Terminal]
D --> Q[Generally Compatible]
D --> R[Ensure UTF-8 Encoding]
```

**Diagram sources**
- [status.go](file://internal/tui/components/core/status/status.go#L14-L26)
- [tui.go](file://internal/tui/tui.go#L97-L364)

**Section sources**
- [status.go](file://internal/tui/components/core/status/status.go#L14-L26)
- [tui.go](file://internal/tui/tui.go#L97-L364)

## Cursor and Animation Issues
Cursor positioning and animation problems in the CRUSH application are typically related to terminal cursor handling, refresh rates, and proper synchronization of UI updates. The application uses cursor management to indicate focus states and provide visual feedback during interactions.

The editor component implements cursor handling through the `Cursor` method, which returns the current cursor position for rendering. Issues with cursor visibility or positioning can occur when terminals don't properly handle cursor movement commands or when the application's layout calculations are incorrect. The application hides the cursor when it would be positioned outside visible areas to prevent display artifacts.

Animation glitches, particularly in loading indicators and thinking animations, are handled by the `anim` package. The animation system uses frame-by-frame updates triggered by timer events. Issues with animations appearing frozen or stuttering are often due to terminal refresh rate limitations or event processing delays. The application uses the `tea.Tick` command to schedule animation updates at regular intervals.

```mermaid
flowchart TD
A[Cursor/Animation Issue] --> B{Cursor Problem}
B --> |Yes| C[Check Cursor Positioning]
C --> D[Verify lipgloss coordinates]
D --> E[Ensure proper padding calculations]
E --> F[Validate cursor visibility logic]
B --> |No| G[Animation Problem]
G --> H{Animation Type}
H --> |Loading| I[Check anim package]
H --> |Thinking| J[Verify thinkingViewport]
I --> K[Validate timer intervals]
K --> L[Confirm frame rendering]
L --> M[Check animation state updates]
J --> N[Ensure viewport sizing]
N --> O[Verify content truncation]
O --> P[Validate animation triggers]
```

**Diagram sources**
- [editor.go](file://internal/tui/components/chat/editor/editor.go#L384-L391)
- [messages.go](file://internal/tui/components/chat/messages/messages.go#L87-L92)
- [chat.go](file://internal/tui/components/chat/chat.go#L222-L242)

**Section sources**
- [editor.go](file://internal/tui/components/chat/editor/editor.go#L384-L391)
- [messages.go](file://internal/tui/components/chat/messages/messages.go#L87-L92)
- [chat.go](file://internal/tui/components/chat/chat.go#L222-L242)

## Configuration and Fallback Options
The CRUSH application provides several configuration options and fallback mechanisms to address terminal compatibility issues. When standard rendering fails, the application can adapt its behavior to work within the limitations of the terminal environment.

The theming system in `theme.go` allows for customization of colors and styles, which can help mitigate display issues in terminals with limited color support. Users can modify theme settings to use colors that are more reliably displayed across different terminal types.

For terminals with limited capabilities, the application implements graceful degradation. When window dimensions are too small, it displays a clear error message instead of attempting to render a broken interface. The status component provides informative messages about application state and errors, helping users understand when terminal limitations are affecting functionality.

The application's modular component design allows for targeted troubleshooting and replacement of problematic components. Each UI element is implemented as a separate component with well-defined interfaces, making it possible to modify or replace specific parts of the interface without affecting the entire application.

```mermaid
classDiagram
class appModel {
+int wWidth
+int wHeight
+int width
+int height
+KeyMap keyMap
+page.PageID currentPage
+map[page.PageID]util.Model pages
+status.StatusCmp status
+*app.App app
+dialogs.DialogCmp dialog
+completions.Completions completions
+bool isConfigured
+string selectedSessionID
}
class StatusCmp {
+util.InfoMsg info
+int width
+time.Duration messageTTL
+help.Model help
+help.KeyMap keyMap
}
class MessageCmp {
+int width
+bool focused
+message.Message message
+bool spinning
+*anim.Anim anim
+viewport.Model thinkingViewport
}
appModel --> StatusCmp : "contains"
appModel --> MessageCmp : "contains"
appModel --> dialogs.DialogCmp : "contains"
appModel --> completions.Completions : "contains"
```

**Diagram sources**
- [tui.go](file://internal/tui/tui.go#L52-L74)
- [status.go](file://internal/tui/components/core/status/status.go#L20-L26)
- [messages.go](file://internal/tui/components/chat/messages/messages.go#L49-L60)

**Section sources**
- [tui.go](file://internal/tui/tui.go#L52-L74)
- [status.go](file://internal/tui/components/core/status/status.go#L20-L26)
- [messages.go](file://internal/tui/components/chat/messages/messages.go#L49-L60)

## Conclusion
Diagnosing and resolving TUI rendering and terminal compatibility issues in the CRUSH application requires understanding the interplay between the application's Bubble Tea-based UI framework and the terminal environment. Key areas to focus on include ANSI escape code support, UTF-8 encoding, color capabilities, and proper handling of keyboard and mouse events.

When troubleshooting issues, start by verifying that the terminal meets the basic requirements of ANSI escape code support and UTF-8 encoding. Check window dimensions to ensure they meet minimum size requirements, and verify that color display is functioning correctly by comparing against the defined theme. For keyboard input problems, examine key bindings and check for conflicts with terminal multiplexer shortcuts.

The application's modular design and comprehensive error reporting through the status component provide valuable diagnostic information. By systematically addressing issues in the areas of color display, layout rendering, keyboard input, cursor management, and animation, most compatibility problems can be resolved. When issues persist, consider terminal-specific configuration options or fallback to more compatible terminal environments.
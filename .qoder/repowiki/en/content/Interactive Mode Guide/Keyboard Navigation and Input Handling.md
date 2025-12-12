# Keyboard Navigation and Input Handling

<cite>
**Referenced Files in This Document**   
- [keys.go](file://internal/tui/keys.go)
- [editor.go](file://internal/tui/components/chat/editor/editor.go)
- [keys.go](file://internal/tui/components/chat/editor/keys.go)
- [keys.go](file://internal/tui/components/dialogs/keys.go)
- [keys.go](file://internal/tui/components/completions/keys.go)
- [keys.go](file://internal/tui/page/chat/keys.go)
- [tui.go](file://internal/tui/tui.go)
- [dialogs.go](file://internal/tui/components/dialogs/dialogs.go)
- [completions.go](file://internal/tui/components/completions/completions.go)
- [util.go](file://internal/tui/util/util.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Keybindings Overview](#keybindings-overview)
3. [Editor Component Input Handling](#editor-component-input-handling)
4. [Key Routing Mechanism](#key-routing-mechanism)
5. [Component-Specific Keybindings](#component-specific-keybindings)
6. [Special Key Combinations](#special-key-combinations)
7. [Accessibility Considerations](#accessibility-considerations)
8. [Troubleshooting Input Issues](#troubleshooting-input-issues)

## Introduction
This document provides a comprehensive overview of keyboard navigation and input handling in Crush's TUI (Text User Interface). The system implements a sophisticated keyboard input architecture built on the Bubble Tea framework, enabling efficient keyboard-driven interactions across various components including chat, dialogs, and command palettes. The design emphasizes discoverability, accessibility, and efficient workflow through well-organized keybindings and a hierarchical key routing system.

**Section sources**
- [tui.go](file://internal/tui/tui.go#L407-L496)

## Keybindings Overview
The keyboard navigation system in Crush's TUI is organized around a hierarchical keybinding structure that prioritizes global navigation while allowing context-specific functionality. Keybindings are defined using the Bubble Tea framework's key package, which provides a consistent interface for defining and matching keyboard inputs.

The global keybindings, defined in the main TUI package, provide access to core application functions regardless of the current context:

```mermaid
flowchart TD
A["Global Keybindings"] --> B["ctrl+c: Quit"]
A --> C["ctrl+g: Help"]
A --> D["ctrl+p: Commands"]
A --> E["ctrl+z: Suspend"]
A --> F["ctrl+s: Sessions"]
```

**Diagram sources**
- [keys.go](file://internal/tui/keys.go#L7-L11)

These global bindings are always available and take precedence over context-specific bindings, ensuring users can access essential functions from any part of the application. The keybinding system follows modal principles where certain contexts (like dialogs or command input) temporarily override the default behavior to provide context-appropriate functionality.

**Section sources**
- [keys.go](file://internal/tui/keys.go#L7-L40)

## Editor Component Input Handling
The editor component serves as the primary interface for message composition and implements sophisticated input handling for multi-line text entry, history navigation, and syntax-aware editing. Built on the Bubble Tea textarea component, the editor provides a rich text input experience optimized for command-line environments.

### Multi-line Input and History
The editor supports multi-line input through several mechanisms:
- **Enter key**: Submits the current message when pressed on a non-empty line
- **Shift+Enter or Ctrl+J**: Inserts a newline without submitting the message
- **Backslash continuation**: When a message ends with a backslash, pressing Enter inserts a newline instead of submitting

This design allows users to compose complex multi-line messages while maintaining the efficiency of single-line quick responses.

```mermaid
flowchart TD
Start([Message Entry]) --> CheckContent["Check if message is empty"]
CheckContent --> |Empty| InsertNewline["Insert newline (Shift+Enter/Ctrl+J)"]
CheckContent --> |Non-empty| CheckBackslash["Check if ends with backslash"]
CheckBackslash --> |Yes| InsertNewline
CheckBackslash --> |No| SubmitMessage["Submit message (Enter)"]
InsertNewline --> ContinueEditing["Continue editing"]
SubmitMessage --> End([Message Sent])
ContinueEditing --> End
```

**Diagram sources**
- [editor.go](file://internal/tui/components/chat/editor/editor.go#L313-L322)

### Syntax-Aware Editing Features
The editor implements syntax-aware features that enhance the user experience when working with code and structured text:

- **File path completion**: Typing "/" triggers file path autocompletion, allowing users to quickly reference files in the current directory
- **Attachment management**: Supports adding file attachments through keyboard shortcuts and managing them within the editor interface
- **External editor integration**: Ctrl+O opens the current message in an external editor (configured by the EDITOR environment variable)

The editor also provides visual feedback through dynamic placeholders that change based on the application state (e.g., "Ready!" when idle, "Working..." when processing).

**Section sources**
- [editor.go](file://internal/tui/components/chat/editor/editor.go#L267-L273)
- [editor.go](file://internal/tui/components/chat/editor/editor.go#L299-L304)
- [editor.go](file://internal/tui/components/chat/editor/editor.go#L394-L408)

## Key Routing Mechanism
The key routing system in Crush's TUI follows a hierarchical priority model that ensures keyboard events are processed by the most appropriate component. This mechanism prevents conflicts between global and context-specific keybindings while maintaining a predictable user experience.

```mermaid
sequenceDiagram
participant User as "User"
participant TUI as "TUI Application"
participant Completions as "Completions"
participant Dialog as "Dialog Manager"
participant Page as "Active Page"
User->>TUI : Key press event
TUI->>Completions : Check if completions are open
alt Completions active
Completions-->>TUI : Handle key event
TUI-->>User : Update completions
else
TUI->>Dialog : Check if dialog is active
alt Dialog active
Dialog-->>TUI : Handle key event
TUI-->>User : Update dialog
else
TUI->>Page : Route to active page
Page-->>TUI : Process key event
TUI-->>User : Update interface
end
end
```

**Diagram sources**
- [tui.go](file://internal/tui/tui.go#L407-L496)

The routing priority follows this order:
1. **Completions**: When the completions popup is open, it receives first priority for keyboard events
2. **Dialogs**: Active dialogs intercept keyboard events before they reach the underlying page
3. **Active Page**: The currently active page component processes any remaining key events
4. **Global Bindings**: Top-level application bindings that work across all contexts

This hierarchical approach ensures that context-specific functionality takes precedence while maintaining access to global navigation commands.

**Section sources**
- [tui.go](file://internal/tui/tui.go#L407-L496)
- [dialogs.go](file://internal/tui/components/dialogs/dialogs.go#L33-L42)

## Component-Specific Keybindings
Different components in the TUI implement specialized keybindings tailored to their specific functionality. These bindings are organized into keymap structures that follow a consistent pattern across components.

### Chat Editor Keybindings
The chat editor component defines keybindings for message composition and submission:

```mermaid
classDiagram
class EditorKeyMap {
+AddFile : key.Binding
+SendMessage : key.Binding
+OpenEditor : key.Binding
+Newline : key.Binding
}
EditorKeyMap : +KeyBindings() []key.Binding
```

**Diagram sources**
- [keys.go](file://internal/tui/components/chat/editor/keys.go#L7-L11)
- [keys.go](file://internal/tui/components/chat/editor/keys.go#L39-L44)

| Keybinding | Function | Description |
|-----------|---------|-------------|
| / | Add file | Triggers file path autocompletion |
| Enter | Send message | Submits the current message |
| Ctrl+O | Open editor | Opens current message in external editor |
| Shift+Enter/Ctrl+J | Newline | Inserts a line break without sending |

**Section sources**
- [keys.go](file://internal/tui/components/chat/editor/keys.go#L7-L35)
- [editor.go](file://internal/tui/components/chat/editor/editor.go#L140-L167)

### Completions Keybindings
The completions component provides navigation and selection functionality for autocomplete suggestions:

```mermaid
classDiagram
class KeyMap {
+Down : key.Binding
+Up : key.Binding
+Select : key.Binding
+Cancel : key.Binding
+DownInsert : key.Binding
+UpInsert : key.Binding
}
KeyMap : +KeyBindings() []key.Binding
KeyMap : +FullHelp() [][]key.Binding
KeyMap : +ShortHelp() []key.Binding
```

**Diagram sources**
- [keys.go](file://internal/tui/components/completions/keys.go#L7-L13)
- [keys.go](file://internal/tui/components/completions/keys.go#L45-L52)

These bindings allow users to navigate through completion options, select items, and cancel the completion interface.

**Section sources**
- [keys.go](file://internal/tui/components/completions/keys.go#L7-L42)
- [completions.go](file://internal/tui/components/completions/completions.go#L48-L56)

### Dialog Keybindings
Dialog components implement consistent keybindings for interaction with modal interfaces:

```mermaid
classDiagram
class KeyMap {
+Close : key.Binding
}
KeyMap : +KeyBindings() []key.Binding
KeyMap : +FullHelp() [][]key.Binding
KeyMap : +ShortHelp() []key.Binding
```

**Diagram sources**
- [keys.go](file://internal/tui/components/dialogs/keys.go#L8-L9)
- [keys.go](file://internal/tui/components/dialogs/keys.go#L20-L24)

The dialog system uses the Escape key as a universal close command across all dialog types, providing a consistent user experience.

**Section sources**
- [keys.go](file://internal/tui/components/dialogs/keys.go#L7-L44)
- [dialogs.go](file://internal/tui/components/dialogs/dialogs.go#L33-L42)

## Special Key Combinations
Crush's TUI implements several special key combinations for advanced functionality, tool approval, and session control.

### Tool Approval and Session Management
The system provides keyboard shortcuts for approving or rejecting tool executions and managing sessions:

- **Ctrl+R**: Enters attachment deletion mode
- **Ctrl+R+{number}**: Deletes attachment at specified index
- **Ctrl+R+R**: Deletes all attachments
- **Ctrl+N**: Creates a new session
- **Ctrl+F**: Adds an attachment

These combinations follow modal patterns where certain keys trigger temporary states (like deletion mode) that change the meaning of subsequent keypresses.

```mermaid
stateDiagram-v2
[*] --> Normal
Normal --> DeleteMode : "Ctrl+R"
DeleteMode --> Normal : "Esc"
DeleteMode --> DeleteSingle : "0-9"
DeleteMode --> DeleteAll : "R"
DeleteSingle --> Normal : "Deletion complete"
DeleteAll --> Normal : "All attachments deleted"
```

**Diagram sources**
- [keys.go](file://internal/tui/components/chat/editor/keys.go#L58-L71)
- [editor.go](file://internal/tui/components/chat/editor/editor.go#L277-L297)

### Navigation and Focus Management
The TUI implements comprehensive navigation controls:

- **Tab**: Changes focus between interface elements
- **Ctrl+D**: Toggles details view
- **Ctrl+G**: Shows help information
- **Ctrl+P**: Opens command palette
- **Ctrl+S**: Manages sessions

These bindings enable keyboard-only navigation through the entire interface without requiring mouse interaction.

**Section sources**
- [keys.go](file://internal/tui/page/chat/keys.go#L7-L12)
- [keys.go](file://internal/tui/keys.go#L7-L11)

## Accessibility Considerations
The keyboard navigation system in Crush's TUI incorporates several accessibility features to support users with different needs and preferences.

### Keyboard-Only Navigation
The interface is fully navigable using only the keyboard, following these principles:
- All interactive elements are reachable via keyboard traversal
- Visual focus indicators clearly show the currently focused element
- Logical tab order follows the visual layout of the interface
- Contextual help is available through keyboard shortcuts (Ctrl+G)

The system avoids requiring complex chorded key combinations that might be difficult for users with motor impairments, instead favoring simple, memorable shortcuts.

### Screen Reader Compatibility
While specific screen reader optimizations are not detailed in the code, the implementation follows practices that support assistive technologies:
- Semantic structure through consistent component patterns
- Clear visual feedback for state changes
- Descriptive help text for all keybindings
- Predictable interaction patterns

The use of standard keyboard navigation patterns (Tab for focus movement, Enter for activation, Escape for cancellation) aligns with established accessibility conventions.

**Section sources**
- [util.go](file://internal/tui/util/util.go#L10-L12)
- [editor.go](file://internal/tui/components/chat/editor/editor.go#L385-L391)

## Troubleshooting Input Issues
When encountering keyboard input issues in Crush's TUI, consider the following common problems and solutions:

### Unresponsive Keys
If certain keys are not responding:
1. Check if a dialog or completion interface is active, as these may intercept key events
2. Verify that the terminal emulator supports the required key combinations
3. Ensure no conflicting terminal shortcuts are overriding application bindings
4. Test in a different terminal emulator to isolate the issue

### Platform-Specific Input Issues
Different operating systems and terminal emulators may handle certain key combinations differently:
- **MacOS**: Function keys may require the Fn modifier
- **Windows**: Terminal applications may intercept Ctrl+Z (suspend) for their own purposes
- **Linux**: Terminal multiplexers (tmux, screen) may capture certain key combinations

The application attempts to handle these variations by providing alternative keybindings where appropriate (e.g., supporting both Shift+Enter and Ctrl+J for newlines).

### Debugging Key Events
To diagnose input issues:
1. Verify the keybinding configuration in the relevant component's keymap
2. Check the key routing hierarchy to ensure events are reaching the intended component
3. Confirm that no higher-priority components are intercepting the events
4. Test with simplified configurations to isolate the problem

The hierarchical key routing system makes it possible to trace the path of a key event from initial input to final handling.

**Section sources**
- [tui.go](file://internal/tui/tui.go#L407-L496)
- [editor.go](file://internal/tui/components/chat/editor/editor.go#L263-L324)
- [completions.go](file://internal/tui/components/completions/completions.go#L407-L418)
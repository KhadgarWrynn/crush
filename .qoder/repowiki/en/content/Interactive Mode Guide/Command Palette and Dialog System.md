# Command Palette and Dialog System

<cite>
**Referenced Files in This Document**   
- [commands.go](file://internal/tui/components/dialogs/commands/commands.go)
- [dialogs.go](file://internal/tui/components/dialogs/dialogs.go)
- [keys.go](file://internal/tui/components/dialogs/commands/keys.go)
- [apikey.go](file://internal/tui/components/dialogs/models/apikey.go)
- [sessions.go](file://internal/tui/components/dialogs/sessions/sessions.go)
- [quit.go](file://internal/tui/components/dialogs/quit/quit.go)
- [filepicker.go](file://internal/tui/components/dialogs/filepicker/filepicker.go)
- [permissions.go](file://internal/tui/components/dialogs/permissions/permissions.go)
- [models.go](file://internal/tui/components/dialogs/models/models.go)
- [compact.go](file://internal/tui/components/dialogs/compact/compact.go)
- [tui.go](file://internal/tui/tui.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Command Palette Architecture](#command-palette-architecture)
3. [Dialog System Framework](#dialog-system-framework)
4. [Core Dialog Types](#core-dialog-types)
5. [Command Implementation and Keybindings](#command-implementation-and-keybindings)
6. [Application State Integration](#application-state-integration)
7. [Extending the Dialog System](#extending-the-dialog-system)
8. [Error Handling and Input Validation](#error-handling-and-input-validation)
9. [Accessibility Features](#accessibility-features)
10. [Conclusion](#conclusion)

## Introduction
The Crush interactive mode features a sophisticated command palette and dialog system that enables users to perform various actions through a /-prefixed command interface. This system provides a seamless way to interact with the application through keyboard-driven commands and modal dialogs. The architecture is built on the Bubble Tea framework, leveraging its model-view-update pattern to create a responsive and accessible interface. The command palette allows users to quickly access functionality like session management, settings, and help, while the dialog system handles complex interactions such as permission prompts, file selection, and API key entry.

**Section sources**
- [commands.go](file://internal/tui/components/dialogs/commands/commands.go#L1-L408)
- [dialogs.go](file://internal/tui/components/dialogs/dialogs.go#L1-L162)

## Command Palette Architecture

The command palette system in Crush is implemented as a dialog component that displays a list of available commands. When activated by typing a forward slash (/), the command palette presents users with both system commands and user-defined commands in a searchable interface. The architecture is centered around the `CommandsDialog` interface which extends the base `DialogModel`, ensuring consistent behavior with other dialog components in the application.

The command palette supports two types of commands: system commands that are built into the application and user commands that can be customized. Users can toggle between these command types using the Tab key. The system dynamically generates the list of available commands based on the current application state, such as showing the "Summarize Session" command only when an active session exists. This context-aware command availability ensures that users are only presented with relevant options.

Command execution follows a structured flow: when a user selects a command from the palette, the system emits a corresponding message type (such as `SwitchSessionsMsg` or `NewSessionsMsg`) that is handled by the appropriate component in the application. This message-passing architecture decouples command definition from execution, allowing for flexible extension and modification of command behavior without changing the core command palette implementation.

```mermaid
classDiagram
class CommandsDialog {
+Init() Cmd
+Update(msg Msg) (Model, Cmd)
+View() string
+ID() DialogID
+Position() (int, int)
}
class Command {
+ID string
+Title string
+Description string
+Shortcut string
+Handler func(cmd Command) Cmd
}
class commandDialogCmp {
-commandList FilterableList[CompletionItem[Command]]
-keyMap CommandsDialogKeyMap
-help help.Model
-commandType int
-userCommands []Command
-sessionID string
}
CommandsDialog <|-- commandDialogCmp
commandDialogCmp --> Command : contains
commandDialogCmp --> FilterableList : uses
commandDialogCmp --> help.Model : displays
```

**Diagram sources**
- [commands.go](file://internal/tui/components/dialogs/commands/commands.go#L44-L47)
- [commands.go](file://internal/tui/components/dialogs/commands/commands.go#L35-L42)
- [commands.go](file://internal/tui/components/dialogs/commands/commands.go#L49-L60)

**Section sources**
- [commands.go](file://internal/tui/components/dialogs/commands/commands.go#L22-L408)
- [keys.go](file://internal/tui/components/dialogs/commands/keys.go#L7-L13)

## Dialog System Framework

The dialog system in Crush is built around a stack-based architecture managed by the `DialogCmp` component. This framework allows multiple dialogs to be displayed in a layered fashion, with the most recently opened dialog appearing on top. The system handles the lifecycle of dialogs, including initialization, message routing, and cleanup when dialogs are closed. When a dialog is opened, it's added to the stack and becomes the active component that receives keyboard input and other messages.

The `DialogCmp` interface defines the core functionality of the dialog manager, including methods to access the current dialog stack, check if dialogs are active, and retrieve the layers for rendering. Each dialog implements the `DialogModel` interface, which extends the basic Bubble Tea `Model` with additional methods for positioning and identifying dialogs. This consistent interface enables the dialog manager to handle diverse dialog types uniformly while allowing each dialog to maintain its specific state and behavior.

Dialogs are opened by sending an `OpenDialogMsg` containing the dialog model to be displayed. The dialog manager handles window resize events by propagating them to all active dialogs, ensuring proper layout adjustments. When a dialog is closed via `CloseDialogMsg`, the manager removes it from the stack and invokes any cleanup logic defined in a `CloseCallback` interface. This architecture supports nested dialogs and prevents certain dialogs (like the quit confirmation) from being obscured by others.

```mermaid
classDiagram
class DialogCmp {
+Dialogs() []DialogModel
+HasDialogs() bool
+GetLayers() []*Layer
+ActiveModel() Model
+ActiveDialogID() DialogID
}
class DialogModel {
+Position() (int, int)
+ID() DialogID
}
class OpenDialogMsg {
+Model DialogModel
}
class CloseDialogMsg {
}
class CloseCallback {
+Close() Cmd
}
DialogCmp <|-- dialogCmp
DialogModel <|-- commandDialogCmp
DialogModel <|-- sessionDialogCmp
DialogModel <|-- quitDialogCmp
DialogModel <|-- filePickerModel
DialogModel <|-- permissionDialogCmp
DialogModel <|-- modelDialogCmp
DialogModel <|-- compactDialogCmp
dialogCmp --> DialogModel : manages
dialogCmp --> OpenDialogMsg : handles
dialogCmp --> CloseDialogMsg : handles
DialogModel --> CloseCallback : optional
```

**Diagram sources**
- [dialogs.go](file://internal/tui/components/dialogs/dialogs.go#L33-L42)
- [dialogs.go](file://internal/tui/components/dialogs/dialogs.go#L11-L18)
- [dialogs.go](file://internal/tui/components/dialogs/dialogs.go#L20-L23)
- [dialogs.go](file://internal/tui/components/dialogs/dialogs.go#L25-L31)
- [tui.go](file://internal/tui/tui.go#L68)

**Section sources**
- [dialogs.go](file://internal/tui/components/dialogs/dialogs.go#L1-L162)

## Core Dialog Types

### Session Selector
The session selector dialog allows users to switch between existing sessions or create new ones. Implemented in `sessions.go`, this dialog displays a filterable list of available sessions with their titles. When opened, it automatically focuses on the session list, enabling immediate keyboard navigation. The dialog supports both selection via Enter key and filtering by typing session names. Upon selection, it emits a `SessionSelectedMsg` containing the selected session data, which is then processed by the chat component to load the appropriate session context.

**Section sources**
- [sessions.go](file://internal/tui/components/dialogs/sessions/sessions.go#L1-L180)

### Permission Prompts
Permission prompts are critical security components that request user authorization before executing potentially sensitive operations. The `permissions.go` implementation provides a sophisticated dialog that displays detailed information about the requested action, including the tool name, file path, and specific parameters. For file modification operations (edit, write, multi-edit), the dialog includes a diff viewer that shows exactly what changes will be made, with support for both unified and split diff views. Users can choose to allow the action, allow it for the current session only, or deny it entirely, with corresponding keyboard shortcuts for each option.

**Section sources**
- [permissions.go](file://internal/tui/components/dialogs/permissions/permissions.go#L1-L817)

### File Picker
The file picker dialog enables users to select image files to attach to messages. Located in `filepicker.go`, this dialog integrates with the Bubble Tea file picker component but extends it with image preview functionality. When a user navigates to an image file (JPG, JPEG, PNG), a preview is automatically displayed alongside the file list. The dialog enforces a 5MB file size limit and validates file types against an allowed list. Upon selection, it reads the file content and emits a `FilePickedMsg` containing the attachment data, which is then processed by the chat system for inclusion in messages.

**Section sources**
- [filepicker.go](file://internal/tui/components/dialogs/filepicker/filepicker.go#L1-L239)

### API Key Entry
The API key entry dialog provides a secure interface for users to input credentials for LLM providers. Implemented in `apikey.go`, this component features a stateful input field that guides users through the verification process. It displays appropriate instructions based on the provider, shows visual feedback during verification (spinner), and provides clear success or error states. The dialog handles the entire workflow from input to validation, including testing the connection to the provider's API. Once validated, the API key is securely stored in the application's configuration.

**Section sources**
- [apikey.go](file://internal/tui/components/dialogs/models/apikey.go#L1-L204)

### Quit Confirmation
The quit confirmation dialog prevents accidental application closure by requiring explicit user confirmation. This simple but important dialog displays a clear question ("Are you sure you want to quit?") with Yes and No buttons that can be navigated using arrow keys, Tab, or direct letter keys (Y/N). The dialog is designed with safety in mind, defaulting to the "No" option to prevent accidental quits. It can be dismissed with Escape, Enter (when "No" is selected), or by clicking outside the dialog area.

**Section sources**
- [quit.go](file://internal/tui/components/dialogs/quit/quit.go#L1-L121)

## Command Implementation and Keybindings

The command system in Crush is implemented through the `Command` struct, which defines each command's metadata and execution handler. Commands are registered with unique IDs, descriptive titles, optional shortcuts, and handler functions that return Bubble Tea commands. The handler functions typically emit message types that trigger specific actions in other components, maintaining loose coupling between the command system and the functionality it invokes.

Keybindings are managed through dedicated keymap structures that define the keyboard shortcuts for each dialog. The `CommandsDialogKeyMap` in `keys.go` specifies bindings for navigation (Up/Down), selection (Enter), switching command types (Tab), and closing the dialog (Esc). These keymaps implement the `help.KeyMap` interface, allowing them to be automatically integrated into the application's help system. The keybinding system supports multiple key combinations for the same action (e.g., both Enter and Ctrl+Y for selection) and provides contextual help that adapts to the current dialog state.

```mermaid
classDiagram
class Command {
+ID string
+Title string
+Description string
+Shortcut string
+Handler func(cmd Command) Cmd
}
class CommandsDialogKeyMap {
+Select key.Binding
+Next key.Binding
+Previous key.Binding
+Tab key.Binding
+Close key.Binding
}
class ArgumentsDialogKeyMap {
+Confirm key.Binding
+Next key.Binding
+Previous key.Binding
}
CommandsDialogKeyMap --> key.Binding : contains
ArgumentsDialogKeyMap --> key.Binding : contains
commandDialogCmp --> CommandsDialogKeyMap : uses
commandArgumentsDialogCmp --> ArgumentsDialogKeyMap : uses
Command --> commandDialogCmp : executed by
```

**Diagram sources**
- [commands.go](file://internal/tui/components/dialogs/commands/commands.go#L35-L42)
- [keys.go](file://internal/tui/components/dialogs/commands/keys.go#L7-L13)
- [keys.go](file://internal/tui/components/dialogs/commands/keys.go#L75-L79)

**Section sources**
- [commands.go](file://internal/tui/components/dialogs/commands/commands.go#L259-L403)
- [keys.go](file://internal/tui/components/dialogs/commands/keys.go#L15-L137)

## Application State Integration

The dialog system is tightly integrated with Crush's application state through the pubsub event system. Dialogs communicate with other components by emitting specific message types that are handled by the appropriate subscribers. For example, when a user selects a session, the session dialog emits a `SessionSelectedMsg` that is received by the chat component, which then updates the UI and loads the session data. Similarly, permission decisions emit `PermissionResponseMsg` objects that are processed by the agent system to either proceed with or abort the requested action.

State management follows the unidirectional data flow pattern: user interactions in dialogs generate messages, which are processed by update functions that may modify the application state and return new commands. This architecture ensures predictable state transitions and makes the system easier to debug and test. The dialog manager itself maintains the stack of active dialogs as part of the application state, allowing the UI to render the appropriate layers based on what dialogs are currently open.

Dialogs also respond to application state changes. For instance, the command palette dynamically updates its available commands based on the current session state, showing session-specific commands only when a session is active. This reactive behavior is achieved through the Bubble Tea update cycle, where dialogs receive window resize events and other messages that may affect their content or layout.

**Section sources**
- [commands.go](file://internal/tui/components/dialogs/commands/commands.go#L62-L76)
- [sessions.go](file://internal/tui/components/dialogs/sessions/sessions.go#L98-L107)
- [permissions.go](file://internal/tui/components/dialogs/permissions/permissions.go#L33-L37)
- [models.go](file://internal/tui/components/dialogs/models/models.go#L35-L39)

## Extending the Dialog System

Extending the dialog system with new commands follows a consistent pattern that can be replicated for various use cases. To add a new command, developers define a `Command` struct with appropriate metadata and a handler function that returns the desired action as a Bubble Tea command. The handler typically emits a custom message type that is handled elsewhere in the application. For example, adding a "/export" command would involve creating a new message type `ExportMsg`, defining the command with a handler that emits this message, and implementing the export functionality in the appropriate component.

Creating new dialog types requires implementing the `DialogModel` interface with the necessary methods for rendering, updating, and positioning. Developers can leverage existing components like `FilterableList` for selection interfaces or `textinput` for data entry. The dialog should define its own keymap that implements the standard interfaces for help integration. When the dialog needs to communicate with other parts of the application, it should emit specific message types rather than directly modifying state, maintaining the separation of concerns.

The modular architecture makes it straightforward to add new functionality. For instance, adding a settings dialog would involve creating a new dialog component that displays configurable options, handles user input, and emits messages to update the application configuration. The dialog manager would automatically handle opening and closing the dialog, while the pubsub system would ensure that configuration changes are propagated to all interested components.

**Section sources**
- [commands.go](file://internal/tui/components/dialogs/commands/commands.go#L259-L403)
- [dialogs.go](file://internal/tui/components/dialogs/dialogs.go#L51-L57)
- [models.go](file://internal/tui/components/dialogs/models/models.go#L72-L95)

## Error Handling and Input Validation

The dialog system implements comprehensive error handling and input validation to ensure robust user interactions. Each dialog is responsible for validating its inputs and handling errors gracefully. For example, the API key entry dialog validates the key format and tests the connection to the provider, displaying appropriate error messages if validation fails. The file picker checks file size and type before allowing selection, preventing invalid attachments from being added to messages.

Error states are communicated through visual feedback and specific error messages. Dialogs use the application's theme system to highlight errors with appropriate colors and icons. When asynchronous operations fail (such as API key verification), the dialog transitions to an error state that displays the specific error message and allows the user to retry. This approach prevents the application from entering inconsistent states due to invalid inputs or failed operations.

Input validation is performed both synchronously and asynchronously. Synchronous validation occurs as the user types, providing immediate feedback on input format. Asynchronous validation is used for operations that require external resources, such as testing API connections or reading file contents. The system uses loading states with spinners to indicate ongoing operations, improving the user experience during potentially slow operations.

```mermaid
flowchart TD
Start([User Interaction]) --> ValidateInput["Validate Input Parameters"]
ValidateInput --> InputValid{"Input Valid?"}
InputValid --> |No| DisplayError["Display Error Message"]
InputValid --> |Yes| ProcessAction["Process Action"]
ProcessAction --> AsyncOperation["Perform Async Operation"]
AsyncOperation --> OperationSuccess{"Operation Successful?"}
OperationSuccess --> |No| HandleError["Handle Operation Error"]
OperationSuccess --> |Yes| SuccessState["Update UI State"]
DisplayError --> AllowRetry["Allow User to Retry"]
HandleError --> AllowRetry
AllowRetry --> ValidateInput
SuccessState --> End([Complete])
```

**Diagram sources**
- [apikey.go](file://internal/tui/components/dialogs/models/apikey.go#L79-L102)
- [filepicker.go](file://internal/tui/components/dialogs/filepicker/filepicker.go#L127-L153)
- [permissions.go](file://internal/tui/components/dialogs/permissions/permissions.go#L107-L181)

**Section sources**
- [apikey.go](file://internal/tui/components/dialogs/models/apikey.go#L1-L204)
- [filepicker.go](file://internal/tui/components/dialogs/filepicker/filepicker.go#L227-L238)
- [permissions.go](file://internal/tui/components/dialogs/permissions/permissions.go#L115-L130)

## Accessibility Features

The dialog system in Crush incorporates several accessibility features to ensure usability for all users. Keyboard navigation is fully supported across all dialogs, allowing users to interact with the application without a mouse. Each dialog implements proper cursor positioning to indicate the currently focused element, with visual indicators that are compatible with screen readers.

Dialogs follow a logical tab order and support standard keyboard shortcuts for common actions. The command palette, for example, allows users to navigate the command list with arrow keys, select commands with Enter, and close the dialog with Escape. These consistent keyboard interactions reduce the learning curve and improve efficiency for keyboard users.

Screen reader announcements are supported through appropriate semantic markup and ARIA-equivalent patterns in the terminal interface. Dialog titles clearly indicate the purpose of each dialog, and interactive elements are properly labeled. Error states include descriptive messages that explain what went wrong and how to fix it, rather than just indicating that an error occurred.

The system also supports high-contrast themes and ensures sufficient color contrast for users with visual impairments. Text elements have appropriate sizing and spacing to prevent crowding, and interactive elements are large enough to be easily targeted. These accessibility features make the command palette and dialog system usable for a wide range of users with different abilities and preferences.

**Section sources**
- [commands.go](file://internal/tui/components/dialogs/commands/commands.go#L179-L187)
- [sessions.go](file://internal/tui/components/dialogs/sessions/sessions.go#L134-L143)
- [quit.go](file://internal/tui/components/dialogs/quit/quit.go#L109-L116)
- [filepicker.go](file://internal/tui/components/dialogs/filepicker/filepicker.go#L174-L179)

## Conclusion
The command palette and dialog system in Crush provides a powerful and accessible interface for user interaction. By leveraging the Bubble Tea framework's model-view-update architecture, the system achieves a clean separation of concerns while maintaining responsiveness and flexibility. The command palette offers quick access to essential functionality through a familiar /-prefixed interface, while the dialog system handles more complex interactions with a consistent and intuitive design.

The architecture's modularity allows for easy extension with new commands and dialog types, following established patterns for state management and event handling. Comprehensive error handling and input validation ensure robust operation, while accessibility features make the system usable for a wide range of users. The integration with the application's pubsub event system enables real-time updates and coordinated behavior across components.

This well-designed system strikes a balance between power and simplicity, providing advanced functionality through an approachable interface. As Crush continues to evolve, this foundation will support the addition of new features while maintaining a consistent and user-friendly experience.
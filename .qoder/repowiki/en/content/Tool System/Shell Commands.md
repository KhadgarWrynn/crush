# Shell Commands

<cite>
**Referenced Files in This Document**   
- [bash.go](file://internal/llm/tools/bash.go)
- [shell.go](file://internal/shell/shell.go)
- [persistent.go](file://internal/shell/persistent.go)
- [safe.go](file://internal/llm/tools/safe.go)
- [permission.go](file://internal/permission/permission.go)
- [config.go](file://internal/config/config.go)
- [tool.go](file://internal/tui/components/chat/messages/tool.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Shell Execution Environment](#shell-execution-environment)
3. [Safe Execution Wrapper](#safe-execution-wrapper)
4. [Persistent Shell Session Management](#persistent-shell-session-management)
5. [Command Block Parsing and Execution](#command-block-parsing-and-execution)
6. [Output Truncation and Formatting](#output-truncation-and-formatting)
7. [Security Considerations](#security-considerations)
8. [Configuration System Integration](#configuration-system-integration)
9. [Asynchronous Command Execution](#asynchronous-command-execution)
10. [TUI Display Integration](#tui-display-integration)

## Introduction
The Crush shell command execution system provides a secure, controlled environment for executing bash commands within an AI-assisted development workflow. This system implements a comprehensive safety framework that prevents dangerous command patterns while maintaining persistent shell state across command executions. The implementation supports cross-platform operation with consistent behavior on Windows, macOS, and Linux systems. The shell environment integrates with Crush's permission system to ensure secure execution of commands, with configurable resource limits and sandboxing capabilities. This documentation details the architecture and functionality of the shell command execution system, focusing on its safety mechanisms, session management, and integration with the terminal user interface.

## Shell Execution Environment
The shell execution environment in Crush is built on a POSIX-compliant shell emulator that provides consistent behavior across different operating systems. The system uses the mvdan.cc/sh/v3 library to parse and execute shell commands, ensuring compatibility with standard bash syntax regardless of the underlying platform. The execution environment maintains state persistence through environment variables, working directory, and shell variables that persist between command executions. This allows for complex workflows where commands build upon the state established by previous commands. The environment supports forward slash path separators even on Windows systems, ensuring consistent command syntax across platforms. The shell instance is initialized with the current working directory and system environment variables, which can be modified during the session. Resource usage is monitored and controlled through configurable timeouts and output limits to prevent system resource exhaustion.

**Section sources**
- [shell.go](file://internal/shell/shell.go#L52-L58)
- [shell.go](file://internal/shell/shell.go#L69-L95)
- [shell.go](file://internal/shell/shell.go#L106-L110)
- [shell.go](file://internal/shell/shell.go#L127-L134)

## Safe Execution Wrapper
The safe execution wrapper in Crush implements multiple layers of security to prevent the execution of potentially harmful commands. The system uses a combination of command blocking functions and permission checks to ensure only safe operations are performed. The wrapper first validates input parameters, ensuring the command string is not empty and the timeout value falls within acceptable limits (default 1 minute, maximum 10 minutes). Before execution, the system checks against a comprehensive list of banned commands that include network tools, system administration utilities, package managers, and system modification commands. For commands that are not explicitly banned but may pose security risks, the system implements argument-based blocking that prevents specific dangerous patterns, such as global package installations or system configuration modifications. The wrapper also integrates with Crush's permission system, requiring explicit user approval for commands that are not classified as safe read-only operations.

```mermaid
flowchart TD
Start([Command Execution]) --> ValidateInput["Validate Command Parameters"]
ValidateInput --> InputValid{"Command Valid?"}
InputValid --> |No| ReturnError["Return Error Response"]
InputValid --> |Yes| CheckSafety["Check Command Safety"]
CheckSafety --> IsSafe{"Command in Safe List?"}
IsSafe --> |Yes| ExecuteCommand["Execute Command"]
IsSafe --> |No| CheckPermissions["Request User Permission"]
CheckPermissions --> PermissionGranted{"Permission Granted?"}
PermissionGranted --> |No| ReturnError
PermissionGranted --> |Yes| ExecuteCommand
ExecuteCommand --> ApplyTimeout["Apply Command Timeout"]
ApplyTimeout --> CaptureOutput["Capture Command Output"]
CaptureOutput --> TruncateOutput["Truncate if Necessary"]
TruncateOutput --> FormatResult["Format Result for Display"]
FormatResult --> End([Return Result])
```

**Diagram sources**
- [bash.go](file://internal/llm/tools/bash.go#L340-L449)
- [bash.go](file://internal/llm/tools/bash.go#L356-L365)

## Persistent Shell Session Management
Crush implements persistent shell session management through a singleton pattern that maintains state across multiple command executions. The PersistentShell struct embeds the base Shell struct, inheriting all its functionality while ensuring only one instance exists throughout the application lifecycle. This persistent instance maintains the current working directory, environment variables, and shell state between commands, allowing for complex workflows that depend on state continuity. When a command modifies the working directory using 'cd' or changes environment variables using 'export', these changes persist for subsequent commands within the same session. The system uses a sync.Once pattern to ensure thread-safe initialization of the singleton instance. The persistent shell is initialized with the current working directory and system environment, but these can be modified during the session through command execution or direct API calls. This persistence enables workflows where commands build upon the state established by previous commands, such as navigating directories, setting environment variables, and activating virtual environments.

```mermaid
classDiagram
class Shell {
+[]string env
+string cwd
+Logger logger
+[]BlockFunc blockFuncs
+Exec(ctx Context, command string) (string, string, error)
+GetWorkingDir() string
+SetWorkingDir(dir string) error
+GetEnv() []string
+SetEnv(key, value string)
+SetBlockFuncs(blockFuncs []BlockFunc)
}
class PersistentShell {
+*Shell
}
class Options {
+string WorkingDir
+[]string Env
+Logger Logger
+[]BlockFunc BlockFuncs
}
PersistentShell --> Shell : "embeds"
Shell --> Options : "created with"
```

**Diagram sources**
- [persistent.go](file://internal/shell/persistent.go#L8-L10)
- [persistent.go](file://internal/shell/persistent.go#L19-L29)
- [shell.go](file://internal/shell/shell.go#L52-L58)
- [shell.go](file://internal/shell/shell.go#L69-L95)

## Command Block Parsing and Execution
The command block parsing and execution system in Crush uses a sophisticated parser to handle complex shell command structures. The system employs the mvdan.cc/sh/v3 syntax parser to tokenize and parse command strings according to POSIX shell standards. This allows the execution of complex command sequences with pipes, redirections, and control structures. The parser converts the command string into an abstract syntax tree that is then executed by the shell interpreter. During execution, the system captures both standard output and standard error streams separately, allowing for detailed error reporting. The execution environment supports command chaining using semicolons or logical operators (&&, ||) to execute multiple commands in sequence. The system also handles shell built-ins and external commands uniformly, providing consistent behavior regardless of command type. Command arguments are properly tokenized, respecting quoted strings and escaped characters to prevent injection attacks and ensure correct command interpretation.

**Section sources**
- [shell.go](file://internal/shell/shell.go#L231-L257)
- [shell.go](file://internal/shell/shell.go#L98-L103)
- [shell.go](file://internal/shell/shell.go#L212-L228)

## Output Truncation and Formatting
The output truncation and formatting system in Crush ensures that command results are presented in a readable and manageable format while preventing excessive resource usage. The system enforces a maximum output length of 30,000 characters, beyond which output is automatically truncated. When truncation occurs, the system preserves the beginning and end of the output while indicating the number of lines removed in the middle. This approach maintains context while preventing overwhelming amounts of data from being displayed. The truncated output includes a clear indicator of the truncation with line count information, allowing users to understand what portion of the output was removed. After execution, the system formats the result by combining standard output and error streams, adding metadata such as exit codes and execution duration. For successful commands with no output, the system returns a "no output" indicator rather than an empty response. The formatted result includes the final working directory wrapped in <cwd></cwd> tags to provide context for subsequent commands.

```mermaid
flowchart TD
Start([Command Execution]) --> Execute["Execute Command"]
Execute --> Capture["Capture stdout/stderr"]
Capture --> CheckLength["Check Output Length"]
CheckLength --> WithinLimit{"Within 30k chars?"}
WithinLimit --> |Yes| FormatOutput["Format Output"]
WithinLimit --> |No| Truncate["Truncate Output"]
Truncate --> Calculate["Calculate Half Lengths"]
Calculate --> Extract["Extract First/Last Halves"]
Extract --> Count["Count Truncated Lines"]
Count --> Insert["Insert Truncation Indicator"]
Insert --> FormatOutput
FormatOutput --> AddMetadata["Add Metadata & cwd"]
AddMetadata --> Return["Return Formatted Result"]
```

**Diagram sources**
- [bash.go](file://internal/llm/tools/bash.go#L451-L462)
- [bash.go](file://internal/llm/tools/bash.go#L408-L410)
- [bash.go](file://internal/llm/tools/bash.go#L447-L448)

## Security Considerations
The shell command execution system in Crush implements multiple security layers to prevent malicious activities and protect the host system. The primary security mechanism is a comprehensive command blocking system that prevents the execution of potentially dangerous commands. The system maintains a blacklist of banned commands that includes network tools (curl, wget, ssh), system administration utilities (sudo, su, doas), package managers (apt, yum, pacman), and system modification tools (fdisk, mkfs, systemctl). In addition to command-level blocking, the system implements argument-based blocking that prevents specific dangerous patterns, such as global package installations (npm install -g, pip install --user) or system configuration modifications. The system also integrates with Crush's permission framework, requiring explicit user approval for commands that are not classified as safe read-only operations. Resource limits are enforced through configurable timeouts (maximum 10 minutes) and output truncation to prevent denial-of-service attacks. The execution environment uses a POSIX shell emulator rather than direct system shell invocation, providing an additional layer of isolation and control.

```mermaid
flowchart TD
Start([Command Received]) --> Parse["Parse Command Structure"]
Parse --> Identify["Identify Command & Arguments"]
Identify --> CheckBlocklist["Check Against Banned Commands"]
CheckBlocklist --> IsBanned{"Command Banned?"}
IsBanned --> |Yes| Block["Block Command Execution"]
IsBanned --> |No| CheckArguments["Check for Dangerous Patterns"]
CheckArguments --> HasDanger{"Dangerous Pattern?"}
HasDanger --> |Yes| Block
HasDanger --> |No| CheckPermissions["Check Permission Requirements"]
CheckPermissions --> IsSafe{"Safe Read-Only?"}
IsSafe --> |Yes| Execute["Execute Command"]
IsSafe --> |No| Request["Request User Permission"]
Request --> Approved{"Permission Granted?"}
Approved --> |No| Block
Approved --> |Yes| Execute
Execute --> ApplyLimits["Apply Time & Output Limits"]
ApplyLimits --> Complete["Command Execution Complete"]
```

**Diagram sources**
- [bash.go](file://internal/llm/tools/bash.go#L44-L115)
- [bash.go](file://internal/llm/tools/bash.go#L275-L305)
- [bash.go](file://internal/llm/tools/bash.go#L372-L388)

## Configuration System Integration
The shell command execution system integrates with Crush's configuration system to allow customization of shell behavior and security policies. The configuration system enables users to modify various aspects of shell execution, including timeout limits, output truncation thresholds, and permitted command patterns. The system reads configuration from multiple sources, including local configuration files and environment variables, allowing for flexible deployment scenarios. Security policies can be customized through the configuration system, enabling or disabling specific command patterns based on user requirements. The configuration also supports the definition of safe command lists that can be extended beyond the default set of read-only commands. Environment variables can be pre-configured through the configuration system, allowing for consistent development environments across different sessions. The integration with the configuration system follows a hierarchical approach where more specific configurations override general ones, providing fine-grained control over shell behavior.

**Section sources**
- [config.go](file://internal/config/config.go#L139-L146)
- [config.go](file://internal/config/config.go#L331-L337)
- [config.go](file://internal/config/config.go#L346-L352)

## Asynchronous Command Execution
The shell command execution system supports asynchronous command execution through context-based cancellation and timeout mechanisms. Commands are executed within a context that can be cancelled or timed out, allowing for non-blocking operation and resource management. When a command is executed, it runs in a goroutine that monitors the context for cancellation signals or timeout expiration. If the context is cancelled or the timeout is reached, the command execution is terminated, and an appropriate error is returned. This asynchronous model enables the system to handle long-running commands without blocking the main application thread. The system also supports concurrent execution of multiple commands through separate shell instances, allowing for parallel processing of independent tasks. Progress indicators are displayed during command execution to provide feedback to users, and the system can handle interruption signals to gracefully terminate running commands. The asynchronous execution model integrates with Crush's event system to notify the user interface of command status changes.

**Section sources**
- [bash.go](file://internal/llm/tools/bash.go#L391-L395)
- [bash.go](file://internal/llm/tools/bash.go#L402-L406)
- [shell.go](file://internal/shell/shell.go#L260-L264)

## TUI Display Integration
The shell command execution system integrates seamlessly with Crush's terminal user interface (TUI) to provide a rich, interactive experience. The TUI displays command execution status with animated progress indicators during execution and presents results in a formatted, readable layout. Command input is highlighted with syntax coloring, and output is formatted with appropriate styling based on content type. The system supports copying command and output content to the clipboard through keyboard shortcuts, enhancing productivity. Error messages are displayed prominently with clear indicators, and truncated output includes visual cues to indicate the presence of hidden content. The TUI also provides navigation between multiple command executions within a session, allowing users to review previous commands and their results. Contextual information such as the current working directory is displayed alongside command output to provide execution context. The integration between the shell system and TUI follows a component-based architecture that allows for extensible display of command results and interactive elements.

```mermaid
sequenceDiagram
participant User as "User"
participant TUI as "Terminal UI"
participant Shell as "Shell System"
participant Command as "Command Executor"
User->>TUI : Enter Command
TUI->>Shell : Submit Command
Shell->>Command : Execute Command
Command-->>TUI : Streaming Output
TUI->>TUI : Update Display
Command-->>Shell : Final Result
Shell->>TUI : Complete Result
TUI->>User : Display Formatted Output
Note over TUI,Command : Animated progress indicator shown during execution
Note over TUI,User : Copy functionality available for command and output
```

**Diagram sources**
- [tool.go](file://internal/tui/components/chat/messages/tool.go#L140-L146)
- [tool.go](file://internal/tui/components/chat/messages/tool.go#L175-L190)
- [tool.go](file://internal/tui/components/chat/messages/tool.go#L199-L209)
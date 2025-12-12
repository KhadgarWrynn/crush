# Tool System

<cite>
**Referenced Files in This Document**   
- [tools.go](file://internal/llm/tools/tools.go)
- [bash.go](file://internal/llm/tools/bash.go)
- [view.go](file://internal/llm/tools/view.go)
- [edit.go](file://internal/llm/tools/edit.go)
- [write.go](file://internal/llm/tools/write.go)
- [grep.go](file://internal/llm/tools/grep.go)
- [rg.go](file://internal/llm/tools/rg.go)
- [glob.go](file://internal/llm/tools/glob.go)
- [ls.go](file://internal/llm/tools/ls.go)
- [fetch.go](file://internal/llm/tools/fetch.go)
- [download.go](file://internal/llm/tools/download.go)
- [diagnostics.go](file://internal/llm/tools/diagnostics.go)
- [sourcegraph.go](file://internal/llm/tools/sourcegraph.go)
- [safe.go](file://internal/llm/tools/safe.go)
- [file.go](file://internal/llm/tools/file.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Core Tools](#core-tools)
3. [Tool Interface and Implementation](#tool-interface-and-implementation)
4. [Tool Invocation and Execution](#tool-invocation-and-execution)
5. [Permission Model](#permission-model)
6. [Safety Mechanisms](#safety-mechanisms)
7. [Common Issues and Troubleshooting](#common-issues-and-troubleshooting)
8. [Custom Tool Development](#custom-tool-development)
9. [Conclusion](#conclusion)

## Introduction
The Tool System in Crush provides secure execution interfaces that enable AI agents to interact with the file system, shell, and network. These tools are designed with robust safety mechanisms, permission controls, and execution safeguards to ensure reliable and secure operations. The system allows agents to perform various tasks through structured JSON calls in messages, which are then executed with proper sandboxing and validation.

The tools are implemented in the `internal/llm/tools` package and follow a consistent interface pattern. Each tool is designed to perform specific operations while adhering to security best practices and providing clear feedback to users. The system integrates with Crush's permission model to ensure that potentially dangerous operations require explicit user approval, unless operating in YOLO mode.

**Section sources**
- [tools.go](file://internal/llm/tools/tools.go#L1-L86)

## Core Tools
The Crush tool system provides several core tools that enable AI agents to interact with various aspects of the computing environment. These tools are designed to be both powerful and safe, with built-in validation and security measures.

### File Operations
The file operations tools provide secure access to the file system for reading, writing, and managing files.

**View Tool**: The `view` tool reads and displays file contents with line numbers, allowing agents to examine code, logs, or text data. It includes safety features such as maximum file size limits (250KB), automatic truncation of long lines (2000 characters), and suggestions for similar file names when a requested file isn't found. The tool also integrates with LSP diagnostics to provide real-time feedback on code quality.

**Edit Tool**: The `edit` tool modifies files by replacing text, creating new files, or deleting content. It requires extensive context to ensure unique identification of text to be replaced, preventing accidental changes to the wrong code sections. The tool supports creating new files, deleting content, and replacing text with options for single or global replacements.

**Write Tool**: The `write` tool creates or updates files in the filesystem. It can create new files or overwrite existing ones while automatically creating parent directories if they don't exist. The tool includes safety checks to prevent overwriting files that have been modified since they were last read.

**Section sources**
- [view.go](file://internal/llm/tools/view.go#L1-L375)
- [edit.go](file://internal/llm/tools/edit.go#L1-L538)
- [write.go](file://internal/llm/tools/write.go#L1-L237)

### Shell Execution
The `bash` tool executes commands in a persistent shell session with comprehensive security measures. It uses a shell interpreter (mvdan/sh) that mimics Bash language across platforms, including Windows.

The tool implements a multi-layered security approach:
- **Command blocking**: A predefined list of banned commands (package managers, system administration tools, network tools) are blocked
- **Argument blocking**: Specific dangerous command arguments are blocked (e.g., `apt install`, `npm install --global`)
- **Read-only command optimization**: Safe read-only commands bypass permission requests
- **Output truncation**: Output is truncated at 30,000 characters with clear indication of truncation
- **Execution timeouts**: Commands timeout after 1 minute by default (configurable up to 10 minutes)

The tool maintains shell state persistence, meaning environment variables, virtual environments, and current directory settings persist between commands. Agents are encouraged to use absolute paths and avoid `cd` commands unless explicitly requested by users.

**Section sources**
- [bash.go](file://internal/llm/tools/bash.go#L1-L470)
- [safe.go](file://internal/llm/tools/safe.go#L1-L71)

### Code Search
The code search tools provide efficient ways to find files and content within the codebase.

**Grep Tool**: The `grep` tool searches file contents for specific text or patterns, returning matching files sorted by modification time (newest first). It supports regex patterns and can filter results by file type. The tool respects `.gitignore` and `.crushignore` patterns to skip ignored files and directories. It uses ripgrep (rg) when available for better performance, falling back to a built-in Go implementation.

**Glob Tool**: The `glob` tool finds files by name patterns, returning matching paths sorted by modification time. It supports standard glob pattern syntax including `*`, `**`, `?`, and character classes. The tool skips hidden files and has a limit of 100 results to prevent overwhelming output.

**Section sources**
- [grep.go](file://internal/llm/tools/grep.go#L1-L478)
- [rg.go](file://internal/llm/tools/rg.go#L1-L54)
- [glob.go](file://internal/llm/tools/glob.go#L1-L188)

### Web Access
The web access tools enable agents to retrieve content from the internet while maintaining security.

**Fetch Tool**: The `fetch` tool retrieves content from URLs and returns it in specified formats (text, markdown, or HTML). It automatically handles HTTP redirects and sets reasonable timeouts. The tool validates input parameters and supports a maximum response size of 5MB. It converts HTML content to text or markdown as requested, making web content more accessible for analysis.

**Download Tool**: The `download` tool saves binary data from URLs to local files. It supports any file type and automatically creates parent directories if they don't exist. The tool has a maximum file size limit of 100MB and handles large files efficiently with streaming. It will overwrite existing files without warning, so agents should check for existing files before downloading.

**Section sources**
- [fetch.go](file://internal/llm/tools/fetch.go#L1-L264)
- [download.go](file://internal/llm/tools/download.go#L1-L224)

## Tool Interface and Implementation
The tool system is built around a consistent interface that ensures uniform behavior across all tools.

### Tools Interface
All tools implement the `BaseTool` interface defined in `tools.go`:

```mermaid
classDiagram
class BaseTool {
+Info() ToolInfo
+Name() string
+Run(ctx context.Context, params ToolCall) (ToolResponse, error)
}
class ToolInfo {
+Name string
+Description string
+Parameters map[string]any
+Required []string
}
class ToolCall {
+ID string
+Name string
+Input string
}
class ToolResponse {
+Type toolResponseType
+Content string
+Metadata string
+IsError bool
}
BaseTool <|-- bashTool
BaseTool <|-- viewTool
BaseTool <|-- editTool
BaseTool <|-- writeTool
BaseTool <|-- grepTool
BaseTool <|-- globTool
BaseTool <|-- lsTool
BaseTool <|-- fetchTool
BaseTool <|-- downloadTool
BaseTool <|-- diagnosticsTool
BaseTool <|-- sourcegraphTool
```

**Diagram sources**
- [tools.go](file://internal/llm/tools/tools.go#L69-L73)

The `ToolInfo` struct provides metadata about each tool, including its name, description, parameters, and required fields. This information is used to generate the tool's schema for LLM integration.

### Individual Tool Handlers
Each tool is implemented as a struct that satisfies the `BaseTool` interface. The implementation follows a consistent pattern:

1. **Constructor functions**: Each tool has a `NewXxxTool` constructor that initializes the tool with necessary dependencies (permissions service, working directory, LSP clients, etc.)

2. **Name method**: Returns the tool's name constant (e.g., `BashToolName`, `ViewToolName`)

3. **Info method**: Returns a `ToolInfo` struct with detailed description and parameter specifications

4. **Run method**: Executes the tool's functionality with proper error handling and security checks

The tools are designed to be stateful, maintaining references to services like permission managers, LSP clients, and file history services. This allows them to integrate with Crush's broader ecosystem while maintaining separation of concerns.

**Section sources**
- [tools.go](file://internal/llm/tools/tools.go#L1-L86)
- [bash.go](file://internal/llm/tools/bash.go#L30-L35)
- [view.go](file://internal/llm/tools/view.go#L30-L34)

## Tool Invocation and Execution
Tools are invoked through structured JSON calls in messages, following a consistent execution pattern.

### Invocation Process
When an AI agent needs to use a tool, it generates a structured JSON call that includes:

1. **Tool ID**: A unique identifier for the tool call
2. **Tool name**: The name of the tool to invoke
3. **Input parameters**: A JSON string containing the tool-specific parameters

For example, a view tool call might look like:
```json
{
  "id": "call_123",
  "name": "view",
  "input": "{\"file_path\": \"/src/main.go\", \"offset\": 0, \"limit\": 2000}"
}
```

### Execution Flow
The execution flow for tool calls follows these steps:

```mermaid
sequenceDiagram
participant Agent as "AI Agent"
participant ToolSystem as "Tool System"
participant Permission as "Permission Service"
participant Tool as "Specific Tool"
Agent->>ToolSystem : Send tool call with JSON parameters
ToolSystem->>ToolSystem : Parse tool call and identify tool
ToolSystem->>Tool : Create tool instance with dependencies
alt Requires Permission
Tool->>Permission : Request permission with context
Permission-->>Tool : Return permission decision
alt Permission Denied
Tool-->>ToolSystem : Return permission error
ToolSystem-->>Agent : Notify permission denied
else Permission Granted
Tool->>Tool : Execute tool logic
end
else No Permission Required
Tool->>Tool : Execute tool logic
end
Tool-->>ToolSystem : Return tool response
ToolSystem-->>Agent : Deliver tool response with metadata
```

**Diagram sources**
- [tools.go](file://internal/llm/tools/tools.go#L72-L73)
- [bash.go](file://internal/llm/tools/bash.go#L340-L449)
- [view.go](file://internal/llm/tools/view.go#L119-L256)

The `GetContextValues` function extracts session and message IDs from the context, which are required for permission requests and audit logging. This ensures that all tool executions are properly tracked and associated with the correct user session.

## Permission Model
The tool system integrates with Crush's permission model to ensure secure operations.

### Permission Integration
Each tool request requires user approval unless operating in YOLO (You Only Live Once) mode, which bypasses permission checks for trusted operations.

The permission system works as follows:

1. **Context extraction**: The system extracts session and message IDs from the context using `GetContextValues`
2. **Permission request**: Before executing potentially dangerous operations, tools call the permission service's `Request` method with a `CreatePermissionRequest`
3. **User approval**: The user is prompted to approve or deny the request through the UI
4. **Execution decision**: If approved, the tool proceeds; if denied, it returns a permission error

```mermaid
flowchart TD
Start([Tool Execution])
--> CheckContext["Extract session and message IDs"]
--> CheckOperation["Is operation potentially dangerous?"]
--> |Yes| RequestPermission["Request user permission"]
--> WaitForApproval["Wait for user response"]
--> |Approved| Execute["Execute tool"]
--> |Denied| ReturnError["Return permission error"]
--> |No| Execute
--> End([Return result])
style CheckOperation fill:#f9f,stroke:#333
style RequestPermission fill:#bbf,stroke:#333
style WaitForApproval fill:#bbf,stroke:#333
```

**Diagram sources**
- [tools.go](file://internal/llm/tools/tools.go#L75-L85)
- [bash.go](file://internal/llm/tools/bash.go#L368-L388)
- [view.go](file://internal/llm/tools/view.go#L135-L168)

### Permission Scenarios
Different tools have different permission requirements:

- **File operations**: Reading files outside the working directory requires permission
- **Shell execution**: Most bash commands require permission, except for safe read-only commands
- **Web access**: Fetching and downloading content from URLs requires permission
- **Code search**: Generally doesn't require permission as it's read-only

The system maintains a list of safe commands that don't require permission, including basic shell utilities (`ls`, `ps`, `pwd`, `echo`) and read-only Git commands (`git status`, `git log`, `git diff`).

**Section sources**
- [bash.go](file://internal/llm/tools/bash.go#L367-L388)
- [safe.go](file://internal/llm/tools/safe.go#L5-L71)

## Safety Mechanisms
The tool system implements multiple safety mechanisms to prevent misuse and ensure reliable operation.

### Command Validation
Tools perform extensive validation of inputs before execution:

- **Parameter validation**: Required parameters are checked, and invalid JSON inputs return clear error messages
- **Path validation**: File paths are validated and converted to absolute paths when necessary
- **Size limits**: File operations are limited by size (250KB for reading, 100MB for downloads)
- **Content validation**: Response content is validated for UTF-8 encoding

### Output Truncation
To prevent overwhelming output, several tools implement truncation:

- **Bash tool**: Output is truncated at 30,000 characters with clear indication of truncation
- **View tool**: Lines longer than 2,000 characters are truncated
- **Search tools**: Results are limited to 100 files to prevent excessive output

### Execution Timeouts
Tools implement timeouts to prevent hanging operations:

- **Bash tool**: Commands timeout after 1 minute by default (configurable up to 10 minutes)
- **Fetch tool**: HTTP requests timeout after 30 seconds
- **Download tool**: Downloads timeout after 5 minutes by default
- **Sourcegraph tool**: API requests timeout after 30 seconds

### File System Protection
The system includes several mechanisms to protect the file system:

- **Read-before-write**: The edit tool requires files to be read before they can be modified
- **Modification detection**: Tools check if files have been modified since last read to prevent conflicts
- **History tracking**: File modifications are tracked in the history service for audit and recovery
- **Directory protection**: Hidden directories and system directories are skipped by default

**Section sources**
- [bash.go](file://internal/llm/tools/bash.go#L346-L350)
- [view.go](file://internal/llm/tools/view.go#L209-L212)
- [edit.go](file://internal/llm/tools/edit.go#L285-L296)
- [fetch.go](file://internal/llm/tools/fetch.go#L71-L77)

## Common Issues and Troubleshooting
The tool system addresses several common issues that arise during AI agent operations.

### Permission Fatigue
Frequent permission requests can lead to user fatigue. The system mitigates this through:

- **Safe command optimization**: Read-only commands that pose minimal risk don't require permission
- **Batch operations**: Multiple related operations can be grouped to reduce permission prompts
- **YOLO mode**: Users can enable YOLO mode to bypass permissions for trusted operations

### Tool Failure Handling
The system handles tool failures gracefully:

- **Clear error messages**: Errors include specific details about what went wrong
- **Context preservation**: Failed operations don't disrupt the agent's context or state
- **Retry mechanisms**: Transient failures (network issues) can be retried with appropriate delays

### Security Bypass Attempts
The system prevents common security bypass attempts:

- **Command injection**: Input validation and command blocking prevent injection attacks
- **Path traversal**: Path validation ensures operations stay within permitted directories
- **Resource exhaustion**: Size limits and timeouts prevent denial-of-service attacks

### Common Error Scenarios
Agents may encounter several common error scenarios:

- **File not found**: The view tool suggests similar file names when a requested file isn't found
- **Multiple matches**: The edit tool requires unique context to prevent ambiguous replacements
- **Permission denied**: Clear messages explain why permission was required and how to proceed
- **Output truncated**: Messages indicate when output has been truncated and suggest alternatives

**Section sources**
- [view.go](file://internal/llm/tools/view.go#L175-L197)
- [edit.go](file://internal/llm/tools/edit.go#L321-L323)
- [bash.go](file://internal/llm/tools/bash.go#L416-L426)

## Custom Tool Development
Developers can create custom tools by implementing the `BaseTool` interface and integrating with the existing system.

### Creating Custom Tools
To create a custom tool:

1. Define a struct that holds the tool's dependencies
2. Implement the `Name()`, `Info()`, and `Run()` methods
3. Create a constructor function that initializes the tool
4. Register the tool with the tool system

```go
type customTool struct {
    dependencies // Add required dependencies
}

func (t *customTool) Name() string {
    return "custom"
}

func (t *customTool) Info() ToolInfo {
    return ToolInfo{
        Name:        "custom",
        Description: "A custom tool description",
        Parameters:  map[string]any{/* parameters */},
        Required:    []string{"required_param"},
    }
}

func (t *customTool) Run(ctx context.Context, call ToolCall) (ToolResponse, error) {
    // Implement tool logic
    return NewTextResponse("Success"), nil
}

func NewCustomTool(dependencies) BaseTool {
    return &customTool{dependencies}
}
```

### Integration with External Services
Custom tools can integrate with external services by:

- Using the HTTP client for API calls
- Implementing proper error handling and timeouts
- Respecting the permission model for sensitive operations
- Providing clear documentation in the tool description

When integrating with external services, tools should:
- Validate input parameters thoroughly
- Handle authentication securely
- Implement appropriate rate limiting
- Provide meaningful error messages

**Section sources**
- [tools.go](file://internal/llm/tools/tools.go#L69-L73)
- [sourcegraph.go](file://internal/llm/tools/sourcegraph.go#L26-L395)

## Conclusion
The Tool System in Crush provides a comprehensive, secure, and extensible framework for AI agents to interact with the computing environment. By implementing a consistent interface, robust safety mechanisms, and thoughtful permission controls, the system enables powerful functionality while minimizing risks.

The core tools for file operations, shell execution, code search, and web access cover the most common use cases for AI-assisted development. The system's design emphasizes security through command validation, output truncation, execution timeouts, and permission requirements, while providing mechanisms like YOLO mode for trusted operations.

For developers, the system offers a clear pattern for creating custom tools that integrate seamlessly with the existing ecosystem. The combination of structured interfaces, comprehensive documentation, and safety features makes the Tool System a reliable foundation for AI-powered development workflows.
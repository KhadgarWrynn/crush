# Tool System

<cite>
**Referenced Files in This Document**   
- [tools.go](file://internal/llm/tools/tools.go)
- [bash.go](file://internal/llm/tools/bash.go)
- [view.go](file://internal/llm/tools/view.go)
- [edit.go](file://internal/llm/tools/edit.go)
- [write.go](file://internal/llm/tools/write.go)
- [ls.go](file://internal/llm/tools/ls.go)
- [file.go](file://internal/llm/tools/file.go)
- [permission.go](file://internal/permission/permission.go)
- [diff.go](file://internal/diff/diff.go)
- [lsp.go](file://internal/lsp/client.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Tool Interface and Registration](#tool-interface-and-registration)
3. [File Operations with Versioning](#file-operations-with-versioning)
4. [Shell Command Execution](#shell-command-execution)
5. [Code Search Tools](#code-search-tools)
6. [Web Access Tools](#web-access-tools)
7. [Diagnostic Tools](#diagnostic-tools)
8. [Permission System](#permission-system)
9. [Tool Invocation Examples](#tool-invocation-examples)
10. [Safety Measures](#safety-measures)
11. [Custom Tool Development](#custom-tool-development)

## Introduction
The Crush tool system provides a secure execution framework that enables LLM agents to interact with the local development environment through a curated set of tools. These tools allow for file operations, shell command execution, code search, web access, and diagnostics while maintaining strict security controls and user permissions. The system is designed to enhance developer productivity by bridging the gap between natural language instructions and concrete development tasks.

## Tool Interface and Registration

The tool system in Crush is built around a standardized interface that all tools must implement. This interface ensures consistency in how tools are discovered, described, and executed within the framework.

```go
type BaseTool interface {
    Info() ToolInfo
    Name() string
    Run(ctx context.Context, params ToolCall) (ToolResponse, error)
}
```

Each tool provides metadata through the `Info()` method, which returns a `ToolInfo` struct containing the tool's name, description, parameters, and required fields. This metadata is used by the LLM to understand how to properly invoke the tool.

The `Run()` method executes the tool's functionality with the provided parameters and returns a `ToolResponse` containing the result. Tools are registered through the framework's tool registry, which makes them available for use by the agent.

**Section sources**
- [tools.go](file://internal/llm/tools/tools.go#L15-L85)

## File Operations with Versioning

The file operation tools in Crush provide comprehensive capabilities for viewing, editing, and writing files with built-in versioning and change tracking.

### View Tool
The `view` tool allows reading file contents with line numbers and context. It enforces several safety measures:

- Maximum file size of 250KB
- Line length truncation at 2000 characters
- Automatic detection of image files
- Permission checks for files outside the working directory

```mermaid
flowchart TD
A["User requests file view"] --> B{File exists?}
B --> |No| C["Suggest similar filenames"]
B --> |Yes| D{Directory?}
D --> |Yes| E["Return error"]
D --> |No| F{Size > 250KB?}
F --> |Yes| G["Return size error"]
F --> |No| H["Read file content"]
H --> I["Add line numbers"]
I --> J["Return formatted output"]
```

**Diagram sources**
- [view.go](file://internal/llm/tools/view.go#L100-L374)

### Edit Tool
The `edit` tool performs precise text replacements in files, supporting three operations:
1. **Create**: New file creation with content
2. **Replace**: Text replacement with context validation
3. **Delete**: Content removal

The tool requires exact matching of the `old_string` parameter, including whitespace and indentation. For replacements, it verifies that the target text appears only once unless `replace_all` is set to true.

```mermaid
sequenceDiagram
participant Agent
participant EditTool
participant FileSystem
participant History
Agent->>EditTool : Call with file_path, old_string, new_string
EditTool->>FileSystem : Read current file content
EditTool->>EditTool : Validate old_string exists and is unique
EditTool->>History : Record current version
EditTool->>FileSystem : Write updated content
EditTool->>History : Record new version
EditTool-->>Agent : Return success response
```

**Diagram sources**
- [edit.go](file://internal/llm/tools/edit.go#L100-L537)
- [file.go](file://internal/llm/tools/file.go#L1-L53)

### Write Tool
The `write` tool creates or overwrites entire files. It differs from `edit` by replacing the complete file content rather than making targeted changes.

Key features:
- Automatic parent directory creation
- Content change detection to avoid unnecessary writes
- File modification time validation
- LSP diagnostic integration

The tool checks if the file has been modified since it was last read to prevent overwriting concurrent changes.

**Section sources**
- [write.go](file://internal/llm/tools/write.go#L1-L236)

## Shell Command Execution

The `bash` tool provides secure shell command execution with sandboxing and command validation.

### Security Restrictions
The tool implements multiple security layers:

- **Banned commands**: Network tools, system administration, package managers
- **Argument blocking**: Prevents installation commands
- **Timeout enforcement**: Maximum 10-minute execution
- **Output truncation**: Limits at 30,000 characters

```go
var bannedCommands = []string{
    // Network tools
    "curl", "wget", "ssh", "scp",
    // System administration
    "sudo", "su", "doas",
    // Package managers
    "apt", "yum", "pacman", "brew",
}
```

### Persistent Shell Session
Commands execute in a persistent shell session where state (environment variables, working directory) persists between calls. This allows for multi-step workflows while maintaining context.

The tool provides metadata with each response, including:
- Start and end timestamps
- Working directory
- Command output
- Exit codes

```mermaid
flowchart LR
A["Command Input"] --> B{Valid Command?}
B --> |No| C["Return error"]
B --> |Yes| D{Requires Permission?}
D --> |Yes| E["Request user approval"]
D --> |No| F["Execute command"]
E --> |Approved| F
E --> |Denied| G["Return permission error"]
F --> H["Capture output"]
H --> I["Truncate if necessary"]
I --> J["Return response with metadata"]
```

**Diagram sources**
- [bash.go](file://internal/llm/tools/bash.go#L100-L469)

**Section sources**
- [bash.go](file://internal/llm/tools/bash.go#L1-L469)
- [shell.go](file://internal/shell/shell.go#L1-L100)

## Code Search Tools

The code search tools provide efficient ways to locate files and content without using potentially dangerous shell commands.

### Grep Tool
The `grep` tool searches file contents for specific patterns. It integrates with the LSP system to provide accurate results while avoiding the security risks of direct shell access.

### Glob Tool
The `glob` tool finds files based on name patterns using glob expressions. It respects `.gitignore` and `.crushignore` files to focus on relevant files.

Both tools are preferred over shell commands like `find` and `grep`, which are restricted for security reasons. They provide targeted search capabilities with proper permission handling.

**Section sources**
- [grep.go](file://internal/llm/tools/grep.go#L1-L100)
- [glob.go](file://internal/llm/tools/glob.go#L1-L100)

## Web Access Tools

The web access tools allow controlled interaction with external resources while maintaining security boundaries.

### Fetch Tool
The `fetch` tool retrieves content from URLs using HTTP GET requests. It supports:
- Basic authentication
- Custom headers
- Response size limits
- MIME type validation

### Download Tool
The `download` tool saves remote files to the local filesystem. It includes:
- Filename validation
- Directory traversal protection
- Size limits
- Antivirus scanning (when available)

Both tools require explicit user permission for external network access and are subject to the global permission system.

**Section sources**
- [fetch.go](file://internal/llm/tools/fetch.go#L1-L100)
- [download.go](file://internal/llm/tools/download.go#L1-L100)

## Diagnostic Tools

The diagnostic tools integrate with development ecosystems to provide enhanced context and analysis.

### LSP Integration
The system connects to Language Server Protocol (LSP) servers for:
- Real-time code analysis
- Error and warning detection
- Type information
- Definition and reference finding

When files are viewed or edited, the system automatically opens them in the LSP session and displays relevant diagnostics.

### Sourcegraph Integration
The `sourcegraph` tool enables code search across repositories using Sourcegraph's search capabilities. It supports:
- Regular expression searches
- Structural search
- Repository filtering
- Code intelligence

These diagnostic tools enhance the agent's understanding of the codebase without requiring direct access to the underlying implementation details.

**Section sources**
- [diagnostics.go](file://internal/llm/tools/diagnostics.go#L1-L100)
- [sourcegraph.go](file://internal/llm/tools/sourcegraph.go#L1-L100)
- [lsp.go](file://internal/lsp/client.go#L1-L100)

## Permission System

The permission system governs all tool executions, ensuring user control over agent activities.

### Permission Workflow
1. Tool execution request
2. Permission check against allowed tools
3. User prompt if not pre-approved
4. Execution if approved
5. Logging of the action

```go
type CreatePermissionRequest struct {
    SessionID  string
    Path       string
    ToolCallID string
    ToolName   string
    Action     string
    Description string
    Params     any
}
```

### Configuration
Users can pre-approve tools in the configuration:

```json
{
  "permissions": {
    "allowed_tools": [
      "view",
      "ls",
      "grep",
      "edit"
    ]
  }
}
```

The `--yolo` flag bypasses all permission checks but is strongly discouraged for production use.

**Section sources**
- [permission.go](file://internal/permission/permission.go#L1-L50)

## Tool Invocation Examples

### File Viewing
```json
{
  "id": "call_123",
  "name": "view",
  "input": {
    "file_path": "main.go",
    "offset": 0,
    "limit": 100
  }
}
```

### Code Modification
```json
{
  "id": "call_456",
  "name": "edit",
  "input": {
    "file_path": "/project/main.go",
    "old_string": "func main() {\n    fmt.Println(\"Hello World\")\n}",
    "new_string": "func main() {\n    fmt.Println(\"Hello Crush\")\n}",
    "replace_all": false
  }
}
```

### Shell Command
```json
{
  "id": "call_789",
  "name": "bash",
  "input": {
    "command": "git status",
    "timeout": 30000
  }
}
```

These examples demonstrate the standardized JSON format used for tool calls, ensuring consistent parsing and execution across all tools.

**Section sources**
- [tools.go](file://internal/llm/tools/tools.go#L60-L85)
- [bash.go](file://internal/llm/tools/bash.go#L150-L200)
- [edit.go](file://internal/llm/tools/edit.go#L150-L200)

## Safety Measures

The tool system implements multiple safety measures to prevent unintended consequences.

### Command Validation
All commands are validated against:
- Banned command lists
- Dangerous argument patterns
- Directory traversal attempts
- Absolute path requirements

### Output Truncation
Large outputs are truncated to prevent overwhelming responses:

```go
func truncateOutput(content string) string {
    if len(content) <= MaxOutputLength {
        return content
    }
    
    halfLength := MaxOutputLength / 2
    start := content[:halfLength]
    end := content[len(content)-halfLength:]
    
    truncatedLinesCount := countLines(content[halfLength : len(content)-halfLength])
    return fmt.Sprintf("%s\n\n... [%d lines truncated] ...\n\n%s", start, truncatedLinesCount, end)
}
```

### File Operation Safeguards
- Require reading a file before editing
- Verify file modification times
- Prevent overwriting of unmodified content
- Track file access history

These measures ensure that tool operations are safe, predictable, and reversible.

**Section sources**
- [bash.go](file://internal/llm/tools/bash.go#L400-L469)
- [edit.go](file://internal/llm/tools/edit.go#L300-L400)
- [write.go](file://internal/llm/tools/write.go#L150-L200)

## Custom Tool Development

Developers can extend the tool system by creating custom tools that implement the `BaseTool` interface.

### Implementation Steps
1. Define a new struct implementing `BaseTool`
2. Implement the `Info()` method with tool metadata
3. Implement the `Run()` method with core functionality
4. Register the tool with the tool registry

### Best Practices
- Use descriptive parameter names
- Provide comprehensive tool descriptions
- Implement proper error handling
- Include relevant metadata in responses
- Respect user permissions
- Handle edge cases gracefully

Custom tools can leverage existing utilities for:
- File system operations
- LSP integration
- Permission checks
- Output formatting
- History tracking

This extensibility allows the tool system to adapt to specific project requirements while maintaining security and consistency.

**Section sources**
- [tools.go](file://internal/llm/tools/tools.go#L15-L85)
- [safe.go](file://internal/llm/tools/safe.go#L1-L50)
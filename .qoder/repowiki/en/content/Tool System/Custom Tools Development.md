# Custom Tools Development

<cite>
**Referenced Files in This Document**   
- [tools.go](file://internal/llm/tools/tools.go)
- [bash.go](file://internal/llm/tools/bash.go)
- [edit.go](file://internal/llm/tools/edit.go)
- [write.go](file://internal/llm/tools/write.go)
- [grep.go](file://internal/llm/tools/grep.go)
- [ls.go](file://internal/llm/tools/ls.go)
- [file.go](file://internal/llm/tools/file.go)
- [permission.go](file://internal/permission/permission.go)
- [agent-tool.go](file://internal/llm/agent/agent-tool.go)
- [agent.go](file://internal/llm/agent/agent.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Tool Interface Definition](#tool-interface-definition)
3. [Tool Registration Process](#tool-registration-process)
4. [Security and Permission Integration](#security-and-permission-integration)
5. [Argument Validation with JSON Schema](#argument-validation-with-json-schema)
6. [Execution Context Handling](#execution-context-handling)
7. [Simple Utility Tools Implementation](#simple-utility-tools-implementation)
8. [Complex Multi-Step Tools Implementation](#complex-multi-step-tools-implementation)
9. [Testing Strategies](#testing-strategies)
10. [Packaging and Distribution](#packaging-and-distribution)
11. [Error Handling and Logging](#error-handling-and-logging)
12. [Performance Monitoring](#performance-monitoring)

## Introduction
This document provides comprehensive guidance on developing custom tools for the Crush platform, focusing on the extensible tool registry system. It covers the complete lifecycle of tool development from interface definition and registration to security integration, testing, and distribution. The document explains how to implement both simple utility tools and complex multi-step tools while following security best practices and integrating with the permission system. Developers will learn how to validate tool arguments using JSON schema, handle execution context from agents, and implement proper error handling, logging, and performance monitoring.

## Tool Interface Definition
The Crush platform defines a standardized interface for all tools through the `BaseTool` interface, which establishes the contract that all tools must implement. This interface ensures consistency across different tool implementations and enables the platform to interact with tools in a uniform manner.

```mermaid
classDiagram
class BaseTool {
<<interface>>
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
BaseTool <|.. bashTool : implements
BaseTool <|.. editTool : implements
BaseTool <|.. writeTool : implements
BaseTool <|.. grepTool : implements
BaseTool <|.. lsTool : implements
```

**Diagram sources**
- [tools.go](file://internal/llm/tools/tools.go#L68-L72)
- [tools.go](file://internal/llm/tools/tools.go#L8-L13)
- [tools.go](file://internal/llm/tools/tools.go#L63-L67)
- [tools.go](file://internal/llm/tools/tools.go#L30-L34)

**Section sources**
- [tools.go](file://internal/llm/tools/tools.go#L68-L72)

The `BaseTool` interface consists of three essential methods:
- `Info()`: Returns metadata about the tool including its name, description, parameters, and required fields
- `Name()`: Returns the unique identifier for the tool
- `Run()`: Executes the tool with the provided parameters and returns a response

Each tool must provide a comprehensive description in the `Info()` method that includes usage guidelines, limitations, and cross-platform considerations. The `ToolInfo` structure contains the JSON schema for the tool's parameters, which is used for validation and documentation purposes.

## Tool Registration Process
Tools are registered through constructor functions that instantiate the tool with the necessary dependencies and return a `BaseTool` interface. The registration process occurs during agent initialization, where all available tools are collected and made available to the LLM.

```mermaid
sequenceDiagram
participant Agent as Agent Initialization
participant ToolRegistry as Tool Registry
participant Tool as Custom Tool
Agent->>ToolRegistry : Initialize with dependencies
loop For each tool type
ToolRegistry->>Tool : Call constructor (e.g., NewBashTool)
Tool-->>ToolRegistry : Return BaseTool implementation
ToolRegistry->>ToolRegistry : Add tool to internal collection
end
ToolRegistry-->>Agent : Return complete tool set
Agent->>LLM : Provide tools for function calling
```

**Diagram sources**
- [agent.go](file://internal/llm/agent/agent.go#L92-L236)
- [bash.go](file://internal/llm/tools/bash.go#L306-L315)
- [edit.go](file://internal/llm/tools/edit.go#L106-L113)
- [write.go](file://internal/llm/tools/write.go#L80-L87)

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L92-L236)

The registration process follows these steps:
1. Create a constructor function (e.g., `NewBashTool`, `NewEditTool`) that accepts required dependencies
2. Initialize the tool struct with dependencies such as permission services, LSP clients, and working directory
3. Return the tool instance as a `BaseTool` interface
4. During agent initialization, call all relevant constructor functions to register tools

The agent initialization process in `NewAgent` collects all available tools by calling their constructor functions and adding them to the agent's tool collection. Tools can be filtered based on the agent's configuration, allowing for different tool sets for different agent types.

## Security and Permission Integration
The Crush platform implements a comprehensive permission system that requires explicit user approval for potentially dangerous operations. All tools that perform write operations or access external resources must integrate with the permission system to ensure security.

```mermaid
flowchart TD
Start([Tool Execution]) --> CheckOperationType["Check if operation requires permission"]
CheckOperationType --> |Read-only| ExecuteImmediately["Execute without permission"]
CheckOperationType --> |Write/External| RequestPermission["Request permission via permission.Request()"]
RequestPermission --> UserApproval["Wait for user approval"]
UserApproval --> |Approved| ExecuteOperation["Execute operation"]
UserApproval --> |Denied| ReturnError["Return permission denied error"]
ExecuteOperation --> Complete([Operation Complete])
ReturnError --> Complete
```

**Diagram sources**
- [bash.go](file://internal/llm/tools/bash.go#L339-L448)
- [edit.go](file://internal/llm/tools/edit.go#L193-L269)
- [permission.go](file://internal/permission/permission.go#L1-L50)

**Section sources**
- [bash.go](file://internal/llm/tools/bash.go#L339-L448)

The permission integration process involves:
1. Identifying operations that require permission (file writes, command execution, network requests)
2. Creating a permission request with details about the operation
3. Calling `permissions.Request()` with the request details
4. Proceeding only if the request is granted
5. Returning a permission denied error if the request is rejected

Tools like `bashTool` and `editTool` implement security checks by maintaining lists of banned commands and requiring explicit permission for potentially dangerous operations. The `bashTool` specifically blocks system administration commands, package managers, and network tools to prevent security risks.

## Argument Validation with JSON Schema
All tools in Crush use JSON schema validation to ensure that input parameters are correct and complete before execution. The validation is defined in the tool's `Info()` method, which returns a `ToolInfo` structure containing the JSON schema for the tool's parameters.

```mermaid
classDiagram
class ToolInfo {
+Name string
+Description string
+Parameters map[string]any
+Required []string
}
class ParameterSchema {
+type string
+description string
+properties map[string]any
+required []string
}
ToolInfo --> ParameterSchema : contains
ParameterSchema --> ParameterSchema : nested
```

**Diagram sources**
- [tools.go](file://internal/llm/tools/tools.go#L8-L13)
- [bash.go](file://internal/llm/tools/bash.go#L321-L337)
- [edit.go](file://internal/llm/tools/edit.go#L119-L143)

**Section sources**
- [bash.go](file://internal/llm/tools/bash.go#L321-L337)

The JSON schema validation process works as follows:
1. Define the parameter schema in the tool's `Info()` method using a map structure
2. Specify the type, description, and validation rules for each parameter
3. Mark required parameters in the `Required` field
4. The LLM platform automatically validates inputs against this schema before calling the tool
5. Invalid inputs result in a parsing error before the tool is executed

For example, the `bashTool` validates that the `command` parameter is a non-empty string and that the `timeout` parameter is a number within acceptable limits. The `editTool` validates that `file_path`, `old_string`, and `new_string` are all provided for replacement operations.

## Execution Context Handling
Tools in Crush have access to execution context through context values that provide information about the current session and message. This context is essential for maintaining state and ensuring proper operation within the agent framework.

```mermaid
sequenceDiagram
participant LLM as Language Model
participant Agent as Agent Framework
participant Tool as Custom Tool
LLM->>Agent : Request tool execution
Agent->>Agent : Add context values (session_id, message_id)
Agent->>Tool : Call Run() with context
Tool->>Tool : Extract context with GetContextValues()
Tool->>Tool : Use context for operations
Tool-->>Agent : Return result
Agent-->>LLM : Return tool result
```

**Diagram sources**
- [tools.go](file://internal/llm/tools/tools.go#L75-L84)
- [agent-tool.go](file://internal/llm/agent/agent-tool.go#L44-L93)
- [bash.go](file://internal/llm/tools/bash.go#L339-L448)

**Section sources**
- [tools.go](file://internal/llm/tools/tools.go#L75-L84)

The execution context handling process involves:
1. The agent framework adding session and message IDs to the context before tool execution
2. Tools extracting these values using the `GetContextValues()` helper function
3. Using the context values for permission requests, file history tracking, and session management
4. Ensuring operations are scoped to the correct session and message

The `GetContextValues()` function retrieves the session ID and message ID from the context, which are required for permission requests and file operation tracking. This ensures that tools operate within the correct context and can be properly attributed to the appropriate user session.

## Simple Utility Tools Implementation
Simple utility tools in Crush follow a consistent implementation pattern that focuses on single-purpose operations with minimal complexity. These tools typically perform read operations or simple file manipulations.

```mermaid
classDiagram
class lsTool {
-workingDir string
-permissions permission.Service
+Name() string
+Info() ToolInfo
+Run(ctx context.Context, call ToolCall) (ToolResponse, error)
}
class grepTool {
-workingDir string
+Name() string
+Info() ToolInfo
+Run(ctx context.Context, call ToolCall) (ToolResponse, error)
}
class fileRecord {
-path string
-readTime time.Time
-writeTime time.Time
}
lsTool --> permission.Service : uses
grepTool --> regexCache : uses
lsTool --> fileRecord : updates
grepTool --> fileRecord : updates
```

**Diagram sources**
- [ls.go](file://internal/llm/tools/ls.go#L36-L39)
- [grep.go](file://internal/llm/tools/grep.go#L90-L92)
- [file.go](file://internal/llm/tools/file.go#L8-L13)

**Section sources**
- [ls.go](file://internal/llm/tools/ls.go#L36-L39)

To implement a simple utility tool:
1. Define a struct that holds dependencies (working directory, permission service, etc.)
2. Implement the `Name()` method to return the tool's identifier
3. Implement the `Info()` method with detailed description and parameter schema
4. Implement the `Run()` method with input validation and error handling
5. Use `NewTextResponse()` and `NewTextErrorResponse()` for consistent response formatting
6. Update file access records using `recordFileRead()` and `recordFileWrite()`

The `lsTool` and `grepTool` are examples of simple utility tools that provide directory listing and content searching capabilities. They follow the pattern of validating inputs, performing the core operation, and returning formatted results with appropriate metadata.

## Complex Multi-Step Tools Implementation
Complex tools in Crush handle multi-step operations that require coordination between different systems and careful state management. These tools often combine multiple operations and require sophisticated error handling.

```mermaid
flowchart TD
Start([Edit Operation]) --> ValidateInput["Validate input parameters"]
ValidateInput --> CheckFileState["Check file state and permissions"]
CheckFileState --> CreateBackup["Create file history backup"]
CreateBackup --> ApplyChanges["Apply content changes"]
ApplyChanges --> UpdateFile["Update file on disk"]
UpdateFile --> UpdateHistory["Update file history"]
UpdateHistory --> RunDiagnostics["Run LSP diagnostics"]
RunDiagnostics --> FormatResponse["Format response with diagnostics"]
FormatResponse --> End([Return result])
style Start fill:#f9f,stroke:#333
style End fill:#f9f,stroke:#333
```

**Diagram sources**
- [edit.go](file://internal/llm/tools/edit.go#L145-L191)
- [write.go](file://internal/llm/tools/write.go#L111-L235)

**Section sources**
- [edit.go](file://internal/llm/tools/edit.go#L145-L191)

The `editTool` demonstrates a complex multi-step implementation with the following workflow:
1. Parse and validate input parameters
2. Verify the file exists and has been read recently
3. Check for file modifications since last read
4. Request permission for write operations
5. Create a diff of the changes
6. Update the file on disk
7. Update file history for version tracking
8. Run LSP diagnostics on the modified file
9. Format the response with results and diagnostics

Complex tools like `editTool` and `writeTool` also handle special cases such as file creation, content deletion, and line ending conversion across platforms. They integrate with multiple services including LSP clients for diagnostics, file history for version tracking, and permission services for security.

## Testing Strategies
Effective testing of custom tools in Crush requires a comprehensive strategy that covers unit testing, integration testing, and security testing. The platform provides testing utilities and patterns to ensure tool reliability and security.

```mermaid
flowchart TD
TestSuite([Testing Strategy]) --> UnitTests["Unit Tests"]
TestSuite --> IntegrationTests["Integration Tests"]
TestSuite --> SecurityTests["Security Tests"]
TestSuite --> PerformanceTests["Performance Tests"]
UnitTests --> InputValidation["Input validation cases"]
UnitTests --> ErrorHandling["Error handling scenarios"]
UnitTests --> EdgeCases["Edge cases and boundary conditions"]
IntegrationTests --> PermissionFlow["Permission request flow"]
IntegrationTests --> ContextHandling["Context value handling"]
IntegrationTests --> ServiceIntegration["Integration with LSP, file history"]
SecurityTests --> CommandInjection["Command injection attempts"]
SecurityTests --> PathTraversal["Path traversal attempts"]
SecurityTests --> ResourceLimits["Resource limit enforcement"]
PerformanceTests --> LargeInputs["Large input handling"]
PerformanceTests --> TimeoutBehavior["Timeout behavior"]
PerformanceTests --> MemoryUsage["Memory usage monitoring"]
```

**Diagram sources**
- [grep_test.go](file://internal/llm/tools/grep_test.go#L1-L50)
- [permission_test.go](file://internal/permission/permission_test.go#L1-L50)
- [config_test.go](file://internal/config/load_test.go#L1-L50)

**Section sources**
- [grep_test.go](file://internal/llm/tools/grep_test.go#L1-L50)

Recommended testing strategies include:
1. **Unit testing**: Test individual methods with mocked dependencies
2. **Integration testing**: Test the complete tool workflow with real services
3. **Security testing**: Attempt to bypass security controls and validate protection
4. **Performance testing**: Test with large inputs and measure resource usage
5. **Cross-platform testing**: Verify behavior on different operating systems

The platform's existing tests, such as those in `grep_test.go` and `permission_test.go`, provide examples of how to structure tests for tool functionality and security requirements.

## Packaging and Distribution
Custom tools in Crush are packaged as Go packages within the `internal/llm/tools` directory and integrated into the agent framework through the tool registration process. Distribution occurs as part of the main application build.

```mermaid
graph TD
SourceCode([Source Code]) --> GoPackage["Go Package Structure"]
GoPackage --> ImportPath["Import Path: github.com/charmbracelet/crush/internal/llm/tools"]
ImportPath --> Constructor["Constructor Function (NewToolName)"]
Constructor --> Interface["Implements BaseTool Interface"]
Interface --> Registration["Registered in agent.go"]
Registration --> Build["Included in Application Build"]
Build --> Distribution["Distributed as Part of Crush Binary"]
style SourceCode fill:#f9f,stroke:#333
style Distribution fill:#f9f,stroke:#333
```

**Diagram sources**
- [tools.go](file://internal/llm/tools/tools.go#L1-L86)
- [agent.go](file://internal/llm/agent/agent.go#L92-L236)

**Section sources**
- [tools.go](file://internal/llm/tools/tools.go#L1-L86)

The packaging and distribution process involves:
1. Creating a new Go file in the `internal/llm/tools` directory
2. Defining the tool struct and implementing the `BaseTool` interface
3. Creating a constructor function that returns the tool as a `BaseTool`
4. Adding the constructor call to the tool initialization in `agent.go`
5. Building the complete application which includes all registered tools
6. Distributing the compiled binary to users

Tools are not distributed as separate packages but are integrated into the main application, ensuring version compatibility and simplifying deployment.

## Error Handling and Logging
Robust error handling and logging are critical for custom tools in Crush to ensure reliability and provide useful feedback for debugging. The platform follows consistent patterns for error reporting and diagnostic logging.

```mermaid
flowchart TD
OperationStart([Operation Start]) --> TryExecute["Try to execute operation"]
TryExecute --> Success{"Success?"}
Success --> |Yes| FormatSuccess["Format success response"]
Success --> |No| HandleError["Handle error"]
HandleError --> ClassifyError["Classify error type"]
ClassifyError --> |Validation| ReturnUserError["Return user-friendly error"]
ClassifyError --> |Permission| ReturnPermissionError["Return permission denied"]
ClassifyError --> |System| LogAndReturn["Log error details and return generic error"]
FormatSuccess --> AddMetadata["Add execution metadata"]
AddMetadata --> ReturnSuccess["Return success response"]
ReturnUserError --> ReturnResponse
ReturnPermissionError --> ReturnResponse
ReturnSuccess --> ReturnResponse
LogAndReturn --> ReturnResponse
ReturnResponse([Return response to caller])
style OperationStart fill:#f9f,stroke:#333
style ReturnResponse fill:#f9f,stroke:#333
```

**Diagram sources**
- [tools.go](file://internal/llm/tools/tools.go#L54-L60)
- [tools.go](file://internal/llm/tools/tools.go#L36-L41)
- [bash.go](file://internal/llm/tools/bash.go#L339-L448)

**Section sources**
- [tools.go](file://internal/llm/tools/tools.go#L54-L60)

Key error handling practices include:
1. Using `NewTextErrorResponse()` for user-facing errors with clear messages
2. Using `WithResponseMetadata()` to include diagnostic information in responses
3. Logging system errors with `slog` while returning user-friendly messages
4. Preserving the original error for debugging while returning a generic message
5. Including metadata in responses to help diagnose issues
6. Handling different error types appropriately (validation, permission, system)

The `bashTool` demonstrates comprehensive error handling by capturing command output, exit codes, and interruption status, then formatting this information into a clear response for the user.

## Performance Monitoring
Performance monitoring in Crush tools focuses on execution time, resource usage, and operation efficiency. Tools include built-in metrics and metadata to help identify performance bottlenecks and optimize operations.

```mermaid
classDiagram
class ToolResponse {
+Type toolResponseType
+Content string
+Metadata string
+IsError bool
}
class BashResponseMetadata {
+StartTime int64
+EndTime int64
+Output string
+WorkingDirectory string
}
class WriteResponseMetadata {
+Diff string
+Additions int
+Removals int
}
class LSResponseMetadata {
+NumberOfFiles int
+Truncated bool
}
ToolResponse --> BashResponseMetadata : contains
ToolResponse --> WriteResponseMetadata : contains
ToolResponse --> LSResponseMetadata : contains
```

**Diagram sources**
- [bash.go](file://internal/llm/tools/bash.go#L24-L29)
- [write.go](file://internal/llm/tools/write.go#L39-L43)
- [ls.go](file://internal/llm/tools/ls.go#L32-L35)

**Section sources**
- [bash.go](file://internal/llm/tools/bash.go#L24-L29)

Performance monitoring is implemented through:
1. **Execution timing**: Recording start and end times for operations
2. **Resource tracking**: Monitoring output size, file counts, and memory usage
3. **Efficiency metrics**: Tracking additions, removals, and changes in file operations
4. **Truncation indicators**: Notifying when results are truncated due to limits
5. **Metadata inclusion**: Adding performance data to tool responses

The `bashTool` includes execution timing in its response metadata, while the `writeTool` includes diff statistics. The `lsTool` and `grepTool` include file count and truncation information to help users understand the scope of results.
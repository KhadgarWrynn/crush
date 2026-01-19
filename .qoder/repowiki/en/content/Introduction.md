# Introduction
放大范德萨发生的发顺丰
<cite>
**Referenced Files in This Document**   
- [main.go](file://main.go)
- [README.md](file://README.md)
- [internal/app/app.go](file://internal/app/app.go)
- [internal/config/config.go](file://internal/config/config.go)
- [internal/llm/agent/agent.go](file://internal/llm/agent/agent.go)
- [internal/permission/permission.go](file://internal/permission/permission.go)
- [internal/tui/tui.go](file://internal/tui/tui.go)
- [internal/db/models.go](file://internal/db/models.go)
- [internal/message/message.go](file://internal/message/message.go)
- [internal/session/session.go](file://internal/session/session.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Core Value Proposition](#core-value-proposition)
3. [High-Level Architecture](#high-level-architecture)
4. [Key Components](#key-components)
5. [Integration Capabilities](#integration-capabilities)
6. [User Roles and Use Cases](#user-roles-and-use-cases)
7. [Security Model](#security-model)
8. [Getting Started](#getting-started)

## Core Value Proposition

Crush is a terminal-based AI assistant designed to enhance software development workflows through intelligent integration with Large Language Models (LLMs), Language Server Protocol (LSP) servers, and various development tools. Its primary purpose is to boost developer productivity by enabling AI-powered interactions directly within the terminal environment. Crush allows developers to generate code, refactor existing implementations, automate shell tasks, debug issues, and maintain contextual awareness across sessions—all without leaving their preferred development environment.

The tool supports session-based messaging, allowing users to maintain multiple contexts for different projects or tasks. This enables seamless switching between work contexts while preserving conversation history and project-specific knowledge. Crush integrates with leading AI providers including OpenAI, Anthropic, Google Gemini, AWS Bedrock, and Azure OpenAI, offering flexibility in model selection and deployment strategies.

**Section sources**
- [README.md](file://README.md#L1-L50)

## High-Level Architecture

Crush follows a modular architecture with clearly defined components that communicate through well-defined interfaces. The system is built around a Terminal User Interface (TUI) that serves as the primary interaction point, backed by a robust backend system handling AI interactions, tool execution, and state management.

```mermaid
graph TB
subgraph "User Interface"
TUI[TUI Application]
Commands[Command Palette]
Sessions[Session Management]
end
subgraph "Core Services"
Agents[LLM Agents]
Tools[Tool System]
Permissions[Permission Service]
Database[Local Database]
end
subgraph "External Integrations"
LSP[LSP Servers]
MCP[MCP Servers]
Providers[AI Providers]
end
TUI --> Agents
TUI --> Commands
TUI --> Sessions
Commands --> Agents
Agents --> Tools
Agents --> LSP
Agents --> MCP
Tools --> Permissions
Permissions --> TUI
Agents --> Providers
Database --> Agents
Database --> Sessions
Database --> Tools
style TUI fill:#4B9CD3,stroke:#347AAE
style Agents fill:#4CAF50,stroke:#388E3C
style Permissions fill:#F44336,stroke:#D32F2F
style Database fill:#9C27B0,stroke:#7B1FA2
```

**Diagram sources**
- [main.go](file://main.go#L1-L32)
- [internal/tui/tui.go](file://internal/tui/tui.go#L591-L622)
- [internal/app/app.go](file://internal/app/app.go#L218-L278)

## Key Components

### Coder Agent and Task Agent

Crush implements specialized AI agents designed for different development tasks. The **Coder Agent** is responsible for executing coding tasks, generating code, and making modifications to files. The **Task Agent** focuses on searching for context, finding implementation details, and gathering information without direct file modifications.

These agents are configured in the system with specific capabilities and tool access:

```go
agents := map[string]Agent{
    "coder": {
        ID:           "coder",
        Name:         "Coder",
        Description:  "An agent that helps with executing coding tasks.",
        Model:        SelectedModelTypeLarge,
        ContextPaths: c.Options.ContextPaths,
    },
    "task": {
        ID:           "task",
        Name:         "Task",
        Description:  "An agent that helps with searching for context and finding implementation details.",
        Model:        SelectedModelTypeLarge,
        ContextPaths: c.Options.ContextPaths,
        AllowedTools: []string{
            "glob",
            "grep",
            "ls",
            "sourcegraph",
            "view",
        },
    },
}
```

The Coder Agent can spawn Task Agents when additional context gathering is needed, creating a hierarchical agent system that optimizes task execution.

**Section sources**
- [internal/config/config.go](file://internal/config/config.go#L417-L450)
- [internal/llm/agent/agent.go](file://internal/llm/agent/agent.go#L104-L146)

### Tool System and YOLO Mode

Crush implements a comprehensive tool system that enables AI agents to interact with the development environment. Available tools include:
- **bash**: Execute shell commands
- **edit**: Modify files with changes
- **view**: Read file contents
- **ls**: List directory contents
- **grep**: Search for patterns in files
- **sourcegraph**: Search code across repositories

By default, Crush employs a permission system that prompts users before executing tool calls. However, users can enable **YOLO mode** (You Only Live Once) to skip all permission prompts for faster interactions. This can be toggled via the command palette or by starting Crush with the `--yolo` flag.

```mermaid
flowchart TD
Start([User Request]) --> CheckPermissions["Check Permission Settings"]
CheckPermissions --> |YOLO Mode Enabled| ExecuteTool["Execute Tool Immediately"]
CheckPermissions --> |Normal Mode| ShowPrompt["Show Permission Prompt"]
ShowPrompt --> UserDecision{User Decision}
UserDecision --> |Allow| ExecuteTool
UserDecision --> |Deny| RejectRequest["Reject Tool Execution"]
ExecuteTool --> CompleteTask["Complete Task"]
CompleteTask --> UpdateContext["Update Session Context"]
RejectRequest --> NotifyUser["Notify User"]
style ExecuteTool fill:#4CAF50,stroke:#388E3C
style RejectRequest fill:#F44336,stroke:#D32F2F
```

**Diagram sources**
- [internal/llm/tools](file://internal/llm/tools)
- [internal/permission/permission.go](file://internal/permission/permission.go#L210-L233)

## Integration Capabilities

### LSP Integration

Crush enhances its understanding of codebases by integrating with LSP servers. This allows the AI assistant to leverage semantic code analysis, type information, and cross-reference data when generating responses. LSP servers can be configured in the `crush.json` file:

```json
{
  "lsp": {
    "go": {
      "command": "gopls",
      "env": {
        "GOTOOLCHAIN": "go1.24.5"
      }
    },
    "typescript": {
      "command": "typescript-language-server",
      "args": ["--stdio"]
    }
  }
}
```

### MCP Integration

Model Context Protocol (MCP) servers extend Crush's capabilities through three transport types:
- **stdio**: For command-line servers
- **http**: For HTTP endpoints
- **sse**: For Server-Sent Events

```json
{
  "mcp": {
    "filesystem": {
      "type": "stdio",
      "command": "node",
      "args": ["/path/to/mcp-server.js"]
    },
    "github": {
      "type": "http",
      "url": "https://example.com/mcp/"
    }
  }
}
```

### AI Provider Integration

Crush supports multiple AI providers through standardized interfaces:

```mermaid
classDiagram
class Provider {
<<interface>>
+TestConnection(resolver) error
+GetModelByType(type) Model
}
class OpenAIProvider {
-baseURL : string
-apiKey : string
+TestConnection(resolver) error
}
class AnthropicProvider {
-baseURL : string
-apiKey : string
+TestConnection(resolver) error
}
class GeminiProvider {
-baseURL : string
-apiKey : string
+TestConnection(resolver) error
}
Provider <|-- OpenAIProvider
Provider <|-- AnthropicProvider
Provider <|-- GeminiProvider
class Agent {
-provider : Provider
-model : Model
+Run(ctx, sessionID, content) <-chan AgentEvent
}
Agent --> Provider : "uses"
```

**Diagram sources**
- [internal/llm/provider/provider.go](file://internal/llm/provider/provider.go#L159-L207)
- [internal/config/config.go](file://internal/config/config.go#L68-L83)

## User Roles and Use Cases

### Target Users

Crush serves multiple user roles in the software development ecosystem:

- **Developers**: Primary users who leverage AI assistance for coding tasks
- **DevOps Engineers**: Use Crush for infrastructure automation and shell scripting
- **AI Integrators**: Configure and extend Crush with custom providers and tools

### Common Use Cases

#### Code Generation and Refactoring
Developers can request code generation for specific functionality or ask for refactoring of existing code. The Coder Agent analyzes the codebase context and generates appropriate implementations.

#### Shell Automation
Crush can automate repetitive shell tasks by generating and executing appropriate commands, reducing manual effort and potential errors.

#### Debugging Support
By combining LSP context with AI analysis, Crush can help identify bugs, suggest fixes, and explain complex code behavior.

#### Contextual Research
The Task Agent can search through codebases, documentation, and external resources to gather relevant information for implementation decisions.

**Section sources**
- [README.md](file://README.md#L51-L100)

## Security Model

Crush implements a comprehensive security model centered around permission management and secure tool execution:

### Permission System

The permission service controls access to potentially dangerous operations:

```go
type Service interface {
    GrantPersistent(permission PermissionRequest)
    Grant(permission PermissionRequest)
    Deny(permission PermissionRequest)
    Request(opts CreatePermissionRequest) bool
    AutoApproveSession(sessionID string)
    SetSkipRequests(skip bool)
    SkipRequests() bool
}
```

Permissions can be granted at different levels:
- **Single use**: One-time approval for a specific action
- **Session persistent**: Approval for all similar actions in the current session
- **Configuration-based**: Pre-approved tools in `crush.json`

### Secure Execution Environment

All tool executions are monitored and logged. The system validates file paths and ensures operations stay within the project directory. Environment variable expansion is handled securely using `$(echo $VAR)` syntax.

```mermaid
sequenceDiagram
participant User
participant Agent
participant Tool
participant Permission
User->>Agent : Request code modification
Agent->>Permission : Request permission for 'edit' tool
Permission->>User : Display permission prompt
User->>Permission : Approve request
Permission->>Agent : Grant permission
Agent->>Tool : Execute edit operation
Tool->>Agent : Return result
Agent->>User : Show changes
```

**Diagram sources**
- [internal/permission/permission.go](file://internal/permission/permission.go#L0-L54)
- [internal/permission/permission_test.go](file://internal/permission/permission_test.go#L0-L60)

## Getting Started

To begin using Crush, follow these steps:

1. **Installation**: Install via package manager or download binaries
2. **API Key Setup**: Obtain API keys from preferred providers (OpenAI, Anthropic, etc.)
3. **Configuration**: Create `crush.json` for custom settings
4. **Launch**: Start Crush in your project directory

The tool runs with sensible defaults and requires no configuration to begin. Configuration files are loaded in the following priority:
1. `.crush.json` (project-specific)
2. `crush.json` (project-specific)
3. `$HOME/.config/crush/crush.json` (global)

For immediate use, simply run `crush` and enter your API key when prompted. The application will guide you through initial setup and configuration.

**Section sources**
- [README.md](file://README.md#L101-L150)
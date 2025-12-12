# Run Command

<cite>
**Referenced Files in This Document**   
- [internal/cmd/run.go](file://internal/cmd/run.go)
- [internal/app/app.go](file://internal/app/app.go)
- [internal/llm/agent/agent.go](file://internal/llm/agent/agent.go)
- [internal/llm/provider/provider.go](file://internal/llm/provider/provider.go)
- [internal/permission/permission.go](file://internal/permission/permission.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Command Syntax and Parameters](#command-syntax-and-parameters)
3. [Execution Flow](#execution-flow)
4. [Integration with Core Components](#integration-with-core-components)
5. [Permission System in Non-Interactive Mode](#permission-system-in-non-interactive-mode)
6. [Error Handling and Exit Codes](#error-handling-and-exit-codes)
7. [Usage Examples](#usage-examples)
8. [Conclusion](#conclusion)

## Introduction
The `crush run` command enables non-interactive execution of AI-powered tasks via the command line interface (CLI). It allows users to submit prompts directly for code generation, debugging, refactoring, and other development tasks without entering an interactive session. This document details the command's syntax, internal architecture, integration points, and operational behavior.

**Section sources**
- [internal/cmd/run.go](file://internal/cmd/run.go#L1-L58)

## Command Syntax and Parameters
The `crush run` command follows the syntax: `crush run [prompt] [flags]`. The prompt can be provided as command-line arguments or piped from standard input (stdin).

### Required and Optional Parameters
- **prompt**: The primary input text to be processed by the AI agent. This is required and can be passed as arguments or via stdin.
- **--quiet, -q**: A boolean flag that suppresses the spinner animation during processing. Default is `false`.

The command supports the following execution patterns:
```bash
# Direct prompt
crush run "Explain the use of context in Go"

# Piped input
echo "What is this code doing?" | crush run

# Quiet mode
crush run -q "Generate a README for this project"
```

**Section sources**
- [internal/cmd/run.go](file://internal/cmd/run.go#L1-L58)

## Execution Flow
The execution flow of `crush run` begins with the Cobra command definition and proceeds through application initialization, session creation, and agent processing.

```mermaid
sequenceDiagram
participant User as "User"
participant RunCmd as "runCmd"
participant App as "App"
participant Session as "Session Service"
participant Agent as "Coder Agent"
participant Provider as "LLM Provider"
User->>RunCmd : Execute 'crush run [prompt]'
RunCmd->>App : setupApp()
App->>App : Initialize services (Sessions, Messages, Permissions)
App->>App : InitCoderAgent()
RunCmd->>App : RunNonInteractive(prompt, quiet)
App->>Session : Create session with title
App->>Permissions : AutoApproveSession(sessionID)
App->>Agent : Run(sessionID, prompt)
Agent->>Provider : StreamResponse(messages, tools)
Provider-->>Agent : Stream events (content, tool use, etc.)
Agent->>App : Publish AgentEvent
App->>User : Print response incrementally
App-->>RunCmd : Return success or error
RunCmd-->>User : Exit with code
```

**Diagram sources**
- [internal/cmd/run.go](file://internal/cmd/run.go#L1-L58)
- [internal/app/app.go](file://internal/app/app.go#L1-L347)
- [internal/llm/agent/agent.go](file://internal/llm/agent/agent.go#L1-L1028)

**Section sources**
- [internal/app/app.go](file://internal/app/app.go#L1-L347)

## Integration with Core Components
The `crush run` command integrates with several internal packages to deliver its functionality.

### App Initialization
The `setupApp()` function initializes the `App` struct, which orchestrates core services:
- **Sessions**: Manages conversation sessions via `session.Service`.
- **Messages**: Handles message persistence and retrieval via `message.Service`.
- **History**: Tracks file changes and edits.
- **Permissions**: Controls tool execution permissions.
- **CoderAgent**: Executes AI-driven tasks using LLMs.

The `App.RunNonInteractive()` method coordinates the non-interactive workflow, including spinner management and session lifecycle.

### LLM Provider Selection
The `internal/llm/provider` package selects the appropriate Large Language Model (LLM) provider based on configuration. The `NewProvider()` function instantiates a provider client (e.g., OpenAI, Anthropic) using resolved API keys and model settings from `config.Config`.

### Agent Execution
The `Coder` agent, implemented in `internal/llm/agent`, processes the prompt using a streaming response mechanism. It handles:
- Tool use (e.g., file editing, shell commands)
- Reasoning steps
- Content generation
- Error recovery

```mermaid
classDiagram
class App {
+Sessions Service
+Messages Service
+Permissions Service
+CoderAgent Service
+RunNonInteractive(ctx, prompt, quiet) error
}
class Agent {
<<interface>>
+Run(ctx, sessionID, content) (<-chan AgentEvent, error)
+Cancel(sessionID)
+IsBusy() bool
}
class Provider {
<<interface>>
+StreamResponse(ctx, messages, tools) <-chan ProviderEvent
+SendMessages(ctx, messages, tools) (*ProviderResponse, error)
}
class PermissionService {
+Request(opts CreatePermissionRequest) bool
+AutoApproveSession(sessionID)
+Grant/Deny(permission)
}
App --> Agent : "uses"
Agent --> Provider : "delegates"
Agent --> PermissionService : "checks"
App --> PermissionService : "AutoApproveSession"
```

**Diagram sources**
- [internal/app/app.go](file://internal/app/app.go#L1-L347)
- [internal/llm/agent/agent.go](file://internal/llm/agent/agent.go#L1-L1028)
- [internal/llm/provider/provider.go](file://internal/llm/provider/provider.go#L1-L209)
- [internal/permission/permission.go](file://internal/permission/permission.go#L1-L235)

**Section sources**
- [internal/llm/agent/agent.go](file://internal/llm/agent/agent.go#L1-L1028)
- [internal/llm/provider/provider.go](file://internal/llm/provider/provider.go#L1-L209)

## Permission System in Non-Interactive Mode
In non-interactive mode, the permission system automatically approves all tool execution requests for the current session. This is achieved via `app.Permissions.AutoApproveSession(sess.ID)` in `App.RunNonInteractive()`.

The `permission.Service` checks for:
- Session-level auto-approval
- Tool allowlists (configured via `allowedTools`)
- Persistent permissions

This ensures seamless execution without blocking on user input, while still respecting security policies defined in configuration.

```mermaid
flowchart TD
A["Start: Tool Execution Request"] --> B{Is SkipRequests Enabled?}
B --> |Yes| C[Auto-Grant]
B --> |No| D{Is Tool in Allowlist?}
D --> |Yes| C
D --> |No| E{Is Session Auto-Approved?}
E --> |Yes| C
E --> |No| F{Has Persistent Permission?}
F --> |Yes| C
F --> |No| G[Block and Request Approval]
C --> H[Execute Tool]
```

**Diagram sources**
- [internal/permission/permission.go](file://internal/permission/permission.go#L1-L235)
- [internal/app/app.go](file://internal/app/app.go#L1-L347)

**Section sources**
- [internal/permission/permission.go](file://internal/permission/permission.go#L1-L235)

## Error Handling and Exit Codes
The `crush run` command uses standardized exit codes to indicate execution status:
- **0**: Success — Prompt processed and response generated.
- **1**: Execution error — Runtime failure (e.g., LLM provider error, tool execution failure).
- **2**: Validation failure — Invalid input (e.g., no prompt provided, unconfigured provider).

### Common Error Conditions
- **Invalid Model**: If the configured model is not found in `config.Models`, `NewAgent()` returns an error.
- **Rate Limiting**: LLM providers may return rate limit errors, propagated through `ProviderEvent.Error`.
- **Session Persistence Issues**: Database errors during session creation or message saving result in execution failure.
- **Permission Denied**: If auto-approval is disabled and no allowlist entry exists, tool execution is blocked.

Error messages are logged using `slog` and returned to the user via CLI output.

**Section sources**
- [internal/cmd/run.go](file://internal/cmd/run.go#L1-L58)
- [internal/app/app.go](file://internal/app/app.go#L1-L347)
- [internal/llm/agent/agent.go](file://internal/llm/agent/agent.go#L1-L1028)

## Usage Examples
### Code Generation
```bash
crush run "Generate a Go function to reverse a string"
```

### Debugging Assistance
```bash
echo "Why is this HTTP server not responding?" | crush run
```

### Automated Refactoring
```bash
crush run "Refactor this code to use context for cancellation"
```

### Quiet Mode Execution
```bash
crush run -q "Summarize the changes in this pull request"
```

These examples demonstrate the versatility of `crush run` for integrating AI capabilities into automated workflows and scripting environments.

**Section sources**
- [internal/cmd/run.go](file://internal/cmd/run.go#L1-L58)

## Conclusion
The `crush run` command provides a robust, non-interactive interface for executing AI-driven development tasks. It integrates seamlessly with the application's core services, including session management, LLM providers, tool execution, and permission controls. By leveraging streaming responses and automatic permission handling, it enables efficient, scriptable interactions suitable for automation, CI/CD pipelines, and developer tooling.
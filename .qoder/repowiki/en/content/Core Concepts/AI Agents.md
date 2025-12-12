# AI Agents

<cite>
**Referenced Files in This Document**   
- [agent.go](file://internal/llm/agent/agent.go)
- [coder.go](file://internal/llm/prompt/coder.go)
- [task.go](file://internal/llm/prompt/task.go)
- [agent-tool.go](file://internal/llm/agent/agent-tool.go)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go)
- [config.go](file://internal/config/config.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Agent Architecture](#agent-architecture)
3. [Core Agent Types](#core-agent-types)
4. [Agent Interface and Implementation](#agent-interface-and-implementation)
5. [State Management and Context Preparation](#state-management-and-context-preparation)
6. [Coder Agent](#coder-agent)
7. [Task Agent](#task-agent)
8. [Agent Selection Logic](#agent-selection-logic)
9. [Agent-Message Interaction](#agent-message-interaction)
10. [Agent-to-Agent Communication](#agent-to-agent-communication)
11. [Custom Agent Configuration](#custom-agent-configuration)
12. [Common Issues](#common-issues)
13. [Performance Optimization](#performance-optimization)

## Introduction
The Crush AI Agent system consists of specialized AI personas designed to handle different types of user requests through distinct capabilities, prompt templates, and tool sets. The system implements a sophisticated agent framework that enables specialized processing for coding tasks and planning/decomposition operations. This document provides comprehensive documentation of the agent architecture, implementation details, and operational patterns within the Crush system.

## Agent Architecture

```mermaid
graph TD
A[User Request] --> B[Agent Selection]
B --> C[Coder Agent]
B --> D[Task Agent]
C --> E[File Operations]
C --> F[Code Generation]
C --> G[Code Editing]
D --> H[Planning]
D --> I[Decomposition]
D --> J[Search Tools]
C --> K[Agent-to-Agent Communication]
D --> K
K --> C
K --> D
L[Configuration] --> B
L --> C
L --> D
M[State Management] --> C
M --> D
```

**Diagram sources**
- [agent.go](file://internal/llm/agent/agent.go#L67-L236)
- [config.go](file://internal/config/config.go#L211-L236)

## Core Agent Types

The Crush system implements two primary agent types, each specialized for different categories of tasks:

### Coder Agent
The Coder Agent specializes in code generation, editing, and file operations. It has access to a comprehensive set of tools for modifying code, executing commands, and interacting with the file system.

### Task Agent
The Task Agent focuses on planning, decomposition, and information retrieval. It is optimized for searching, analyzing, and summarizing information without direct file modification capabilities.

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L88-L91)
- [config.go](file://internal/config/config.go#L418-L447)

## Agent Interface and Implementation

```mermaid
classDiagram
class Service {
<<interface>>
+Run(ctx, sessionID, content, attachments) <-chan AgentEvent
+Cancel(sessionID)
+IsSessionBusy(sessionID) bool
+IsBusy() bool
+Summarize(ctx, sessionID) error
+UpdateModel() error
+QueuedPrompts(sessionID) int
+ClearQueue(sessionID)
}
class agent {
-Broker *pubsub.Broker[AgentEvent]
-agentCfg config.Agent
-provider provider.Provider
-providerID string
-messages message.Service
-sessions session.Service
-titleProvider provider.Provider
-summarizeProvider provider.Provider
-activeRequests *csync.Map[string, context.CancelFunc]
-tools *csync.LazySlice[tools.BaseTool]
-promptQueue *csync.Map[string, []string]
+Model() catwalk.Model
+Run(ctx, sessionID, content, attachments) <-chan AgentEvent
+Cancel(sessionID)
+IsSessionBusy(sessionID) bool
+IsBusy() bool
+Summarize(ctx, sessionID) error
+QueuedPrompts(sessionID) int
+ClearQueue(sessionID)
}
Service <|-- agent
```

**Diagram sources**
- [agent.go](file://internal/llm/agent/agent.go#L53-L65)
- [agent.go](file://internal/llm/agent/agent.go#L67-L86)

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L53-L236)

## State Management and Context Preparation

The agent system implements comprehensive state management through several mechanisms:

- Session-based state tracking using session IDs
- Active request management with cancellation capabilities
- Prompt queuing for handling concurrent requests
- Context preparation with environment information
- Working directory tracking and permission management

The system maintains state through the `activeRequests` map that tracks ongoing operations and the `promptQueue` that manages pending requests when a session is busy.

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L83-L85)
- [agent.go](file://internal/llm/agent/agent.go#L233-L235)

## Coder Agent

The Coder Agent is specialized for code generation and editing tasks, with access to file operations and development tools.

### Capabilities
- Code generation and modification
- File creation, reading, and deletion
- Command execution in the shell environment
- Codebase searching and navigation
- Integration with language servers (LSP)

### Tool Access
The Coder Agent has access to the following tools:
- Bash execution
- File editing and writing
- Directory listing and navigation
- Code searching (grep, glob)
- Source code viewing
- Downloading external content
- Diagnostics via LSP

```mermaid
flowchart TD
A[User Request] --> B{Request Type}
B --> |Code Modification| C[Use Edit Tools]
B --> |Command Execution| D[Use Bash Tool]
B --> |File Search| E[Use Search Tools]
C --> F[Apply Changes]
D --> G[Execute Command]
E --> H[Return Results]
F --> I[Verify Changes]
G --> J[Return Output]
H --> K[Process Information]
I --> L[Complete Task]
J --> L
K --> L
```

**Diagram sources**
- [agent.go](file://internal/llm/agent/agent.go#L176-L209)
- [config.go](file://internal/config/config.go#L420-L427)

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L106-L117)
- [coder.go](file://internal/llm/prompt/coder.go#L17-L39)

## Task Agent

The Task Agent specializes in planning, decomposition, and information retrieval tasks.

### Capabilities
- Task planning and decomposition
- Information retrieval and search
- Context analysis and summarization
- Agent coordination and delegation

### Tool Access
The Task Agent has access to a limited set of tools focused on information retrieval:
- File searching (glob, grep, ls)
- File viewing
- Sourcegraph integration
- Agent tool for delegation

The Task Agent is specifically restricted from tools that modify the codebase, ensuring it remains focused on planning and analysis rather than implementation.

```mermaid
flowchart TD
A[Complex Task] --> B[Decompose Task]
B --> C{Subtask Type}
C --> |Information Retrieval| D[Use Search Tools]
C --> |Analysis Required| E[Delegate to Coder Agent]
C --> |Planning Needed| F[Create Execution Plan]
D --> G[Process Results]
E --> H[Receive Results]
F --> I[Organize Steps]
G --> J[Synthesize Information]
H --> J
I --> J
J --> K[Complete Task]
```

**Diagram sources**
- [agent.go](file://internal/llm/agent/agent.go#L176-L209)
- [task.go](file://internal/llm/prompt/task.go#L6-L14)

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L107-L117)
- [task.go](file://internal/llm/prompt/task.go#L6-L14)
- [config.go](file://internal/config/config.go#L428-L444)

## Agent Selection Logic

The agent system implements intelligent selection logic based on user input and conversation context.

### Selection Criteria
- Request type and complexity
- Required capabilities (code modification vs. planning)
- Conversation history and context
- Available tools and permissions
- Performance considerations

### Dynamic Selection Process
The system evaluates each request against the capabilities of available agents and selects the most appropriate agent based on the task requirements. The Coder Agent is typically selected for implementation tasks, while the Task Agent is chosen for planning and information retrieval.

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L103-L117)
- [config.go](file://internal/config/config.go#L418-L447)

## Agent-Message Interaction

```mermaid
sequenceDiagram
participant User
participant Agent
participant Provider
participant Tools
User->>Agent : SendMessage(content)
Agent->>Agent : CheckSessionBusy()
Agent->>Agent : CreateContext()
Agent->>Provider : StreamResponse()
Provider->>Agent : ThinkingDelta
Agent->>User : ShowThinking()
Provider->>Agent : ContentDelta
Agent->>User : ShowContent()
Provider->>Agent : ToolUseStart
Agent->>Tools : ExecuteTool()
Tools->>Agent : ToolResult
Agent->>Provider : SendToolResult()
Provider->>Agent : Complete
Agent->>User : FinalResponse
```

**Diagram sources**
- [agent.go](file://internal/llm/agent/agent.go#L341-L380)
- [agent.go](file://internal/llm/agent/agent.go#L503-L555)

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L341-L380)
- [agent.go](file://internal/llm/agent/agent.go#L503-L555)

## Agent-to-Agent Communication

The system supports sophisticated agent-to-agent communication patterns and handoff mechanisms.

### Communication Patterns
- Delegation from Task Agent to Coder Agent
- Results reporting from Coder Agent to Task Agent
- Collaborative problem solving
- Capability-based task routing

### Handoff Mechanism
The Task Agent can delegate implementation tasks to the Coder Agent through the agent tool, creating a hierarchical processing model where planning and implementation are separated but coordinated.

```mermaid
sequenceDiagram
participant TaskAgent
participant CoderAgent
participant User
User->>TaskAgent : ComplexRequest()
TaskAgent->>TaskAgent : AnalyzeRequest()
TaskAgent->>TaskAgent : DecomposeTask()
TaskAgent->>CoderAgent : DelegateImplementation()
CoderAgent->>CoderAgent : ExecuteTask()
CoderAgent->>CoderAgent : VerifyResults()
CoderAgent->>TaskAgent : ReturnResults()
TaskAgent->>TaskAgent : SynthesizeResponse()
TaskAgent->>User : CompleteResponse()
```

**Diagram sources**
- [agent-tool.go](file://internal/llm/agent/agent-tool.go#L44-L93)
- [agent.go](file://internal/llm/agent/agent.go#L116-L117)

**Section sources**
- [agent-tool.go](file://internal/llm/agent/agent-tool.go#L44-L93)
- [agent.go](file://internal/llm/agent/agent.go#L116-L117)

## Custom Agent Configuration

The system supports custom agent configuration through the configuration file, allowing for extension and specialization.

### Configuration Options
- Model selection (large/small)
- Allowed tools specification
- MCP (Model Context Protocol) access
- LSP (Language Server Protocol) access
- Context paths for project-specific information
- Permission settings

### Extension Points
- Custom prompt templates
- Additional tool integrations
- Specialized agent types
- Custom workflow patterns

**Section sources**
- [config.go](file://internal/config/config.go#L211-L236)
- [config.go](file://internal/config/config.go#L418-L447)

## Common Issues

### Agent Confusion
Agent confusion can occur when requests are ambiguous or when context is insufficient. This can be mitigated by:
- Providing clear, specific requests
- Ensuring adequate context is available
- Using explicit agent selection when needed

### Prompt Leakage
Prompt leakage can occur when sensitive information is inadvertently included in prompts. Prevention strategies include:
- Input sanitization
- Context filtering
- Permission controls

### Tool Misuse
Tool misuse can happen when agents use inappropriate tools for a task. This is prevented by:
- Proper agent selection
- Tool access restrictions
- Permission prompts for sensitive operations

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L210-L221)
- [config.go](file://internal/config/config.go#L220-L223)

## Performance Optimization

### Latency Reduction
- Proper agent routing to minimize processing time
- Efficient tool selection and usage
- Parallel execution of independent operations
- Caching of frequent operations

### Token Usage Minimization
- Selecting the appropriate agent for the task
- Using the Task Agent for information retrieval to reduce context
- Efficient prompt construction
- Proper use of summarization features

### Best Practices
- Use the Task Agent for search and planning tasks
- Use the Coder Agent for implementation tasks
- Avoid unnecessary tool calls
- Leverage agent-to-agent delegation for complex tasks
- Monitor and optimize agent selection patterns

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L278-L284)
- [agent.go](file://internal/llm/agent/agent.go#L347-L354)
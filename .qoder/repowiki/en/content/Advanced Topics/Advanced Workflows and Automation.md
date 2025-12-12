# Advanced Workflows and Automation

<cite>
**Referenced Files in This Document**   
- [main.go](file://main.go)
- [agent.go](file://internal/llm/agent/agent.go)
- [bash.go](file://internal/llm/tools/bash.go)
- [edit.go](file://internal/llm/tools/edit.go)
- [multiedit.go](file://internal/llm/tools/multiedit.go)
- [file.go](file://internal/llm/tools/file.go)
- [session.go](file://internal/session/session.go)
- [config.go](file://internal/config/config.go)
- [coder.go](file://internal/llm/prompt/coder.go)
- [task.go](file://internal/llm/prompt/task.go)
- [provider.go](file://internal/llm/provider/provider.go)
- [message.go](file://internal/message/message.go)
- [Taskfile.yaml](file://Taskfile.yaml)
- [README.md](file://README.md)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Multi-Agent Collaboration](#multi-agent-collaboration)
3. [Tool Chaining and Domain Integration](#tool-chaining-and-domain-integration)
4. [Session-Based Automation](#session-based-automation)
5. [CI/CD Pipeline Integration](#cicd-pipeline-integration)
6. [Non-Interactive Scripting](#non-interactive-scripting)
7. [State Management and Checkpointing](#state-management-and-checkpointing)
8. [Performance Optimization](#performance-optimization)
9. [Conclusion](#conclusion)

## Introduction
Crush enables advanced automation workflows through its agent-based architecture, persistent sessions, and rich tool ecosystem. This document details how to orchestrate complex software development tasks using Crush's capabilities for multi-agent collaboration, cross-domain tool execution, and long-running workflows. The system maintains context across interactions and supports integration into CI/CD pipelines for automated code reviews, testing, and deployment.

**Section sources**
- [README.md](file://README.md#L1-L496)

## Multi-Agent Collaboration
Crush implements a multi-agent system where specialized agents collaborate to accomplish complex tasks. The primary agents are the Coder agent and Task agent, each with distinct capabilities and responsibilities.

The Coder agent handles comprehensive coding tasks and has access to all tools, while the Task agent is specialized for information retrieval and context gathering with restricted tool access. These agents can invoke each other through agent tooling, enabling sophisticated collaboration patterns.

```mermaid
classDiagram
class Agent {
+Run(ctx, sessionID, content)
+Cancel(sessionID)
+IsSessionBusy(sessionID)
}
class CoderAgent {
+Model : Large
+AllowedTools : All
+ContextPaths : Configured
}
class TaskAgent {
+Model : Large
+AllowedTools : Search/View only
+ContextPaths : Configured
}
class AgentTool {
+Run(ctx, call)
+Name()
}
Agent <|-- CoderAgent
Agent <|-- TaskAgent
CoderAgent --> AgentTool : "contains"
TaskAgent --> AgentTool : "invoked by"
AgentTool --> TaskAgent : "delegates to"
```

**Diagram sources**
- [agent.go](file://internal/llm/agent/agent.go#L67-L237)
- [config.go](file://internal/config/config.go#L211-L236)

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L103-L117)
- [config.go](file://internal/config/config.go#L418-L447)

## Tool Chaining and Domain Integration
Crush provides a comprehensive set of tools that span multiple domains including file operations, shell commands, and web access. These tools can be chained together to create complex workflows with proper error handling and rollback mechanisms.

The tool ecosystem includes:
- **File operations**: edit, multiedit, view, ls, glob, grep
- **Shell commands**: bash with persistent shell session
- **Web access**: fetch, download, sourcegraph
- **Specialized tools**: diagnostics, write, file operations

```mermaid
flowchart TD
Start([User Request]) --> AnalyzeTask["Analyze task requirements"]
AnalyzeTask --> IdentifyTools["Identify required tools"]
subgraph ToolExecution
IdentifyTools --> FileOps["File operations: edit, view, ls"]
IdentifyTools --> ShellCmds["Shell commands: bash"]
IdentifyTools --> WebAccess["Web access: fetch, download"]
FileOps --> CheckPermissions["Check permissions"]
ShellCmds --> CheckPermissions
WebAccess --> CheckPermissions
CheckPermissions --> Execute["Execute tool"]
Execute --> Success{"Success?"}
Success --> |Yes| ProcessOutput["Process output"]
Success --> |No| HandleError["Handle error"]
HandleError --> Rollback["Execute rollback if needed"]
Rollback --> Retry{"Retry possible?"}
Retry --> |Yes| Execute
Retry --> |No| ReturnError["Return error to user"]
end
ProcessOutput --> ChainNext["Chain to next tool if needed"]
ChainNext --> Complete["Complete workflow"]
Complete --> End([Return results])
```

**Diagram sources**
- [bash.go](file://internal/llm/tools/bash.go#L307-L315)
- [edit.go](file://internal/llm/tools/edit.go#L107-L113)
- [multiedit.go](file://internal/llm/tools/multiedit.go#L98-L104)

**Section sources**
- [bash.go](file://internal/llm/tools/bash.go#L117-L273)
- [edit.go](file://internal/llm/tools/edit.go#L48-L105)
- [multiedit.go](file://internal/llm/tools/multiedit.go#L52-L96)

## Session-Based Automation
Crush maintains state across multiple interactions through its session-based architecture. Each session preserves context, file history, and conversation state, enabling long-running workflows that span multiple code changes and interactions.

Sessions are stored in a database with metadata including title, token usage, cost tracking, and message history. The system automatically tracks file reads and writes, maintaining a history of changes within each session.

```mermaid
classDiagram
class Session {
+ID : string
+ParentSessionID : string
+Title : string
+MessageCount : int64
+PromptTokens : int64
+CompletionTokens : int64
+Cost : float64
+CreatedAt : int64
+UpdatedAt : int64
+SummaryMessageID : string
}
class Message {
+ID : string
+SessionID : string
+Role : string
+Parts : string
+Model : string
+Provider : string
+CreatedAt : int64
+UpdatedAt : int64
+FinishedAt : int64
}
class File {
+ID : string
+SessionID : string
+Path : string
+Content : string
+Version : int64
+CreatedAt : int64
+UpdatedAt : int64
}
Session "1" --> "0..*" Message : contains
Session "1" --> "0..*" File : contains
Message "1" --> "0..*" ToolCall : includes
Message "1" --> "0..*" ToolResult : includes
```

**Diagram sources**
- [session.go](file://internal/session/session.go#L12-L23)
- [models.go](file://internal/db/models.go#L11-L44)
- [message.go](file://internal/message/message.go#L21-L30)

**Section sources**
- [session.go](file://internal/session/session.go#L25-L34)
- [message.go](file://internal/message/message.go#L22-L30)

## CI/CD Pipeline Integration
Crush can be integrated into CI/CD pipelines using Taskfile.yaml for automated code reviews, testing, and deployment. The Taskfile.yaml configuration enables running Crush in non-interactive mode as part of automated workflows.

The integration supports automated linting, testing, building, and profiling tasks. Crush can analyze code changes, run tests, and generate reports as part of the CI/CD process.

```mermaid
sequenceDiagram
participant CI as CI/CD System
participant Crush as Crush CLI
participant Git as Git Repository
participant Linter as Linter
participant Tester as Tester
CI->>Crush : Run in non-interactive mode
Crush->>Git : Clone repository
Crush->>Crush : Initialize session
Crush->>Git : Analyze code changes
Crush->>Linter : Run lint checks
Linter-->>Crush : Return results
Crush->>Tester : Execute tests
Tester-->>Crush : Return test results
Crush->>Crush : Generate report
Crush-->>CI : Return analysis and results
CI->>CI : Make pipeline decision
```

**Diagram sources**
- [Taskfile.yaml](file://Taskfile.yaml#L1-L82)
- [main.go](file://main.go#L16-L30)

**Section sources**
- [Taskfile.yaml](file://Taskfile.yaml#L1-L82)
- [README.md](file://README.md#L449-L458)

## Non-Interactive Scripting
Crush supports non-interactive mode for scripting repetitive development tasks using JSON input and output. This enables automation of common workflows without user intervention.

The system can process JSON input specifying tasks and return structured JSON output with results, making it suitable for integration with other tools and scripts.

```mermaid
flowchart LR
Script[Automation Script] --> Input["JSON Input\n{task: 'refactor',\n files: ['main.go'],\n pattern: 'old_func'}"]
Input --> Crush[Crush CLI\n--non-interactive]
Crush --> Process[Process Request]
Process --> Tools[Execute Tools]
Tools --> Output["JSON Output\n{status: 'success',\n changes: [{file: 'main.go',\n diff: '...'}]}"]
Output --> Script
```

**Diagram sources**
- [main.go](file://main.go#L16-L30)
- [agent.go](file://internal/llm/agent/agent.go#L342-L491)

**Section sources**
- [main.go](file://main.go#L16-L30)
- [agent.go](file://internal/llm/agent/agent.go#L342-L491)

## State Management and Checkpointing
Crush addresses state management challenges in long-running workflows through database persistence, file history tracking, and session state management. The system implements checkpointing and recovery mechanisms to handle interruptions and ensure workflow continuity.

File operations are tracked with read and write timestamps, preventing conflicts when files are modified externally. The system checks file modification times against last read times to ensure consistency.

```mermaid
flowchart TD
Start --> Initialize["Initialize session state"]
subgraph Execution
Initialize --> ExecuteTask["Execute task step"]
ExecuteTask --> Checkpoint["Create checkpoint"]
Checkpoint --> Monitor["Monitor for interruptions"]
Monitor --> Interruption{"Interruption?\n(Crash, Cancel)"}
Interruption --> |Yes| Recover["Recover from checkpoint"]
Recover --> Resume["Resume workflow"]
Resume --> ExecuteTask
Interruption --> |No| Continue["Continue execution"]
Continue --> NextStep{"More steps?"}
end
NextStep --> |Yes| ExecuteTask
NextStep --> |No| Complete["Complete workflow"]
Complete --> Cleanup["Cleanup and save state"]
Cleanup --> End
style Recover fill:#f9f,stroke:#333
style Resume fill:#f9f,stroke:#333
```

**Diagram sources**
- [file.go](file://internal/llm/tools/file.go#L8-L53)
- [edit.go](file://internal/llm/tools/edit.go#L285-L296)
- [session.go](file://internal/session/session.go#L25-L34)

**Section sources**
- [file.go](file://internal/llm/tools/file.go#L8-L53)
- [edit.go](file://internal/llm/tools/edit.go#L285-L296)

## Performance Optimization
Crush implements several performance optimization techniques for batch processing large numbers of files or repositories. These include lazy loading of tools, efficient database queries, and optimized file system operations.

The system uses concurrent processing where possible and minimizes redundant operations through caching and state tracking.

```mermaid
graph TD
A[Performance Optimization] --> B[Lazy Loading]
A --> C[Concurrent Processing]
A --> D[Efficient Queries]
A --> E[State Tracking]
B --> B1["Tools loaded only when needed"]
B --> B2["Configuration loaded on demand"]
C --> C1["Parallel tool execution"]
C --> C2["Concurrent file operations"]
D --> D1["Indexed database queries"]
D --> D2["Batched operations"]
E --> E1["File read/write tracking"]
E --> E2["Session state caching"]
classDef highlight fill:#e6f3ff,stroke:#333;
class B,C,D,E highlight;
```

**Diagram sources**
- [agent.go](file://internal/llm/agent/agent.go#L223-L236)
- [csync](file://internal/csync)
- [db](file://internal/db)

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L223-L236)
- [csync](file://internal/csync)
- [db](file://internal/db)

## Conclusion
Crush provides a comprehensive platform for advanced workflows and automation in software development. Its multi-agent architecture enables sophisticated collaboration between specialized agents, while its rich tool ecosystem supports chaining operations across domains. The session-based design maintains context across interactions, and the system can be integrated into CI/CD pipelines for automated code reviews, testing, and deployment. With support for non-interactive scripting, robust state management, and performance optimizations, Crush is well-suited for automating complex development tasks at scale.
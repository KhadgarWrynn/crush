# Task Agent

<cite>
**Referenced Files in This Document**   
- [agent.go](file://internal/llm/agent/agent.go)
- [task.go](file://internal/llm/prompt/task.go)
- [agent-tool.go](file://internal/llm/agent/agent-tool.go)
- [config.go](file://internal/config/config.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Architecture Overview](#architecture-overview)
3. [Core Functionality](#core-functionality)
4. [Task Planning and Reasoning](#task-planning-and-reasoning)
5. [State Management](#state-management)
6. [Inter-Agent Communication](#inter-agent-communication)
7. [Performance and Optimization](#performance-and-optimization)
8. [Failure Modes and Mitigation](#failure-modes-and-mitigation)
9. [Conclusion](#conclusion)

## Introduction

The Task Agent is a specialized AI agent within the Crush system designed for high-level planning, multi-step reasoning, and task decomposition. Unlike the Coder Agent that performs direct code modifications, the Task Agent orchestrates workflows by breaking down complex user queries into actionable steps, delegating subtasks to appropriate tools or agents, and synthesizing results. This document details its implementation, focusing on its role in the agent ecosystem, its planning capabilities, and its interaction patterns with other system components.

## Architecture Overview

The Task Agent implements the Agent interface and operates as a stateful orchestrator within the Crush system. It leverages a prompt-driven approach to guide its reasoning process and utilizes a defined set of internal tools for analysis and decision-making. The agent is instantiated with a specific configuration that limits its tool access to ensure it focuses on search and discovery tasks rather than direct code manipulation.

```mermaid
graph TD
subgraph "Task Agent"
A[Task Agent] --> B[Agent Interface]
A --> C[Task Prompt]
A --> D[Allowed Tools]
D --> E[glob]
D --> F[grep]
D --> G[ls]
D --> H[sourcegraph]
D --> I[view]
end
subgraph "System Components"
J[Coder Agent] --> K[Agent Tool]
L[User Query] --> A
A --> M[Tool Execution]
M --> N[Results]
N --> O[Response]
end
K --> A
style A fill:#99ccff
style J fill:#99ccff
```

**Diagram sources**
- [agent.go](file://internal/llm/agent/agent.go#L67-L86)
- [config.go](file://internal/config/config.go#L428-L444)

## Core Functionality

The Task Agent's core functionality revolves around its ability to decompose complex queries and manage the execution flow. It is created through the `NewAgent` function, which configures it with a specific model, provider, and a restricted set of tools based on its configuration in the system. The agent's behavior is primarily governed by its prompt, which instructs it to be concise and direct in its responses.

The agent's lifecycle is managed through the `Run` method, which processes user input within a session context. It maintains state using concurrent data structures such as `activeRequests` to track ongoing operations and `promptQueue` to manage pending requests when a session is busy. This state management enables the agent to handle multiple requests efficiently and provide a responsive user experience.

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L93-L237)
- [agent.go](file://internal/llm/agent/agent.go#L342-L491)

## Task Planning and Reasoning

The Task Agent's planning and reasoning capabilities are centered around its `task.go` prompt, which defines its operational parameters. The prompt emphasizes conciseness and directness, instructing the agent to answer questions without elaboration or explanation. This design ensures that responses are optimized for display in a command-line interface.

The agent uses structured reasoning to break down user queries into discrete steps. When faced with a complex request, it analyzes the query to determine the necessary information gathering and analysis steps. It then delegates these steps to its available tools, such as `grep` for searching content within files or `glob` for finding files matching specific patterns. The agent synthesizes the results from these tool executions to form a coherent response to the original query.

```mermaid
flowchart TD
A[User Query] --> B{Query Complexity}
B --> |Simple| C[Direct Response]
B --> |Complex| D[Task Decomposition]
D --> E[Identify Subtasks]
E --> F[Delegate to Tools]
F --> G[Execute glob/grep/ls]
G --> H[Collect Results]
H --> I[Synthesize Response]
I --> J[Return Answer]
C --> J
```

**Diagram sources**
- [task.go](file://internal/llm/prompt/task.go#L7-L15)
- [agent.go](file://internal/llm/agent/agent.go#L503-L654)

## State Management

The Task Agent maintains several critical state maps to manage its operations effectively. The `activeRequests` map tracks currently running requests using session IDs as keys and context cancellation functions as values, enabling precise control over ongoing operations. The `promptQueue` map stores pending prompts for sessions that are currently busy, ensuring that no user input is lost during high-load periods.

This state management system supports sophisticated concurrency and cancellation patterns. When a request is canceled, the corresponding context is canceled, propagating the cancellation signal through the call stack. The agent also handles queued prompts by processing them sequentially once the current operation completes, providing a smooth user experience even under heavy load.

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L83-L85)
- [agent.go](file://internal/llm/agent/agent.go#L233-L235)

## Inter-Agent Communication

A key aspect of the Task Agent's functionality is its role in inter-agent communication. It is primarily invoked by the Coder Agent through the `agent` tool, which allows the Coder Agent to delegate search and discovery tasks. This delegation pattern enables the Coder Agent to focus on code modification tasks while leveraging the Task Agent's specialized capabilities for information gathering.

The communication between agents occurs through a well-defined tool interface. When the Coder Agent invokes the `agent` tool, it passes a prompt describing the task to be performed. The Task Agent executes this task within a new session, and upon completion, returns the results as a text response. The Coder Agent then incorporates these results into its own response to the user, creating a seamless workflow between the two agents.

```mermaid
sequenceDiagram
participant Coder as Coder Agent
participant Task as Task Agent
participant User as User
User->>Coder : Request code change
Coder->>Task : Invoke agent tool with search query
Task->>Task : Create task session
Task->>Task : Execute search with tools
Task->>Coder : Return search results
Coder->>Coder : Implement code change
Coder->>User : Return complete response
```

**Diagram sources**
- [agent-tool.go](file://internal/llm/agent/agent-tool.go#L45-L93)
- [agent.go](file://internal/llm/agent/agent.go#L105-L117)

## Performance and Optimization

The Task Agent's performance is optimized through several mechanisms. Its restricted tool set ensures that it only performs operations that are relevant to its search and discovery role, reducing the computational overhead associated with unnecessary tool loading. The use of lazy initialization for tools through the `csync.LazySlice` structure further optimizes startup time and resource usage.

The agent's ability to handle multiple requests through queuing and its support for concurrent execution of independent tool calls contribute to its overall efficiency. When multiple independent search operations are required, the system can execute them in parallel, significantly reducing the total execution time. This parallel execution capability is particularly valuable when searching across large codebases or when multiple information sources need to be consulted.

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L176-L221)
- [agent.go](file://internal/llm/agent/agent.go#L579-L608)

## Failure Modes and Mitigation

The Task Agent is designed to handle several potential failure modes gracefully. One common issue is the possibility of infinite loops or incomplete task resolution, which can occur when the agent fails to recognize when a task has been completed. This is mitigated through the use of explicit finish conditions in the agent's responses and the enforcement of time limits on operations.

Another potential failure mode is the delegation of tasks that are outside the Task Agent's capabilities. Since the Task Agent cannot modify files directly, it must communicate this limitation clearly when such tasks are requested. The system handles this by returning appropriate error messages and suggesting that the user request the task directly from the Coder Agent.

Resource exhaustion is mitigated through the use of context cancellation and timeout mechanisms. When a request exceeds its allocated time or when system resources are constrained, the agent can be canceled gracefully, freeing up resources for other operations. The state management system ensures that canceled operations are cleaned up properly, preventing resource leaks.

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L243-L259)
- [agent.go](file://internal/llm/agent/agent.go#L594-L604)

## Conclusion

The Task Agent plays a crucial role in the Crush system by providing specialized capabilities for high-level planning, multi-step reasoning, and task decomposition. Its design as a workflow orchestrator rather than a direct code modifier allows it to complement the Coder Agent effectively, creating a powerful synergy between the two agents. Through its structured prompt, restricted tool set, and sophisticated state management, the Task Agent delivers efficient and reliable performance in handling complex user queries. Its implementation demonstrates a thoughtful approach to agent design, balancing capability with focus to create a specialized tool that enhances the overall effectiveness of the AI assistant system.
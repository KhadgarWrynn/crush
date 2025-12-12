# Prompt Engineering

<cite>
**Referenced Files in This Document**   
- [anthropic.md](file://internal/llm/prompt/anthropic.md)
- [coder.go](file://internal/llm/prompt/coder.go)
- [gemini.md](file://internal/llm/prompt/gemini.md)
- [init.md](file://internal/llm/prompt/init.md)
- [initialize.go](file://internal/llm/prompt/initialize.go)
- [openai.md](file://internal/llm/prompt/openai.md)
- [prompt.go](file://internal/llm/prompt/prompt.go)
- [prompt_test.go](file://internal/llm/prompt/prompt_test.go)
- [summarize.md](file://internal/llm/prompt/summarize.md)
- [summarizer.go](file://internal/llm/prompt/summarizer.go)
- [task.go](file://internal/llm/prompt/task.go)
- [title.md](file://internal/llm/prompt/title.md)
- [title.go](file://internal/llm/prompt/title.go)
- [v2.md](file://internal/llm/prompt/v2.md)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Prompt Versioning and Provider-Specific Templates](#prompt-versioning-and-provider-specific-templates)
3. [Core Prompt Customization Components](#core-prompt-customization-components)
4. [Template Loading and Runtime Composition](#template-loading-and-runtime-composition)
5. [Prompt Composition Strategy](#prompt-composition-strategy)
6. [Token Counting and Context Window Optimization](#token-counting-and-context-window-optimization)
7. [Prompt Injection Safeguards and Redaction](#prompt-injection-safeguards-and-redaction)
8. [Session Initialization and Initial Prompts](#session-initialization-and-initial-prompts)
9. [Custom Template Creation and Testing](#custom-template-creation-and-testing)
10. [Localization and Debugging Considerations](#localization-and-debugging-considerations)

## Introduction
Crush's prompt engineering system provides a flexible framework for generating and managing AI prompts across different LLM providers and agent tasks. The system supports versioned templates, provider-specific variations, and dynamic context composition to optimize agent performance. This document details the architecture and implementation of Crush's prompt templating system, covering template management, customization logic, composition strategies, and operational best practices.

## Prompt Versioning and Provider-Specific Templates

Crush implements a versioned prompt template system that allows for both backward compatibility and provider-specific optimizations. The `v2.md` template represents the latest version of the coder prompt, designed to enhance agent autonomy and task completion rigor. This version emphasizes thorough problem solving, iterative development, and comprehensive validation before task completion.

Provider-specific templates are implemented through distinct markdown files: `anthropic.md` for Anthropic models, `openai.md` for OpenAI models, and `gemini.md` for Google's Gemini models. Each template is tailored to the specific characteristics and requirements of its target provider, ensuring optimal performance and compatibility. The system automatically selects the appropriate template based on the configured LLM provider, with fallback mechanisms to ensure prompt availability.

```mermaid
graph TD
PromptRequest --> TemplateSelector
TemplateSelector --> |Provider: Anthropic| AnthropicTemplate[anthropic.md]
TemplateSelector --> |Provider: OpenAI| OpenAITemplate[openai.md]
TemplateSelector --> |Provider: Gemini| GeminiTemplate[gemini.md]
TemplateSelector --> |Version: v2| V2Template[v2.md]
TemplateSelector --> |Default| DefaultTemplate["You are a helpful assistant"]
style AnthropicTemplate fill:#f9f,stroke:#333
style OpenAITemplate fill:#f9f,stroke:#333
style GeminiTemplate fill:#f9f,stroke:#333
style V2Template fill:#f9f,stroke:#333
style DefaultTemplate fill:#f9f,stroke:#333
```

**Diagram sources**
- [coder.go](file://internal/llm/prompt/coder.go#L17-L30)
- [anthropic.md](file://internal/llm/prompt/anthropic.md)
- [openai.md](file://internal/llm/prompt/openai.md)
- [gemini.md](file://internal/llm/prompt/gemini.md)
- [v2.md](file://internal/llm/prompt/v2.md)

**Section sources**
- [coder.go](file://internal/llm/prompt/coder.go#L17-L30)
- [anthropic.md](file://internal/llm/prompt/anthropic.md)
- [openai.md](file://internal/llm/prompt/openai.md)
- [gemini.md](file://internal/llm/prompt/gemini.md)
- [v2.md](file://internal/llm/prompt/v2.md)

## Core Prompt Customization Components

The prompt system utilizes specialized Go components to customize prompts for specific agent tasks. `coder.go` generates prompts for coding tasks, incorporating environment information, project context, and LSP diagnostics. The component dynamically selects the appropriate template based on the configured provider and supports version switching through environment variables.

`summarizer.go` provides prompts for conversation summarization tasks, focusing on extracting key information about completed work, current tasks, modified files, and next steps. This component ensures summaries are both comprehensive and concise, providing sufficient context for task continuation while maintaining brevity.

`title.go` generates conversation titles based on initial user messages, enforcing constraints such as maximum length (50 characters), single-line format, and exclusion of quotes or colons. The component ensures titles are descriptive summaries that accurately reflect the conversation's purpose.

```mermaid
classDiagram
class Coder {
+CoderPrompt(provider string, contextFiles ...string) string
-getEnvironmentInfo() string
-lspInformation() string
-isGitRepo(dir string) bool
}
class Summarizer {
+SummarizerPrompt() string
}
class Title {
+TitlePrompt() string
}
class Task {
+TaskPrompt() string
}
Coder --> "uses" EnvironmentInfo
Coder --> "uses" LSPInformation
Summarizer --> "provides" SummaryGuidelines
Title --> "enforces" TitleConstraints
Task --> "provides" AgentInstructions
class EnvironmentInfo {
+Working directory
+Git repository status
+Platform
+Date
+Directory tree
}
class LSPInformation {
+Diagnostics availability
+Linting and typechecking
+Error handling guidance
}
class SummaryGuidelines {
+What was done
+Current work
+Modified files
+Next steps
}
class TitleConstraints {
+Max 50 characters
+Single line
+No quotes or colons
+One sentence only
}
class AgentInstructions {
+Concise responses
+Direct answers
+Absolute file paths
+Relevant code snippets
}
```

**Diagram sources**
- [coder.go](file://internal/llm/prompt/coder.go)
- [summarizer.go](file://internal/llm/prompt/summarizer.go)
- [title.go](file://internal/llm/prompt/title.go)
- [task.go](file://internal/llm/prompt/task.go)

**Section sources**
- [coder.go](file://internal/llm/prompt/coder.go)
- [summarizer.go](file://internal/llm/prompt/summarizer.go)
- [title.go](file://internal/llm/prompt/title.go)
- [task.go](file://internal/llm/prompt/task.go)

## Template Loading and Runtime Composition

The prompt system loads templates from markdown files using Go's `//go:embed` directive, which compiles template content directly into the binary. This approach ensures templates are always available and eliminates runtime file system dependencies. The `prompt.go` file orchestrates template loading and composition, providing a unified interface for accessing different prompt types.

Runtime composition combines base templates with dynamic context from specified file paths. The system processes context paths by expanding environment variables and tilde notation, handling both individual files and directories. When processing directories, the system recursively walks the directory tree to include all files, avoiding duplicates through case-insensitive path tracking.

Context composition follows a structured approach: the base prompt is combined with environment information, LSP diagnostics (when available), and project-specific context from specified files. This layered composition ensures agents have comprehensive information while maintaining focus on the user's immediate task.

```mermaid
flowchart TD
Start[Template Request] --> LoadTemplate[Load Base Template]
LoadTemplate --> ProcessContext[Process Context Paths]
ProcessContext --> ExpandPaths[Expand ~ and $VARS]
ExpandPaths --> CheckAbsolute[Check Absolute Path]
CheckAbsolute --> IsDir{Is Directory?}
IsDir --> |Yes| WalkDir[Walk Directory Tree]
IsDir --> |No| ReadFile[Read Single File]
WalkDir --> CollectFiles[Collect All Files]
CollectFiles --> FilterDuplicates[Filter Duplicates]
ReadFile --> AddContext[Add File Context]
FilterDuplicates --> AddContext
AddContext --> Combine[Combine with Base Prompt]
Combine --> ReturnPrompt[Return Final Prompt]
style Start fill:#4CAF50,stroke:#333
style ReturnPrompt fill:#4CAF50,stroke:#333
style LoadTemplate fill:#FFC107,stroke:#333
style ProcessContext fill:#FFC107,stroke:#333
style Combine fill:#FFC107,stroke:#333
```

**Diagram sources**
- [prompt.go](file://internal/llm/prompt/prompt.go#L24-L38)
- [coder.go](file://internal/llm/prompt/coder.go#L35-L39)
- [prompt.go](file://internal/llm/prompt/prompt.go#L41-L144)

**Section sources**
- [prompt.go](file://internal/llm/prompt/prompt.go)
- [coder.go](file://internal/llm/prompt/coder.go)

## Prompt Composition Strategy

The prompt composition system merges multiple elements to create comprehensive agent instructions. System prompts provide the foundational behavior guidelines, while conversation history maintains context across interactions. Tool instructions are dynamically incorporated based on available capabilities, ensuring agents understand their operational environment.

The composition process follows a hierarchical structure: system prompts establish core principles and constraints, conversation history provides task-specific context, and tool instructions enable functional capabilities. This layered approach ensures agents maintain consistent behavior while adapting to specific tasks and environments.

For coding tasks, the composition includes environment information such as working directory, git repository status, platform, date, and directory structure. LSP diagnostics are also included when available, providing agents with real-time feedback on code quality and potential issues.

```mermaid
graph TD
SystemPrompt[Core Principles] --> Composition[Final Prompt]
ConversationHistory[Task Context] --> Composition
ToolInstructions[Available Tools] --> Composition
EnvironmentInfo[Runtime Environment] --> Composition
LSPDiagnostics[Code Quality] --> Composition
ProjectContext[File Content] --> Composition
subgraph SystemPrompt
SP1[Autonomous Problem Solving]
SP2[Thorough Thinking]
SP3[Iterative Development]
SP4[Comprehensive Validation]
end
subgraph ConversationHistory
CH1[Previous Actions]
CH2[User Feedback]
CH3[Task Progress]
end
subgraph ToolInstructions
TI1[File Operations]
TI2[Code Editing]
TI3[Command Execution]
TI4[Web Research]
end
subgraph EnvironmentInfo
EI1[Working Directory]
EI2[Git Status]
EI3[Platform]
EI4[Date]
end
subgraph LSPDiagnostics
LD1[Linting]
LD2[Type Checking]
LD3[Error Detection]
end
subgraph ProjectContext
PC1[Relevant Files]
PC2[Code Snippets]
PC3[Configuration]
end
```

**Diagram sources**
- [coder.go](file://internal/llm/prompt/coder.go#L33-L37)
- [prompt.go](file://internal/llm/prompt/prompt.go#L24-L38)
- [v2.md](file://internal/llm/prompt/v2.md)

**Section sources**
- [coder.go](file://internal/llm/prompt/coder.go)
- [prompt.go](file://internal/llm/prompt/prompt.go)
- [v2.md](file://internal/llm/prompt/v2.md)

## Token Counting and Context Window Optimization

The prompt system implements context window optimization through selective context inclusion and efficient information representation. Rather than including all project files, the system allows users to specify relevant context paths, ensuring the prompt remains within token limits while maintaining essential information.

Environment information is condensed into a structured format that maximizes information density while minimizing token usage. Directory structures are represented as compact tree views rather than full file contents, providing navigational context without excessive token consumption.

The system prioritizes recent and relevant context, ensuring the most important information appears within the model's context window. When context exceeds available space, the system employs a tiered approach: first reducing directory tree depth, then limiting file content to specific sections, and finally prioritizing files based on recency and relevance.

```mermaid
flowchart LR
Context[Context Sources] --> TokenCount[Token Estimation]
TokenCount --> WithinLimit{Within Context Window?}
WithinLimit --> |Yes| IncludeAll[Include Full Context]
WithinLimit --> |No| Optimize[Optimize Context]
Optimize --> ReduceTree[Reduce Directory Tree Depth]
ReduceTree --> Recheck[Recheck Token Count]
Optimize --> LimitFiles[Limit File Content]
LimitFiles --> Recheck
Optimize --> Prioritize[Prioritize by Recency/Relevance]
Prioritize --> Recheck
Recheck --> FinalWithin{Within Limit?}
FinalWithin --> |Yes| FinalContext[Final Context]
FinalWithin --> |No| Minimal[Minimal Essential Context]
style WithinLimit fill:#4CAF50,stroke:#333
style FinalWithin fill:#4CAF50,stroke:#333
style IncludeAll fill:#4CAF50,stroke:#333
style FinalContext fill:#4CAF50,stroke:#333
```

**Diagram sources**
- [prompt.go](file://internal/llm/prompt/prompt.go#L71-L144)
- [coder.go](file://internal/llm/prompt/coder.go#L35-L39)

**Section sources**
- [prompt.go](file://internal/llm/prompt/prompt.go)
- [coder.go](file://internal/llm/prompt/coder.go)

## Prompt Injection Safeguards and Redaction

The prompt system incorporates safeguards against prompt injection attacks through strict template boundaries and content validation. Templates loaded via `//go:embed` are compiled into the binary, preventing runtime modification. Dynamic context is isolated within designated sections, preventing user-controlled content from altering core instructions.

The system employs content redaction for sensitive information, though specific implementation details are not visible in the provided code. Environment variable expansion is handled through the configuration system's resolver, providing a controlled mechanism for variable substitution that prevents arbitrary code execution.

Input validation is implemented for path processing, with checks for absolute paths and proper directory traversal. The system avoids executing user-provided content as code, treating all dynamic input as data to be included in prompts rather than executable instructions.

```mermaid
graph TD
UserInput[User Input] --> Validation[Input Validation]
Validation --> PathCheck[Path Validation]
PathCheck --> AbsoluteCheck[Absolute Path Check]
AbsoluteCheck --> DirectoryTraversal[Directory Traversal Check]
Template[Template System] --> Embed[Compile-time Embedding]
Embed --> Binary[Binary Integration]
Context[Dynamic Context] --> Isolation[Context Isolation]
Isolation --> Section[Designated Section]
Section --> Prompt[Final Prompt]
Variable[Environment Variables] --> Resolver[Config Resolver]
Resolver --> Controlled[Controlled Expansion]
Controlled --> Safe[Safe Substitution]
style Binary fill:#4CAF50,stroke:#333
style Safe fill:#4CAF50,stroke:#333
style Section fill:#4CAF50,stroke:#333
```

**Diagram sources**
- [prompt.go](file://internal/llm/prompt/prompt.go#L45-L68)
- [config.go](file://internal/config/config.go)
- [coder.go](file://internal/llm/prompt/coder.go#L20-L30)

**Section sources**
- [prompt.go](file://internal/llm/prompt/prompt.go)
- [coder.go](file://internal/llm/prompt/coder.go)

## Session Initialization and Initial Prompts

The `initialize.go` component provides the initial prompt for new sessions through the `Initialize()` function, which returns the content of `init.md` as a string. This prompt instructs the agent to analyze the codebase and create or improve a CRUSH.md file containing build, lint, and test commands along with code style guidelines.

The initialization prompt serves as a bootstrap mechanism for new projects, guiding agents to establish project-specific documentation that will be used in subsequent interactions. This self-improving approach ensures that agents can adapt to new codebases by first gathering essential information about the project's structure and conventions.

The `init.md` template specifically requests information about build and test commands, code style guidelines, and any existing AI rules in the repository, creating a comprehensive reference for future agent operations.

```mermaid
sequenceDiagram
participant User
participant System
participant Initialize
participant Template
User->>System : Start New Session
System->>Initialize : Call Initialize()
Initialize->>Template : Load init.md content
Template-->>Initialize : Return template string
Initialize-->>System : Return initial prompt
System->>User : Display initialization instructions
Note over Initialize,Template : Template loaded via //go : embed directive
Note over System,User : Prompt guides agent to create/improve CRUSH.md
```

**Diagram sources**
- [initialize.go](file://internal/llm/prompt/initialize.go)
- [init.md](file://internal/llm/prompt/init.md)

**Section sources**
- [initialize.go](file://internal/llm/prompt/initialize.go)
- [init.md](file://internal/llm/prompt/init.md)

## Custom Template Creation and Testing

Creating custom prompt templates involves adding new markdown files to the `internal/llm/prompt/` directory and implementing corresponding Go functions to load and process them. The system uses `//go:embed` directives to compile templates into the binary, ensuring they are always available at runtime.

Testing prompt functionality is implemented through `prompt_test.go`, which verifies path expansion and context processing. The test suite includes cases for absolute paths, relative paths, tilde expansion, and environment variable substitution, ensuring robust handling of various path formats.

When creating custom templates, developers should follow the established pattern: create a markdown file with the desired prompt content, add a `//go:embed` directive in a Go file, and implement a function to return the template content. The template should include clear instructions, constraints, and examples relevant to the intended use case.

```mermaid
flowchart TD
CreateTemplate[Create Markdown File] --> AddEmbed[Add //go:embed Directive]
AddEmbed --> ImplementFunction[Implement Loader Function]
ImplementFunction --> Register[Register with System]
Register --> Test[Write Tests]
Test --> Validate[Validate Functionality]
subgraph Testing
T1[Path Expansion]
T2[Context Processing]
T3[Template Loading]
T4[Error Handling]
end
Validate --> Documentation[Update Documentation]
Documentation --> Deployment[Deploy to Production]
style CreateTemplate fill:#FFC107,stroke:#333
style ImplementFunction fill:#FFC107,stroke:#333
style Test fill:#FFC107,stroke:#333
style Validate fill:#4CAF50,stroke:#333
```

**Diagram sources**
- [prompt_test.go](file://internal/llm/prompt/prompt_test.go)
- [coder.go](file://internal/llm/prompt/coder.go)
- [prompt.go](file://internal/llm/prompt/prompt.go)

**Section sources**
- [prompt_test.go](file://internal/llm/prompt/prompt_test.go)
- [coder.go](file://internal/llm/prompt/coder.go)
- [prompt.go](file://internal/llm/prompt/prompt.go)

## Localization and Debugging Considerations

While the current implementation does not explicitly address localization, the template system's structure allows for internationalization through provider-specific templates. Different providers may have cultural or linguistic preferences that can be accommodated through tailored templates.

Debugging workflows leverage the system's modular design, allowing developers to isolate and test individual components. The separation of template content from processing logic enables focused debugging of either the prompt structure or the composition mechanism.

The test suite in `prompt_test.go` provides a foundation for debugging path processing and context inclusion issues. Developers can extend these tests to cover specific scenarios encountered in their environments, ensuring robust handling of edge cases.

When debugging prompt issues, developers should verify template loading, context path processing, and final prompt composition in sequence. The system's logging capabilities, though not detailed in the provided code, likely provide insights into the prompt construction process for troubleshooting purposes.

**Section sources**
- [prompt_test.go](file://internal/llm/prompt/prompt_test.go)
- [prompt.go](file://internal/llm/prompt/prompt.go)
- [coder.go](file://internal/llm/prompt/coder.go)
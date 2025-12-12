# Custom Prompts and Templates

<cite>
**Referenced Files in This Document**   
- [internal/llm/prompt/prompt.go](file://internal/llm/prompt/prompt.go)
- [internal/llm/prompt/coder.go](file://internal/llm/prompt/coder.go)
- [internal/llm/prompt/task.go](file://internal/llm/prompt/task.go)
- [internal/llm/prompt/initialize.go](file://internal/llm/prompt/initialize.go)
- [internal/llm/prompt/title.go](file://internal/llm/prompt/title.go)
- [internal/llm/prompt/summarizer.go](file://internal/llm/prompt/summarizer.go)
- [internal/llm/prompt/anthropic.md](file://internal/llm/prompt/anthropic.md)
- [internal/llm/prompt/gemini.md](file://internal/llm/prompt/gemini.md)
- [internal/llm/prompt/init.md](file://internal/llm/prompt/init.md)
- [internal/llm/prompt/openai.md](file://internal/llm/prompt/openai.md)
- [internal/llm/prompt/summarize.md](file://internal/llm/prompt/summarize.md)
- [internal/llm/prompt/title.md](file://internal/llm/prompt/title.md)
- [internal/llm/prompt/v2.md](file://internal/llm/prompt/v2.md)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Prompt Template Architecture](#prompt-template-architecture)
5. [Template Loading Mechanism](#template-loading-mechanism)
6. [Dynamic Variable Injection](#dynamic-variable-injection)
7. [Custom Prompt Template Creation](#custom-prompt-template-creation)
8. [Advanced Prompt Engineering Techniques](#advanced-prompt-engineering-techniques)
9. [LLM Provider Integration](#llm-provider-integration)
10. [Troubleshooting Template Rendering](#troubleshooting-template-rendering)
11. [Performance Implications and Optimization](#performance-implications-and-optimization)

## Introduction
This document provides a comprehensive guide to custom prompts and template overrides in Crush, a CLI tool designed to assist with software engineering tasks. The system enables flexible prompt engineering through Markdown templates that are dynamically loaded and customized based on agent type and LLM provider. This documentation details the architecture, implementation, and best practices for creating and managing prompt templates within the Crush framework.

## Project Structure
The prompt system is organized under the `internal/llm/prompt` directory, which contains both Go source files that define prompt logic and Markdown files that store the actual prompt templates. The structure follows a modular pattern where each agent type (Coder, Task, etc.) has dedicated Go files for template generation, while provider-specific formatting rules are stored in Markdown files.

```mermaid
graph TD
PromptDir["internal/llm/prompt/"]
Subgraph Files
CoderGo["coder.go"]
TaskGo["task.go"]
InitializeGo["initialize.go"]
TitleGo["title.go"]
SummarizerGo["summarizer.go"]
PromptGo["prompt.go"]
End
Subgraph Templates
AnthropicMD["anthropic.md"]
GeminiMD["gemini.md"]
InitMD["init.md"]
OpenaiMD["openai.md"]
SummarizeMD["summarize.md"]
TitleMD["title.md"]
V2MD["v2.md"]
End
PromptDir --> Files
PromptDir --> Templates
Files --> PromptGo
```

**Diagram sources**
- [internal/llm/prompt/prompt.go](file://internal/llm/prompt/prompt.go#L1-L154)
- [internal/llm/prompt/coder.go](file://internal/llm/prompt/coder.go#L1-L104)

**Section sources**
- [internal/llm/prompt/prompt.go](file://internal/llm/prompt/prompt.go#L1-L154)

## Core Components
The prompt system consists of several key components that work together to deliver customized prompts to LLMs. The core functionality is implemented in `prompt.go`, which defines the `PromptID` type and the `GetPrompt` function that serves as the entry point for template retrieval. Each agent type (Coder, Task, Title, Summarizer) has its own dedicated Go file that implements the specific prompt logic.

The system uses Go's `//go:embed` directive to include Markdown template files directly in the binary, ensuring that templates are always available at runtime without external file dependencies. This approach provides both performance benefits and deployment simplicity.

**Section sources**
- [internal/llm/prompt/prompt.go](file://internal/llm/prompt/prompt.go#L1-L154)
- [internal/llm/prompt/coder.go](file://internal/llm/prompt/coder.go#L1-L104)

## Prompt Template Architecture
The prompt template system is designed around a provider- and agent-specific architecture that allows for maximum flexibility in prompt engineering. The system supports different prompt templates based on both the agent type and the target LLM provider, enabling optimized prompting strategies for each combination.

```mermaid
classDiagram
class PromptID {
+PromptCoder
+PromptTitle
+PromptTask
+PromptSummarizer
+PromptDefault
}
class PromptFunctions {
+GetPrompt(PromptID, string, ...string) string
+CoderPrompt(string, ...string) string
+TaskPrompt() string
+TitlePrompt() string
+SummarizerPrompt() string
+Initialize() string
}
class TemplateVariables {
+anthropicCoderPrompt[]byte
+geminiCoderPrompt[]byte
+openaiCoderPrompt[]byte
+coderV2Prompt[]byte
+initPrompt[]byte
+titlePrompt[]byte
+summarizePrompt[]byte
}
PromptFunctions --> PromptID : "uses"
PromptFunctions --> TemplateVariables : "reads"
```

**Diagram sources**
- [internal/llm/prompt/prompt.go](file://internal/llm/prompt/prompt.go#L10-L25)
- [internal/llm/prompt/coder.go](file://internal/llm/prompt/coder.go#L15-L20)

## Template Loading Mechanism
The template loading mechanism in Crush leverages Go's `embed` package to compile Markdown template files directly into the binary. This approach eliminates runtime file system dependencies and ensures consistent template availability across different deployment environments.

When a prompt is requested via the `GetPrompt` function, the system routes the request to the appropriate agent-specific function based on the `PromptID`. For example, when `PromptCoder` is requested, the `CoderPrompt` function is invoked, which then selects the appropriate template based on the provider parameter.

The system supports provider-specific templates through conditional logic in the `CoderPrompt` function, which selects between `anthropicCoderPrompt`, `geminiCoderPrompt`, `openaiCoderPrompt`, or `coderV2Prompt` based on the provider name. An environment variable `CRUSH_CODER_V2` can override this selection to force the use of the v2 template regardless of provider.

```mermaid
sequenceDiagram
participant Client as "Application"
participant Prompt as "GetPrompt"
participant Coder as "CoderPrompt"
participant Template as "Embedded Template"
Client->>Prompt : GetPrompt(PromptCoder, "openai")
Prompt->>Coder : CoderPrompt("openai")
alt CRUSH_CODER_V2 enabled
Coder->>Template : Use coderV2Prompt
else Provider is OpenAI
Coder->>Template : Use openaiCoderPrompt
else Provider is Gemini
Coder->>Template : Use geminiCoderPrompt
else Default
Coder->>Template : Use anthropicCoderPrompt
end
Template-->>Coder : Template content
Coder-->>Prompt : Formatted prompt
Prompt-->>Client : Final prompt
```

**Diagram sources**
- [internal/llm/prompt/prompt.go](file://internal/llm/prompt/prompt.go#L30-L50)
- [internal/llm/prompt/coder.go](file://internal/llm/prompt/coder.go#L10-L40)

**Section sources**
- [internal/llm/prompt/coder.go](file://internal/llm/prompt/coder.go#L10-L40)

## Dynamic Variable Injection
The prompt system supports dynamic variable injection through several mechanisms that enhance context awareness and personalization. The `CoderPrompt` function automatically injects environment information by calling `getEnvironmentInfo()`, which gathers details about the current working directory, git repository status, operating system, and date.

```go
func getEnvironmentInfo() string {
    cwd := config.Get().WorkingDir()
    isGit := isGitRepo(cwd)
    platform := runtime.GOOS
    date := time.Now().Format("1/2/2006")
    output, _ := tools.ListDirectoryTree(cwd, nil)
    return fmt.Sprintf(`Here is useful information about the environment you are running in:
<env>
Working directory: %s
Is directory a git repo: %s
Platform: %s
Today's date: %s
</env>
<project>
%s
</project>
        `, cwd, boolToYesNo(isGit), platform, date, output)
}
```

Additionally, the system supports context injection from files specified in the `contextFiles` parameter. The `getContextFromPaths` function processes these paths, expanding environment variables and tildes, and reads the content of each file, prefixing it with `# From: <filepath>` before inclusion in the prompt. This allows the LLM to reference specific code files in its responses.

The system also checks for the presence of an `LSP` configuration and includes relevant information about available language server capabilities when LSP is enabled, helping the LLM understand what diagnostic information will be available during tool execution.

**Section sources**
- [internal/llm/prompt/coder.go](file://internal/llm/prompt/coder.go#L50-L90)
- [internal/llm/prompt/prompt.go](file://internal/llm/prompt/prompt.go#L80-L130)

## Custom Prompt Template Creation
Creating custom prompt templates in Crush involves both defining new template files and implementing the corresponding Go functions to load and process them. To create a new prompt template, developers should follow these steps:

1. Create a new Markdown file in the `internal/llm/prompt/` directory with a descriptive name (e.g., `custom.md`)
2. Use the `//go:embed` directive in a Go file to include the template content
3. Implement a new function that returns the embedded template content
4. Add a new constant to the `PromptID` type if the template serves a new agent type
5. Update the `GetPrompt` function to route requests for the new prompt ID to the appropriate function

For example, to create a new "documentation" prompt:

```go
//go:embed documentation.md
var documentationPrompt []byte

func DocumentationPrompt() string {
    return string(documentationPrompt)
}
```

The system's design encourages the creation of specialized prompts for different use cases, with each prompt optimized for its specific purpose. Templates should follow the established pattern of using clear section headers and providing specific instructions to the LLM about expected behavior, response format, and constraints.

**Section sources**
- [internal/llm/prompt/coder.go](file://internal/llm/prompt/coder.go#L15-L20)
- [internal/llm/prompt/initialize.go](file://internal/llm/prompt/initialize.go#L5-L10)

## Advanced Prompt Engineering Techniques
The Crush prompt system implements several advanced prompt engineering techniques to optimize LLM performance and output quality:

### Few-Shot Learning
The system incorporates few-shot examples directly in the prompt templates to guide the LLM's response format. The `anthropic.md` template includes multiple examples that demonstrate the expected concise, direct responses:

```
<example>
user: 2 + 2
assistant: 4
</example>

<example>
user: what is 2+2?
assistant: 4
</example>
```

These examples establish a clear pattern for the LLM to follow, reducing verbosity and ensuring responses are appropriate for a CLI interface.

### Role Prompting
Each template establishes a clear role for the LLM, such as "Crush, an interactive CLI tool that helps users with software engineering tasks." This role definition includes specific instructions about tone, style, and behavior, creating a consistent personality and response pattern.

### Context Window Optimization
The system employs several strategies to optimize context window usage:
- Selective context inclusion through the `contextFiles` parameter
- Parallel tool execution to minimize context overhead
- Preference for the Agent tool in searches to reduce context usage
- Environment information summarization rather than raw inclusion

### Chain-of-Thought Prompting
The templates encourage structured thinking through explicit instructions about task completion steps:
1. Use available search tools to understand the codebase
2. Implement the solution using all available tools
3. Verify the solution with tests when possible
4. Run lint and typecheck commands after implementation

This structured approach guides the LLM through a systematic problem-solving process.

**Section sources**
- [internal/llm/prompt/anthropic.md](file://internal/llm/prompt/anthropic.md#L1-L109)
- [internal/llm/prompt/task.go](file://internal/llm/prompt/task.go#L5-L15)

## LLM Provider Integration
The prompt system is designed to integrate with multiple LLM providers, each with specific formatting requirements and capabilities. The current implementation supports OpenAI, Anthropic, and Gemini through provider-specific templates.

The integration mechanism works as follows:
- The `CoderPrompt` function accepts a provider string parameter
- Based on this parameter, it selects the appropriate template
- Provider-specific templates account for differences in model behavior and tokenization

For OpenAI models, the system includes a v2 template that appears to be optimized for better behavior, as indicated by the comment "seems to behave better." The system also allows environment variable overrides to force the use of specific templates regardless of provider, providing flexibility for experimentation and optimization.

The templates include provider-agnostic instructions about tone, style, and response format, while allowing for provider-specific optimizations in the base prompt structure. This hybrid approach ensures consistent behavior across providers while enabling performance tuning for each specific model.

```mermaid
flowchart TD
Start([Get Prompt]) --> CheckProvider["Check Provider Type"]
CheckProvider --> |OpenAI| UseOpenAI["Use openai.md template"]
CheckProvider --> |Gemini| UseGemini["Use gemini.md template"]
CheckProvider --> |Anthropic| UseAnthropic["Use anthropic.md template"]
CheckProvider --> |Other| UseDefault["Use default template"]
UseOpenAI --> CheckOverride["Check CRUSH_CODER_V2"]
UseGemini --> CheckOverride
UseAnthropic --> CheckOverride
UseDefault --> CheckOverride
CheckOverride --> |Enabled| UseV2["Use v2.md template"]
CheckOverride --> |Disabled| Finalize["Finalize Prompt"]
UseV2 --> Finalize
Finalize --> Return["Return Prompt"]
```

**Diagram sources**
- [internal/llm/prompt/coder.go](file://internal/llm/prompt/coder.go#L10-L40)
- [internal/llm/prompt/prompt.go](file://internal/llm/prompt/prompt.go#L30-L50)

**Section sources**
- [internal/llm/prompt/coder.go](file://internal/llm/prompt/coder.go#L10-L40)

## Troubleshooting Template Rendering
When troubleshooting template rendering issues in Crush, developers should consider the following common problems and debugging strategies:

### Missing Template Content
If a template appears to be empty or incomplete, verify that:
- The `//go:embed` directive is correctly formatted
- The embedded file exists in the specified path
- The file is included in the build context

Use Go build tags if necessary to ensure the embed directive is processed correctly.

### Incorrect Provider Selection
If the wrong template is being used for a provider:
- Verify the provider string matches expected values
- Check for environment variable overrides (e.g., `CRUSH_CODER_V2`)
- Confirm the provider detection logic in the calling code

### Context Injection Issues
When context files are not being properly included:
- Verify file paths are correctly expanded (handling `~` and environment variables)
- Check that files exist and are readable
- Ensure duplicate files are not being filtered out by the case-insensitive tracking

Debugging should leverage the system's logging capabilities to trace the prompt generation process. The `GetPrompt` function call chain can be traced from the initial request through template selection to final composition, allowing developers to identify where issues occur.

**Section sources**
- [internal/llm/prompt/prompt.go](file://internal/llm/prompt/prompt.go#L80-L130)
- [internal/llm/prompt/coder.go](file://internal/llm/prompt/coder.go#L30-L40)

## Performance Implications and Optimization
The prompt system has several performance implications that should be considered when working with large codebases or complex prompts:

### Token Usage Optimization
Large prompts consume valuable context window space, reducing the tokens available for conversation history and tool responses. To optimize token usage:

- Limit context file inclusion to only essential files
- Use the `contextFiles` parameter selectively rather than including entire directories
- Consider file size when selecting context files
- Use summarization techniques for large files

### Template Size Management
The embedded template approach trades runtime file access for increased binary size. While this improves reliability, it means that template changes require recompilation. For development, consider using external template loading, switching to embedded templates only for production builds.

### Context Processing Efficiency
The `processContextPaths` function uses goroutines to process multiple paths concurrently, improving performance when dealing with multiple context files. However, this parallelism should be monitored to avoid excessive resource consumption:

```go
func processContextPaths(workDir string, paths []string) string {
    var wg sync.WaitGroup
    resultCh := make(chan string)
    processedFiles := csync.NewMap[string, bool]()
    
    // Process each path in a goroutine
    for _, path := range paths {
        wg.Add(1)
        go func(p string) {
            defer wg.Done()
            // Process path...
        }(path)
    }
    // ...
}
```

For very large codebases, consider implementing rate limiting or batch processing to prevent resource exhaustion.

### Caching Strategies
Currently, the system does not implement caching for processed context files. For frequently accessed files, consider implementing a cache layer that stores processed file content to avoid repeated disk I/O.

The system's design prioritizes correctness and reliability over raw performance, but these optimization strategies can be applied when working with particularly large codebases or when latency becomes a concern.

**Section sources**
- [internal/llm/prompt/prompt.go](file://internal/llm/prompt/prompt.go#L80-L130)
- [internal/llm/prompt/coder.go](file://internal/llm/prompt/coder.go#L50-L90)
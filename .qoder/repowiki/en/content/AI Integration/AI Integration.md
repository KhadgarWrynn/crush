# AI Integration

<cite>
**Referenced Files in This Document**   
- [provider.go](file://internal/llm/provider/provider.go#L1-L209)
- [anthropic.go](file://internal/llm/provider/anthropic.go)
- [azure.go](file://internal/llm/provider/azure.go)
- [bedrock.go](file://internal/llm/provider/bedrock.go)
- [gemini.go](file://internal/llm/provider/gemini.go)
- [openai.go](file://internal/llm/provider/openai.go)
- [vertexai.go](file://internal/llm/provider/vertexai.go)
- [prompt.go](file://internal/llm/prompt/prompt.go#L1-L154)
- [initialize.go](file://internal/llm/prompt/initialize.go#L1-L11)
- [coder.go](file://internal/llm/prompt/coder.go)
- [summarizer.go](file://internal/llm/prompt/summarizer.go)
- [title.go](file://internal/llm/prompt/title.go)
- [v2.md](file://internal/llm/prompt/v2.md)
- [anthropic.md](file://internal/llm/prompt/anthropic.md)
- [openai.md](file://internal/llm/prompt/openai.md)
- [gemini.md](file://internal/llm/prompt/gemini.md)
- [init.md](file://internal/llm/prompt/init.md)
- [summarize.md](file://internal/llm/prompt/summarize.md)
- [title.md](file://internal/llm/prompt/title.md)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Provider Interface and Implementation](#provider-interface-and-implementation)
4. [Model Selection and Fallback Strategies](#model-selection-and-fallback-strategies)
5. [Prompt Templating System](#prompt-templating-system)
6. [Context Window and Token Management](#context-window-and-token-management)
7. [API Key and Rate Limiting](#api-key-and-rate-limiting)
8. [Agent-Specific Prompt Customization](#agent-specific-prompt-customization)
9. [Prompt Loading and Runtime Composition](#prompt-loading-and-runtime-composition)
10. [Cost Tracking and Usage Monitoring](#cost-tracking-and-usage-monitoring)
11. [Extending with New Providers](#extending-with-new-providers)
12. [Conclusion](#conclusion)

## Introduction
This document provides a comprehensive overview of the AI integration within the Crush application, focusing on its multi-provider LLM architecture. The system supports multiple LLM providers including OpenAI, Anthropic, Gemini, Azure, Bedrock, and VertexAI through a unified interface. It features dynamic prompt templating, context-aware message processing, and robust configuration management. The design emphasizes flexibility, extensibility, and performance while maintaining clean separation of concerns across components.

## Project Structure
The LLM-related functionality is organized under the `internal/llm` directory with three main subdirectories:
- `agent`: Contains agent logic and tool integrations
- `prompt`: Houses prompt templates and generation logic
- `provider`: Implements provider-specific clients and interfaces

This modular structure enables independent evolution of prompt engineering, provider integration, and agent behavior.

```mermaid
graph TD
subgraph "LLM Module"
Prompt[prompt/]
Provider[provider/]
Tools[tools/]
Agent[agent/]
end
Prompt --> |Provides templates| Provider
Agent --> |Uses tools| Tools
Provider --> |Streams responses| Agent
Prompt --> |Customizes prompts| Agent
```

**Diagram sources**
- [provider.go](file://internal/llm/provider/provider.go#L1-L209)
- [prompt.go](file://internal/llm/prompt/prompt.go#L1-L154)

**Section sources**
- [provider.go](file://internal/llm/provider/provider.go#L1-L209)
- [prompt.go](file://internal/llm/prompt/prompt.go#L1-L154)

## Provider Interface and Implementation

The core abstraction for LLM providers is defined by the `Provider` interface in `provider.go`, which standardizes interaction across different services. This interface enables consistent handling of both synchronous and streaming responses regardless of the underlying provider.

### Provider Interface Definition
```go
type Provider interface {
    SendMessages(ctx context.Context, messages []message.Message, tools []tools.BaseTool) (*ProviderResponse, error)
    StreamResponse(ctx context.Context, messages []message.Message, tools []tools.BaseTool) <-chan ProviderEvent
    Model() catwalk.Model
}
```

Key components:
- **SendMessages**: Synchronous request-response pattern
- **StreamResponse**: Streaming interface for real-time response handling
- **Model**: Returns metadata about the active model configuration

### Supported Providers
The system currently supports six major LLM providers:
- OpenAI
- Anthropic
- Google Gemini
- AWS Bedrock
- Microsoft Azure
- Google VertexAI

Each provider is implemented as a specialized client that adheres to the `ProviderClient` interface and integrates with the generic `baseProvider` wrapper.

```mermaid
classDiagram
class Provider {
<<interface>>
+SendMessages(ctx, messages, tools) *ProviderResponse, error
+StreamResponse(ctx, messages, tools) <-chan ProviderEvent
+Model() catwalk.Model
}
class ProviderClient {
<<interface>>
+send(ctx, messages, tools) *ProviderResponse, error
+stream(ctx, messages, tools) <-chan ProviderEvent
+Model() catwalk.Model
}
class baseProvider {
-options providerClientOptions
-client ProviderClient
+SendMessages()
+StreamResponse()
+Model()
+cleanMessages()
}
class OpenAIClient
class AnthropicClient
class GeminiClient
class BedrockClient
class AzureClient
class VertexAIClient
Provider <|-- baseProvider
ProviderClient <|-- OpenAIClient
ProviderClient <|-- AnthropicClient
ProviderClient <|-- GeminiClient
ProviderClient <|-- BedrockClient
ProviderClient <|-- AzureClient
ProviderClient <|-- VertexAIClient
baseProvider o-- ProviderClient
note right of baseProvider
Generic wrapper that handles
message cleaning and delegates
to concrete client implementations
end note
```

**Diagram sources**
- [provider.go](file://internal/llm/provider/provider.go#L1-L209)

**Section sources**
- [provider.go](file://internal/llm/provider/provider.go#L1-L209)

## Model Selection and Fallback Strategies

Model selection is managed through configuration-driven type resolution using the `SelectedModelType` enum from the config package. The system uses a factory pattern in the `NewProvider` function to instantiate the appropriate provider client based on the configuration type.

### Model Resolution Logic
```go
switch cfg.Type {
case catwalk.TypeAnthropic:
    return &baseProvider[AnthropicClient]{...}
case catwalk.TypeOpenAI:
    return &baseProvider[OpenAIClient]{...}
// ... other cases
}
```

The `providerClientOptions` struct contains configuration options that influence model behavior:
- `modelType`: Explicit model type selection
- `maxTokens`: Output token limit
- `disableCache`: Cache control for providers that support it
- `systemMessage`: Override for system-level instructions
- `extraHeaders`, `extraBody`, `extraParams`: Provider-specific extensions

### Fallback Strategy
While the current implementation does not include automatic provider fallback, the interface design allows for easy extension. A potential fallback mechanism could be implemented by:
1. Creating a `FallbackProvider` that wraps multiple providers
2. Attempting requests in priority order
3. Handling provider-specific errors and retrying with alternatives

The event-based streaming model (`ProviderEvent`) already supports graceful error handling through the `EventError` type, which can be leveraged for fallback decisions.

**Section sources**
- [provider.go](file://internal/llm/provider/provider.go#L1-L209)

## Prompt Templating System

The prompt system uses a versioned, provider-aware template architecture that combines static Markdown files with dynamic Go-based composition.

### Template Structure
Templates are stored as `.md` files in `internal/llm/prompt/`:
- `v2.md`: Base template version
- `init.md`: Initialization prompt
- `openai.md`, `anthropic.md`, `gemini.md`: Provider-specific variations
- `summarize.md`, `title.md`: Purpose-specific templates

### Template Loading Mechanism
The `initialize.go` file uses Go embed to package the `init.md` template:

```go
//go:embed init.md
var initPrompt []byte

func Initialize() string {
    return string(initPrompt)
}
```

This ensures templates are compiled into the binary for reliable deployment.

### Provider-Specific Variations
The system supports provider-specific prompt variations through conditional loading in functions like `CoderPrompt()`, `TitlePrompt()`, etc. When a provider-specific template exists (e.g., `anthropic.md`), it can be selected based on the current provider.

```mermaid
flowchart TD
Start([GetPrompt]) --> CheckID{"PromptID?"}
CheckID --> |PromptCoder| LoadCoder["Load Coder Template"]
CheckID --> |PromptTitle| LoadTitle["Load Title Template"]
CheckID --> |PromptSummarizer| LoadSummarizer["Load Summarizer Template"]
CheckID --> |Default| UseDefault["Use Default Prompt"]
LoadCoder --> CheckProvider{"Provider Specific?"}
LoadTitle --> CheckProvider
LoadSummarizer --> CheckProvider
CheckProvider --> |Yes| LoadProvider["Load Provider-Specific Template"]
CheckProvider --> |No| LoadBase["Load Base Template (v2.md)"]
LoadProvider --> Compose["Compose Final Prompt"]
LoadBase --> Compose
UseDefault --> Compose
Compose --> Return["Return Final Prompt String"]
```

**Diagram sources**
- [prompt.go](file://internal/llm/prompt/prompt.go#L1-L154)
- [initialize.go](file://internal/llm/prompt/initialize.go#L1-L11)

**Section sources**
- [prompt.go](file://internal/llm/prompt/prompt.go#L1-L154)
- [initialize.go](file://internal/llm/prompt/initialize.go#L1-L11)
- [v2.md](file://internal/llm/prompt/v2.md)
- [anthropic.md](file://internal/llm/prompt/anthropic.md)
- [openai.md](file://internal/llm/prompt/openai.md)
- [gemini.md](file://internal/llm/prompt/gemini.md)

## Context Window and Token Management

The system handles context window constraints through several mechanisms:

### Message Cleaning
The `cleanMessages` method in `baseProvider` removes empty messages before sending requests:

```go
func (p *baseProvider[C]) cleanMessages(messages []message.Message) (cleaned []message.Message) {
    for _, msg := range messages {
        if len(msg.Parts) == 0 {
            continue
        }
        cleaned = append(cleaned, msg)
    }
    return
}
```

This prevents wasted tokens on empty content.

### Token Usage Tracking
The `TokenUsage` struct captures detailed token metrics:

```go
type TokenUsage struct {
    InputTokens         int64
    OutputTokens        int64
    CacheCreationTokens int64
    CacheReadTokens     int64
}
```

These metrics are returned in the `ProviderResponse` and can be used for:
- Cost calculation
- Rate limit management
- Performance monitoring
- Context window optimization

### Maximum Token Configuration
Providers can set `maxTokens` via `WithMaxTokens()` option, which helps prevent responses that exceed model limits or user expectations.

**Section sources**
- [provider.go](file://internal/llm/provider/provider.go#L1-L209)

## API Key and Rate Limiting

### API Key Management
The system uses a secure API key resolution mechanism:

```go
resolvedAPIKey, err := config.Get().Resolve(cfg.APIKey)
```

This allows API keys to be specified as:
- Direct values
- Environment variables (e.g., `$OPENAI_API_KEY`)
- Other configuration references

The `PushPopCrushEnv()` function creates an isolated environment for key resolution, preventing interference with other processes.

### Rate Limiting Considerations
While explicit rate limiting is not implemented in the provider layer, the architecture supports it through:
- Context cancellation for request timeouts
- Configurable retry limits (`maxRetries = 8`)
- Event streaming for progressive response handling

External rate limiting should be handled at the configuration or infrastructure level, with provider-specific settings available via `extraHeaders` and `extraParams`.

**Section sources**
- [provider.go](file://internal/llm/provider/provider.go#L1-L209)

## Agent-Specific Prompt Customization

Specialized prompts are generated for different agent roles through dedicated functions in the prompt package.

### Coder Agent
The `CoderPrompt()` function (implemented in `coder.go`) generates development-focused prompts that include:
- Code context from specified files
- Programming best practices
- Syntax requirements

### Summarizer Agent
The `SummarizerPrompt()` function (in `summarizer.go`) creates concise summarization instructions optimized for extracting key information from conversations or documents.

### Title Generation Agent
The `TitlePrompt()` function (in `title.go`) produces prompts designed to generate descriptive session titles based on conversation content.

### Context Injection
The `processContextPaths` function dynamically injects file contents into prompts:

```go
func processContextPaths(workDir string, paths []string) string
```

This enables agents to reference relevant code or documentation directly in their prompts, enhancing response quality and relevance.

```mermaid
sequenceDiagram
participant User
participant Agent
participant Prompt
participant FileSystem
User->>Agent : Request code assistance
Agent->>Prompt : GetPrompt(PromptCoder, "openai", ["main.go", "config/"])
Prompt->>Prompt : expandPath("main.go")
Prompt->>Prompt : processContextPaths(workingDir, ["main.go", "config/"])
Prompt->>FileSystem : ReadFile("main.go")
Prompt->>FileSystem : WalkDir("config/")
FileSystem-->>Prompt : File contents
Prompt-->>Agent : Composed prompt with context
Agent->>Provider : SendMessages(with prompt context)
Provider-->>Agent : Response
Agent-->>User : Answer with code context
```

**Diagram sources**
- [prompt.go](file://internal/llm/prompt/prompt.go#L1-L154)
- [coder.go](file://internal/llm/prompt/coder.go)
- [summarizer.go](file://internal/llm/prompt/summarizer.go)
- [title.go](file://internal/llm/prompt/title.go)

**Section sources**
- [prompt.go](file://internal/llm/prompt/prompt.go#L1-L154)
- [coder.go](file://internal/llm/prompt/coder.go)
- [summarizer.go](file://internal/llm/prompt/summarizer.go)
- [title.go](file://internal/llm/prompt/title.go)

## Prompt Loading and Runtime Composition

Prompts are composed at runtime through a layered approach that combines:
- Base templates
- Provider-specific variations
- Dynamic context injection
- Role-specific instructions

### Composition Workflow
1. Determine prompt ID (coder, title, summarizer, etc.)
2. Select base template (`v2.md` or purpose-specific `.md`)
3. Apply provider-specific modifications if available
4. Inject context from specified file paths
5. Return final prompt string

The `GetPrompt` function orchestrates this process:

```go
func GetPrompt(promptID PromptID, provider string, contextPaths ...string) string
```

Parameters:
- `promptID`: Purpose of the prompt
- `provider`: Current LLM provider
- `contextPaths`: File/directory paths to include in context

Context paths support:
- Relative and absolute paths
- Home directory expansion (`~/`)
- Environment variable expansion (`$VAR`)

### Performance Optimization
The system uses concurrent processing for context gathering:

```go
var wg sync.WaitGroup
var resultCh = make(chan string)
```

Multiple goroutines process different paths simultaneously, improving performance when loading large context directories.

**Section sources**
- [prompt.go](file://internal/llm/prompt/prompt.go#L1-L154)

## Cost Tracking and Usage Monitoring

### Token-Based Cost Calculation
The `TokenUsage` struct provides the foundation for cost tracking:

```go
type TokenUsage struct {
    InputTokens  int64
    OutputTokens int64
    // Provider-specific caching metrics
    CacheCreationTokens int64
    CacheReadTokens     int64
}
```

These values can be mapped to provider pricing models to calculate:
- Per-request costs
- Session totals
- Monthly estimates

### Usage Monitoring
The event streaming system enables real-time usage monitoring:

```go
type ProviderEvent struct {
    Type EventType
    Usage TokenUsage
    // ... other fields
}
```

Consumers can track:
- Token accumulation over time
- Response latency
- Error rates
- Tool usage patterns

### Implementation Recommendations
For production cost tracking, implement:
1. A usage collector that aggregates `TokenUsage` data
2. Periodic reporting to analytics systems
3. Budget alerting based on usage thresholds
4. Provider comparison based on cost/performance

**Section sources**
- [provider.go](file://internal/llm/provider/provider.go#L1-L209)

## Extending with New Providers

Adding new LLM providers follows a consistent pattern:

### Implementation Steps
1. Create a new client struct implementing `ProviderClient`
2. Implement `send()` and `stream()` methods
3. Implement `Model()` method
4. Add case to `NewProvider` switch statement
5. Create provider-specific prompt templates (optional)

### Interface Requirements
The new provider must implement:
- HTTP client configuration
- Authentication handling
- Request/response serialization
- Error mapping
- Streaming protocol support

### Example: Adding a New Provider
```go
// 1. Define client
type NewProviderClient struct {
    options providerClientOptions
}

// 2. Implement methods
func (c *NewProviderClient) send(ctx context.Context, messages []message.Message, tools []tools.BaseTool) (*ProviderResponse, error) {
    // Implementation
}

func (c *NewProviderClient) stream(ctx context.Context, messages []message.Message, tools []tools.BaseTool) <-chan ProviderEvent {
    // Implementation
}

func (c *NewProviderClient) Model() catwalk.Model {
    return c.options.model(c.options.modelType)
}

// 3. Register in NewProvider
case catwalk.TypeNewProvider:
    return &baseProvider[NewProviderClient]{
        options: clientOptions,
        client:  &NewProviderClient{options: clientOptions},
    }, nil
```

The `baseProvider` wrapper handles common functionality like message cleaning, reducing implementation burden.

**Section sources**
- [provider.go](file://internal/llm/provider/provider.go#L1-L209)

## Conclusion
The Crush AI integration presents a robust, extensible architecture for multi-provider LLM interactions. Its clean separation of concerns between provider interfaces, prompt management, and agent logic enables flexible configuration and easy extension. The system effectively handles key challenges including context management, token tracking, and secure credential handling. By leveraging Go's interface system and embedding capabilities, it achieves both type safety and configuration flexibility. Future enhancements could include automatic provider fallback, advanced cost optimization, and enhanced prompt versioning capabilities.
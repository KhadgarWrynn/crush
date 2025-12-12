# AI Providers

<cite>
**Referenced Files in This Document**   
- [provider.go](file://internal/llm/provider/provider.go)
- [openai.go](file://internal/llm/provider/openai.go)
- [anthropic.go](file://internal/llm/provider/anthropic.go)
- [gemini.go](file://internal/llm/provider/gemini.go)
- [azure.go](file://internal/llm/provider/azure.go)
- [bedrock.go](file://internal/llm/provider/bedrock.go)
- [vertexai.go](file://internal/llm/provider/vertexai.go)
- [openai_test.go](file://internal/llm/provider/openai_test.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Provider Interface Definition](#provider-interface-definition)
3. [Core Provider Implementation Pattern](#core-provider-implementation-pattern)
4. [Concrete Provider Implementations](#concrete-provider-implementations)
5. [Initialization and Configuration](#initialization-and-configuration)
6. [API Endpoint and Authentication](#api-endpoint-and-authentication)
7. [Request/Response Normalization](#requestresponse-normalization)
8. [Error Handling and Retry Logic](#error-handling-and-retry-logic)
9. [Fallback and Resilience](#fallback-and-resilience)
10. [Adding New Providers](#adding-new-providers)
11. [Testing Strategies](#testing-strategies)

## Introduction
The AI provider system in Crush enables integration with multiple large language model (LLM) services through a unified interface. This document details the architecture, implementation, and usage patterns for the provider system, focusing on how different LLM platforms are abstracted behind a common API. The design supports extensibility, resilience, and consistent behavior across providers while accommodating platform-specific features and requirements.

## Provider Interface Definition

The core abstraction for all LLM providers is defined in `provider.go`. This interface standardizes interaction with diverse AI services, enabling consistent client code regardless of the underlying provider.

```mermaid
classDiagram
class Provider {
<<interface>>
+SendMessages(ctx, messages, tools) *ProviderResponse, error
+StreamResponse(ctx, messages, tools) <-chan ProviderEvent
+Model() catwalk.Model
}
class ProviderResponse {
+Content string
+ToolCalls []message.ToolCall
+Usage TokenUsage
+FinishReason message.FinishReason
}
class ProviderEvent {
+Type EventType
+Content string
+Thinking string
+Signature string
+Response *ProviderResponse
+ToolCall *message.ToolCall
+Error error
}
class TokenUsage {
+InputTokens int64
+OutputTokens int64
+CacheCreationTokens int64
+CacheReadTokens int64
}
Provider <|-- baseProvider
```

**Diagram sources**
- [provider.go](file://internal/llm/provider/provider.go#L55-L61)

**Section sources**
- [provider.go](file://internal/llm/provider/provider.go#L55-L61)

### Interface Methods
The `Provider` interface defines three essential methods:

- **SendMessages**: Synchronous method that sends a message sequence and returns a complete response
- **StreamResponse**: Asynchronous method that returns a channel for streaming response events
- **Model**: Returns metadata about the configured model

### Event System
The provider system uses an event-driven architecture for streaming responses, with events defined by the `EventType` enum:

- `EventContentStart`: Content generation begins
- `EventContentDelta`: Partial content received
- `EventContentStop`: Content generation ends
- `EventToolUseStart`: Tool call begins
- `EventToolUseDelta`: Partial tool call data received
- `EventToolUseStop`: Tool call completes
- `EventThinkingDelta`: Reasoning/thinking content received
- `EventSignatureDelta`: Signature content received
- `EventComplete`: Response completed successfully
- `EventError`: Error occurred during processing
- `EventWarning`: Warning message

## Core Provider Implementation Pattern

The system uses a base provider pattern to share common functionality across implementations. The `baseProvider` struct wraps provider-specific clients and handles message preprocessing.

```mermaid
classDiagram
class baseProvider[C ProviderClient] {
+options providerClientOptions
+client C
+SendMessages(ctx, messages, tools) *ProviderResponse, error
+StreamResponse(ctx, messages, tools) <-chan ProviderEvent
+Model() catwalk.Model
+cleanMessages(messages) []message.Message
}
class providerClientOptions {
+baseURL string
+config config.ProviderConfig
+apiKey string
+modelType config.SelectedModelType
+model func(config.SelectedModelType) catwalk.Model
+disableCache bool
+systemMessage string
+systemPromptPrefix string
+maxTokens int64
+extraHeaders map[string]string
+extraBody map[string]any
+extraParams map[string]string
}
class ProviderClient {
<<interface>>
+send(ctx, messages, tools) *ProviderResponse, error
+stream(ctx, messages, tools) <-chan ProviderEvent
+Model() catwalk.Model
}
baseProvider --> ProviderClient : "uses"
baseProvider --> providerClientOptions : "config"
```

**Diagram sources**
- [provider.go](file://internal/llm/provider/provider.go#L120-L155)

**Section sources**
- [provider.go](file://internal/llm/provider/provider.go#L120-L155)

### Base Provider Functionality
The `baseProvider` implements shared logic:

- **Message Cleaning**: Removes empty messages before processing
- **Request Routing**: Delegates to the underlying client implementation
- **Interface Compliance**: Provides the standard Provider interface

### Configuration Options
Provider clients are configured through functional options that modify `providerClientOptions`:

- `WithModel`: Specifies the model type to use
- `WithDisableCache`: Disables token caching
- `WithSystemMessage`: Sets the system message
- `WithMaxTokens`: Overrides maximum token count

## Concrete Provider Implementations

Each LLM provider implements the `ProviderClient` interface with platform-specific adaptations.

### OpenAI Implementation

The OpenAI provider (`openai.go`) integrates with the OpenAI API and compatible services like OpenRouter.

```mermaid
classDiagram
class openaiClient {
+providerOptions providerClientOptions
+client openai.Client
+send(ctx, messages, tools) *ProviderResponse, error
+stream(ctx, messages, tools) <-chan ProviderEvent
+Model() catwalk.Model
+convertMessages(messages) []openai.ChatCompletionMessageParamUnion
+convertTools(tools) []openai.ChatCompletionToolParam
+preparedParams(messages, tools) openai.ChatCompletionNewParams
+shouldRetry(attempts, err) bool, int64, error
}
class OpenAIClient {
<<interface>>
+ProviderClient
}
openaiClient --> OpenAIClient : "implements"
```

**Diagram sources**
- [openai.go](file://internal/llm/provider/openai.go#L30-L32)

**Section sources**
- [openai.go](file://internal/llm/provider/openai.go#L30-L570)

#### Key Features
- **Message Conversion**: Transforms internal message format to OpenAI's chat completion format
- **Tool Support**: Maps tools to function calling format
- **Streaming**: Handles Server-Sent Events (SSE) with proper error handling
- **Retry Logic**: Implements exponential backoff with jitter for rate limits
- **Caching**: Supports ephemeral caching for Anthropic models on OpenRouter

#### Authentication
Uses API key authentication with support for:
- Standard `X-API-Key` header
- `Authorization: Bearer` header
- Custom headers via configuration

### Anthropic Implementation

The Anthropic provider (`anthropic.go`) supports direct Anthropic API, AWS Bedrock, and Google Vertex AI.

```mermaid
classDiagram
class anthropicClient {
+providerOptions providerClientOptions
+tp AnthropicClientType
+client anthropic.Client
+adjustedMaxTokens int
+send(ctx, messages, tools) *ProviderResponse, error
+stream(ctx, messages, tools) <-chan ProviderEvent
+Model() catwalk.Model
+convertMessages(messages) []anthropic.MessageParam
+convertTools(tools) []anthropic.ToolUnionParam
+preparedMessages(messages, tools) anthropic.MessageNewParams
+shouldRetry(attempts, err) bool, int64, error
+handleContextLimitError(apiErr) int, bool
}
class AnthropicClient {
<<interface>>
+ProviderClient
}
anthropicClient --> AnthropicClient : "implements"
```

**Diagram sources**
- [anthropic.go](file://internal/llm/provider/anthropic.go#L54-L56)

**Section sources**
- [anthropic.go](file://internal/llm/provider/anthropic.go#L54-L588)

#### Key Features
- **Multiple Deployment Options**: Supports normal API, Bedrock, and Vertex AI
- **Thinking Support**: Handles interleaved thinking with beta header
- **Context Management**: Automatically adjusts `max_tokens` when context limit exceeded
- **Caching**: Implements ephemeral caching for system messages and recent content

#### Authentication
Supports multiple authentication methods:
- Standard `X-API-Key` header
- AWS credentials for Bedrock (via default config loading)
- Google authentication for Vertex AI
- Custom headers

### Gemini Implementation

The Gemini provider (`gemini.go`) integrates with Google's Gemini API.

```mermaid
classDiagram
class geminiClient {
+providerOptions providerClientOptions
+client *genai.Client
+send(ctx, messages, tools) *ProviderResponse, error
+stream(ctx, messages, tools) <-chan ProviderEvent
+Model() catwalk.Model
+convertMessages(messages) []*genai.Content
+convertTools(tools) []*genai.Tool
+shouldRetry(attempts, err) bool, int64, error
}
class GeminiClient {
<<interface>>
+ProviderClient
}
geminiClient --> GeminiClient : "implements"
```

**Diagram sources**
- [gemini.go](file://internal/llm/provider/gemini.go#L29-L31)

**Section sources**
- [gemini.go](file://internal/llm/provider/gemini.go#L29-L563)

#### Key Features
- **Chat Session Management**: Uses Gemini's chat session abstraction
- **System Instructions**: Supports system message via `SystemInstruction`
- **Streaming**: Implements proper stream handling with retry logic
- **Schema Conversion**: Translates JSON schema to Gemini's format

#### Authentication
Uses API key authentication with Google's client library.

### Azure Implementation

The Azure provider (`azure.go`) is a thin wrapper around the OpenAI client with Azure-specific configuration.

```mermaid
classDiagram
class azureClient {
+*openaiClient
}
class AzureClient {
<<interface>>
+ProviderClient
}
azureClient --> openaiClient : "extends"
azureClient --> AzureClient : "implements"
```

**Diagram sources**
- [azure.go](file://internal/llm/provider/azure.go#L15-L17)

**Section sources**
- [azure.go](file://internal/llm/provider/azure.go#L15-L40)

#### Key Features
- **Azure SDK Integration**: Uses OpenAI's Azure client options
- **API Versioning**: Configurable API version via `extraParams`
- **Endpoint Configuration**: Uses Azure endpoint format

### Bedrock Implementation

The Bedrock provider (`bedrock.go`) acts as a factory for AWS Bedrock services.

```mermaid
classDiagram
class bedrockClient {
+providerOptions providerClientOptions
+childProvider ProviderClient
+send(ctx, messages, tools) *ProviderResponse, error
+stream(ctx, messages, tools) <-chan ProviderEvent
+Model() catwalk.Model
}
class BedrockClient {
<<interface>>
+ProviderClient
}
bedrockClient --> BedrockClient : "implements"
bedrockClient --> AnthropicClient : "delegates to"
```

**Diagram sources**
- [bedrock.go](file://internal/llm/provider/bedrock.go#L20-L22)

**Section sources**
- [bedrock.go](file://internal/llm/provider/bedrock.go#L20-L94)

#### Key Features
- **Model-Based Routing**: Routes to Anthropic client for Claude models
- **Region Prefixing**: Adds region prefix to model names
- **Caching Disabled**: Disables caching for Bedrock

### VertexAI Implementation

The VertexAI provider (`vertexai.go`) supports both Gemini and Anthropic models on Google Cloud.

```mermaid
classDiagram
class VertexAIClient {
<<interface>>
+ProviderClient
}
VertexAIClient --> geminiClient : "returns"
VertexAIClient --> anthropicClient : "returns"
```

**Diagram sources**
- [vertexai.go](file://internal/llm/provider/vertexai.go#L15-L15)

**Section sources**
- [vertexai.go](file://internal/llm/provider/vertexai.go#L15-L41)

#### Key Features
- **Model Detection**: Routes to appropriate client based on model name
- **Project/Location Configuration**: Uses `extraParams` for Google Cloud configuration
- **Dual Support**: Handles both Gemini and Anthropic models

## Initialization and Configuration

Providers are created through a factory function `NewProvider` that uses configuration-driven instantiation.

```mermaid
flowchart TD
Start([NewProvider]) --> ResolveAPIKey["Resolve API Key"]
ResolveAPIKey --> ResolveExtraHeaders["Resolve Extra Headers"]
ResolveExtraHeaders --> CreateOptions["Create providerClientOptions"]
CreateOptions --> DetermineType{"Provider Type?"}
DetermineType --> |Anthropic| CreateAnthropic["Create baseProvider[AnthropicClient]"]
DetermineType --> |OpenAI| CreateOpenAI["Create baseProvider[OpenAIClient]"]
DetermineType --> |Gemini| CreateGemini["Create baseProvider[GeminiClient]"]
DetermineType --> |Bedrock| CreateBedrock["Create baseProvider[BedrockClient]"]
DetermineType --> |Azure| CreateAzure["Create baseProvider[AzureClient]"]
DetermineType --> |VertexAI| CreateVertexAI["Create baseProvider[VertexAIClient]"]
CreateAnthropic --> Return
CreateOpenAI --> Return
CreateGemini --> Return
CreateBedrock --> Return
CreateAzure --> Return
CreateVertexAI --> Return
Return([Return Provider])
```

**Diagram sources**
- [provider.go](file://internal/llm/provider/provider.go#L157-L208)

**Section sources**
- [provider.go](file://internal/llm/provider/provider.go#L157-L208)

### Configuration Structure
The provider configuration uses `config.ProviderConfig` with these key fields:

- **Type**: Provider type (anthropic, openai, gemini, bedrock, azure, vertexai)
- **ID**: Provider identifier
- **APIKey**: Authentication credential
- **BaseURL**: Custom endpoint URL
- **ExtraHeaders**: Additional HTTP headers
- **ExtraBody**: Additional request body fields
- **ExtraParams**: Provider-specific parameters
- **SystemPromptPrefix**: Prefix for system messages
- **Model**: Model selection

### Region and Endpoint Customization
Provider-specific customization is handled through `extraParams`:

- **Azure**: `apiVersion` for API version
- **Bedrock**: `region` for AWS region
- **VertexAI**: `project` and `location` for Google Cloud
- **Anthropic (Vertex)**: `project` and `location`

## API Endpoint and Authentication

Each provider handles authentication and endpoint configuration according to platform requirements.

### Authentication Mechanisms
| Provider | Authentication Method | Header | Notes |
|---------|----------------------|--------|-------|
| OpenAI | API Key | `Authorization: Bearer` or custom header | Supports OpenRouter |
| Anthropic | API Key | `x-api-key` or `Authorization` | Detects Bearer token format |
| Gemini | API Key | `Authorization: Bearer` | Uses Google client library |
| Azure | API Key | `api-key` | Azure-specific header |
| Bedrock | AWS Credentials | AWS SigV4 | Uses default credential chain |
| VertexAI | Google Auth | OAuth 2.0 | Uses application default credentials |

### Endpoint Configuration
Endpoints can be customized through:

- **BaseURL**: Overrides default API endpoint
- **Region/Location**: Provider-specific geographic configuration
- **API Version**: Version-specific endpoints (Azure)

## Request/Response Normalization

The system normalizes diverse provider APIs into a consistent interface.

### Request Format Differences
| Provider | Message Format | Tool Format | System Message |
|---------|---------------|------------|----------------|
| OpenAI | Chat completion messages | Function calling | System message role |
| Anthropic | Messages with content blocks | Tool definitions | System parameter |
| Gemini | Content with parts | Function declarations | System instruction |
| Bedrock | Anthropic format | Anthropic format | Anthropic format |
| Azure | OpenAI format | OpenAI format | OpenAI format |
| VertexAI | Gemini/Anthropic format | Gemini/Anthropic format | Gemini/Anthropic format |

### Normalization Strategy
The system uses adapter pattern to normalize requests:

1. **Message Conversion**: Each provider converts `message.Message` to platform format
2. **Tool Conversion**: Tools are mapped to provider-specific tool formats
3. **Response Parsing**: Responses are parsed into `ProviderResponse`
4. **Event Translation**: Streaming events are translated to standard events

### Model Naming Conventions
| Provider | Model Format | Example |
|---------|------------|---------|
| OpenAI | `model-name` | `gpt-4o` |
| Anthropic | `model-name` | `claude-3-5-sonnet-20241022` |
| Gemini | `gemini-pro` | `gemini-1.5-pro` |
| Bedrock | `region.model-name` | `us.anthropic.claude-3-5-sonnet-20241022` |
| Azure | `deployment-name` | `gpt-4o-production` |
| VertexAI | `model-name` | `gemini-1.5-pro` or `claude-3-5-sonnet@20241022` |

## Error Handling and Retry Logic

The system implements comprehensive error handling with retry strategies.

```mermaid
sequenceDiagram
participant Client
participant Provider
participant API
Client->>Provider : SendMessages()
Provider->>API : API Request
API-->>Provider : 429 Rate Limit
Provider->>Provider : shouldRetry()
Provider->>Provider : Calculate backoff
Provider->>Provider : Wait (exponential backoff)
Provider->>API : Retry Request
API-->>Provider : Success
Provider-->>Client : ProviderResponse
```

**Diagram sources**
- [openai.go](file://internal/llm/provider/openai.go#L440-L500)
- [anthropic.go](file://internal/llm/provider/anthropic.go#L480-L530)
- [gemini.go](file://internal/llm/provider/gemini.go#L480-L510)

**Section sources**
- [openai.go](file://internal/llm/provider/openai.go#L440-L500)
- [anthropic.go](file://internal/llm/provider/anthropic.go#L480-L530)
- [gemini.go](file://internal/llm/provider/gemini.go#L480-L510)

### Common Error Types
- **Network Failures**: Handle connection issues and timeouts
- **Rate Limits**: Implement retry logic with exponential backoff
- **Invalid Responses**: Handle malformed or empty responses
- **Authentication Errors**: Refresh API keys and retry
- **Context Limits**: Adjust parameters and retry

### Retry Strategy
All providers implement similar retry logic:

- **Maximum Retries**: 8 attempts
- **Exponential Backoff**: 2000ms * 2^(n-1) with 20% jitter
- **Retry Headers**: Honor `Retry-After` header when present
- **Token Refresh**: Automatically refresh expired API keys

### Provider-Specific Error Handling
- **OpenAI**: Handles empty choices array that could cause panics
- **Anthropic**: Parses context limit errors and adjusts `max_tokens`
- **Gemini**: Detects rate limit messages in error text

## Fallback and Resilience

The system handles provider outages through retry mechanisms and graceful degradation.

### Resilience Features
- **Automatic Retries**: Failed requests are retried with backoff
- **Context Preservation**: Message state is preserved across retries
- **Error Propagation**: Final errors are returned after retries exhausted
- **Stream Recovery**: Streaming connections are re-established

### Outage Handling
When a provider is unavailable:

1. **Immediate Retry**: First retry after short delay
2. **Exponential Backoff**: Subsequent retries with increasing delays
3. **Final Failure**: After 8 attempts, error is returned to client
4. **Client Notification**: Error event is sent through stream

## Adding New Providers

New providers can be added by implementing the `ProviderClient` interface and registering in the factory.

### Implementation Steps
1. **Create Client Struct**: Implement `ProviderClient` interface
2. **Implement Methods**: `send`, `stream`, and `Model`
3. **Handle Configuration**: Use `providerClientOptions`
4. **Add to Factory**: Register in `NewProvider` switch statement

### Example: Adding a New Provider
```go
type customClient struct {
    providerOptions providerClientOptions
    client          *custom.API
}

func newCustomClient(opts providerClientOptions) ProviderClient {
    return &customClient{
        providerOptions: opts,
        client:          custom.NewClient(opts.apiKey, opts.baseURL),
    }
}

func (c *customClient) send(ctx context.Context, messages []message.Message, tools []tools.BaseTool) (*ProviderResponse, error) {
    // Implementation
}

func (c *customClient) stream(ctx context.Context, messages []message.Message, tools []tools.BaseTool) <-chan ProviderEvent {
    // Implementation
}

func (c *customClient) Model() catwalk.Model {
    return c.providerOptions.model(c.providerOptions.modelType)
}
```

Then register in `NewProvider`:
```go
case catwalk.TypeCustom:
    return &baseProvider[customClient]{
        options: clientOptions,
        client:  newCustomClient(clientOptions),
    }, nil
```

## Testing Strategies

The system includes comprehensive testing, with `openai_test.go` providing a model for provider testing.

```mermaid
sequenceDiagram
participant Test
participant MockServer
participant Client
Test->>MockServer : Start server with test behavior
Test->>Client : Create client with mock URL
Test->>Client : Call stream() with test messages
Client->>MockServer : Send request
MockServer-->>Client : Return empty choices chunk
Client-->>Test : Emit events (no panic)
Test->>Test : Verify no panic and proper error handling
```

**Diagram sources**
- [openai_test.go](file://internal/llm/provider/openai_test.go#L30-L90)

**Section sources**
- [openai_test.go](file://internal/llm/provider/openai_test.go#L30-L90)

### Key Testing Approaches
- **Mock Servers**: Test HTTP behavior with `httptest`
- **Edge Cases**: Test empty responses, network errors
- **Stream Handling**: Verify event processing
- **Panic Prevention**: Ensure robust error handling
- **Configuration Testing**: Test various option combinations

### Test Coverage
The OpenAI test demonstrates testing for:
- Empty choices in streaming responses
- Proper error event emission
- No panics on malformed responses
- Event channel closure
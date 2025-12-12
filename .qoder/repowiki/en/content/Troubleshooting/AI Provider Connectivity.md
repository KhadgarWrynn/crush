# AI Provider Connectivity

<cite>
**Referenced Files in This Document**   
- [crush.json](file://crush.json)
- [config.go](file://internal/config/config.go)
- [provider.go](file://internal/config/provider.go)
- [openai.go](file://internal/llm/provider/openai.go)
- [anthropic.go](file://internal/llm/provider/anthropic.go)
- [gemini.go](file://internal/llm/provider/gemini.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Configuration Management](#configuration-management)
3. [Authentication and API Key Handling](#authentication-and-api-key-handling)
4. [Error Handling and Retry Mechanisms](#error-handling-and-retry-mechanisms)
5. [Provider-Specific Implementation Details](#provider-specific-implementation-details)
6. [Debugging and Logging](#debugging-and-logging)
7. [Troubleshooting Guide](#troubleshooting-guide)

## Introduction
This document provides comprehensive guidance on diagnosing and resolving AI provider connectivity and authentication issues in the Crush application. It covers common problems such as invalid API keys, rate limiting, network timeouts, and model unavailability for supported providers including OpenAI, Anthropic, Gemini, and others. The document explains configuration verification, error response interpretation, troubleshooting procedures, and debugging techniques to ensure reliable AI provider connectivity.

## Configuration Management

The Crush application manages AI provider configurations through a combination of JSON configuration files and environment variables. The primary configuration file `crush.json` contains provider settings that are merged with system defaults and environment variables during initialization.

Provider configurations are defined using the `ProviderConfig` struct which includes essential fields such as ID, name, base URL, API type, and API key. The configuration system supports variable resolution, allowing environment variables to be referenced in configuration values using the `$VAR_NAME` syntax.

The application loads provider configurations from multiple sources following a specific priority order:
1. Project-level `crush.json` file
2. Global configuration file in the user's config directory
3. Environment variables
4. Default provider configurations

When initializing, the application checks for required credentials for specific providers. For example, Vertex AI requires `VERTEXAI_PROJECT` and `VERTEXAI_LOCATION` environment variables, while AWS Bedrock requires AWS credentials to be available through standard AWS credential sources.

```mermaid
graph TD
A[Application Start] --> B[Load crush.json]
B --> C[Load Global Config]
C --> D[Resolve Environment Variables]
D --> E[Validate Provider Credentials]
E --> F{Credentials Valid?}
F --> |Yes| G[Initialize Providers]
F --> |No| H[Skip Provider with Warning]
G --> I[Cache Provider Data]
H --> I
```

**Diagram sources**
- [config.go](file://internal/config/config.go#L239-L264)
- [load.go](file://internal/config/load.go#L67-L72)
- [init.go](file://internal/config/init.go#L22-L28)

**Section sources**
- [config.go](file://internal/config/config.go#L69-L96)
- [load.go](file://internal/config/load.go#L178-L190)

## Authentication and API Key Handling

Authentication with AI providers is managed through API keys configured in the provider configuration. The application supports multiple authentication methods depending on the provider type and configuration.

For OpenAI-compatible APIs, the application uses Bearer token authentication by default, setting the API key in the `Authorization` header as `Bearer <api_key>`. For Anthropic APIs, the application uses the `x-api-key` header. Gemini APIs include the API key as a query parameter in the request URL.

The application implements dynamic API key resolution, allowing keys to be specified as environment variable references (e.g., `$OPENAI_API_KEY`) or direct values. When a 401 Unauthorized error is encountered, the application automatically attempts to refresh the API key by re-resolving the configured key value.

```mermaid
sequenceDiagram
participant App as Application
participant Config as Config System
participant Provider as AI Provider
participant Env as Environment
App->>Config : Request provider configuration
Config->>Env : Resolve API key variable
Env-->>Config : Return resolved key
Config-->>App : Return configuration with key
App->>Provider : Send API request
Provider-->>App : 401 Unauthorized
App->>Config : Refresh API key
Config->>Env : Re-resolve API key
Env-->>Config : Return refreshed key
Config-->>App : Return updated configuration
App->>Provider : Retry request with new key
Provider-->>App : 200 OK with response
```

**Diagram sources**
- [openai.go](file://internal/llm/provider/openai.go#L40-L65)
- [anthropic.go](file://internal/llm/provider/anthropic.go#L53-L108)
- [gemini.go](file://internal/llm/provider/gemini.go#L41-L54)

**Section sources**
- [openai.go](file://internal/llm/provider/openai.go#L40-L65)
- [anthropic.go](file://internal/llm/provider/anthropic.go#L53-L108)
- [gemini.go](file://internal/llm/provider/gemini.go#L41-L54)

## Error Handling and Retry Mechanisms

The application implements comprehensive error handling and retry mechanisms to handle transient failures and rate limiting from AI providers. Each provider client includes a `shouldRetry` method that determines whether a failed request should be retried.

For rate limiting (HTTP 429), the application implements exponential backoff with jitter, starting with a 2-second delay and doubling with each retry attempt up to a maximum of 8 retries. The application also respects the `Retry-After` header when present in the response, using its value to determine the retry delay.

When a 401 Unauthorized error occurs, the application attempts to refresh the API key by re-resolving the configured key value before retrying the request. This handles cases where API keys have been rotated or expired.

For context limit exceeded errors with Anthropic models, the application implements a specialized handler that parses the error message to determine the appropriate `max_tokens` adjustment, reducing the value to fit within the context window with a 1000-token buffer.

```mermaid
flowchart TD
A[API Request] --> B{Success?}
B --> |Yes| C[Return Response]
B --> |No| D[Analyze Error]
D --> E{Error Type?}
E --> |Rate Limit| F[Calculate Retry Delay]
E --> |Unauthorized| G[Refresh API Key]
E --> |Context Limit| H[Adjust max_tokens]
E --> |Other Error| I[Return Error]
F --> J[Wait and Retry]
G --> J
H --> J
J --> K{Max Retries Reached?}
K --> |No| A
K --> |Yes| L[Return Final Error]
```

**Diagram sources**
- [openai.go](file://internal/llm/provider/openai.go#L488-L534)
- [anthropic.go](file://internal/llm/provider/anthropic.go#L482-L527)
- [gemini.go](file://internal/llm/provider/gemini.go#L415-L455)

**Section sources**
- [openai.go](file://internal/llm/provider/openai.go#L488-L534)
- [anthropic.go](file://internal/llm/provider/anthropic.go#L482-L527)
- [gemini.go](file://internal/llm/provider/gemini.go#L415-L455)

## Provider-Specific Implementation Details

### OpenAI Provider
The OpenAI provider client uses the official OpenAI Go SDK to communicate with OpenAI-compatible APIs. It supports standard OpenAI endpoints as well as compatible services like OpenRouter. The client handles request construction, including message conversion, tool calling, and parameter preparation according to the OpenAI API specification.

```mermaid
classDiagram
class OpenAIClient {
+send(ctx, messages, tools) *ProviderResponse
+stream(ctx, messages, tools) <-chan ProviderEvent
+Model() catwalk.Model
}
class openaiClient {
-providerOptions providerClientOptions
-client openai.Client
}
OpenAIClient <|-- openaiClient
openaiClient --> openai.Client : "uses"
```

**Diagram sources**
- [openai.go](file://internal/llm/provider/openai.go#L31-L37)

### Anthropic Provider
The Anthropic provider client supports multiple Anthropic API variants including standard Anthropic, AWS Bedrock, and Google Vertex AI. It uses the official Anthropic Go SDK with appropriate configuration for each variant. The client handles specialized features like thinking mode and cache control for Anthropic models.

```mermaid
classDiagram
class AnthropicClient {
+send(ctx, messages, tools) *ProviderResponse
+stream(ctx, messages, tools) <-chan ProviderEvent
+Model() catwalk.Model
}
class anthropicClient {
-providerOptions providerClientOptions
-tp AnthropicClientType
-client anthropic.Client
-adjustedMaxTokens int
}
AnthropicClient <|-- anthropicClient
anthropicClient --> anthropic.Client : "uses"
```

**Diagram sources**
- [anthropic.go](file://internal/llm/provider/anthropic.go#L36-L51)

### Gemini Provider
The Gemini provider client uses the Google Generative AI Go SDK to communicate with the Gemini API. It supports both standard Gemini API and Vertex AI variants. The client handles request construction, including message history management and tool calling according to the Gemini API specification.

```mermaid
classDiagram
class GeminiClient {
+send(ctx, messages, tools) *ProviderResponse
+stream(ctx, messages, tools) <-chan ProviderEvent
+Model() catwalk.Model
}
class geminiClient {
-providerOptions providerClientOptions
-client *genai.Client
}
GeminiClient <|-- geminiClient
geminiClient --> genai.Client : "uses"
```

**Diagram sources**
- [gemini.go](file://internal/llm/provider/gemini.go#L28-L39)

## Debugging and Logging

The application provides comprehensive debugging and logging capabilities to diagnose connectivity issues. When debug mode is enabled, HTTP client logging is activated, capturing request and response details including headers, bodies, and timing information.

Debug logging can be enabled by setting the `debug` option in the configuration or by setting the `CRUSH_DEBUG` environment variable. This enables detailed logging of provider interactions, including API requests, responses, and error conditions.

The application also implements provider-specific logging for debugging purposes. For example, when an API key starts with "Bearer ", a debug message is logged to indicate that the key will be used directly in the Authorization header rather than being wrapped in "Bearer ".

```mermaid
flowchart TD
A[Enable Debug Mode] --> B{Debug Enabled?}
B --> |Yes| C[Initialize Debug HTTP Client]
B --> |No| D[Use Standard HTTP Client]
C --> E[Log All HTTP Requests]
D --> F[Send Requests Without Logging]
E --> G[Include Headers and Bodies]
G --> H[Log Request Timing]
H --> I[Log Response Status and Body]
```

**Diagram sources**
- [config.go](file://internal/config/config.go#L142-L143)
- [openai.go](file://internal/llm/provider/openai.go#L52-L55)
- [anthropic.go](file://internal/llm/provider/anthropic.go#L89-L92)
- [gemini.go](file://internal/llm/provider/gemini.go#L47-L49)

**Section sources**
- [config.go](file://internal/config/config.go#L142-L143)
- [log.go](file://internal/log/log.go#L1-L10)

## Troubleshooting Guide

### Common Issues and Solutions

**Invalid API Keys**
- Verify the API key is correctly configured in `crush.json` or environment variables
- Check for typos or extra whitespace in the key
- Ensure the key has the required permissions for the requested operations
- Test the key directly with the provider's API using curl

**Rate Limiting**
- Check your provider's rate limit quotas and usage
- Implement request batching to reduce the number of API calls
- Consider upgrading your plan for higher rate limits
- Monitor the `Retry-After` header in responses to understand reset times

**Network Timeouts**
- Verify network connectivity to the provider's API endpoint
- Check for firewall or proxy restrictions
- Increase timeout settings if supported by the provider
- Test connectivity using standard network tools like ping and curl

**Model Unavailability**
- Verify the requested model is available in your provider account
- Check for regional availability restrictions
- Ensure your account has access to the specific model
- Consult the provider's documentation for model availability

### Testing API Connectivity

To test connectivity with AI providers, use the following curl commands:

**OpenAI:**
```bash
curl https://api.openai.com/v1/models \
  -H "Authorization: Bearer $OPENAI_API_KEY"
```

**Anthropic:**
```bash
curl https://api.anthropic.com/v1/models \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01"
```

**Gemini:**
```bash
curl "https://generativelanguage.googleapis.com/v1beta/models?key=$GEMINI_API_KEY"
```

### Configuration Verification

Verify your provider configuration in `crush.json` follows the correct structure:

```json
{
  "providers": {
    "openai": {
      "api_key": "$OPENAI_API_KEY",
      "base_url": "https://api.openai.com/v1",
      "type": "openai"
    }
  },
  "models": {
    "large": {
      "model": "gpt-4o",
      "provider": "openai"
    }
  }
}
```

Ensure environment variables are properly set:
```bash
export OPENAI_API_KEY="your-api-key-here"
export ANTHROPIC_API_KEY="your-api-key-here"
export GEMINI_API_KEY="your-api-key-here"
```

**Section sources**
- [crush.json](file://crush.json)
- [config.go](file://internal/config/config.go#L239-L264)
- [provider.go](file://internal/config/provider.go#L47-L62)
# Provider Configuration

<cite>
**Referenced Files in This Document**   
- [crush.json](file://crush.json)
- [config.go](file://internal/config/config.go)
- [provider.go](file://internal/config/provider.go)
- [load.go](file://internal/config/load.go)
- [resolve.go](file://internal/config/resolve.go)
- [provider.go](file://internal/llm/provider/provider.go)
- [README.md](file://README.md)
</cite>

## Table of Contents
1. [Provider Configuration Overview](#provider-configuration-overview)
2. [Defining AI Providers in crush.json](#defining-ai-providers-in-crushjson)
3. [Provider Configuration Fields](#provider-configuration-fields)
4. [Environment Variable Resolution](#environment-variable-resolution)
5. [Provider Initialization and Validation](#provider-initialization-and-validation)
6. [Request Routing and Authentication](#request-routing-and-authentication)
7. [Common Configuration Issues](#common-configuration-issues)
8. [Best Practices for Credential Management](#best-practices-for-credential-management)

## Provider Configuration Overview

Crush supports multiple AI providers through a flexible configuration system that allows users to define and manage various LLM services. The configuration is stored in `crush.json` and enables integration with OpenAI, Anthropic, Gemini, Azure, Bedrock, VertexAI, and other OpenAI-compatible APIs. Providers are configured via the `providers` object in the JSON configuration, where each provider entry contains essential connection details, authentication credentials, and model specifications.

The system automatically handles environment variable resolution, credential validation, and provider initialization during startup. It supports both known providers (those with built-in integrations) and custom providers (OpenAI/Anthropic-compatible APIs). The configuration system also implements fallback mechanisms and load balancing across available providers based on model preferences and availability.

**Section sources**
- [config.go](file://internal/config/config.go#L237-L267)
- [README.md](file://README.md#L247-L439)

## Defining AI Providers in crush.json

AI providers are defined in the `crush.json` configuration file using the `providers` object. Each provider is identified by a unique key and contains configuration details specific to that service. The configuration supports both official providers and custom endpoints that implement OpenAI or Anthropic API compatibility.

For official providers, minimal configuration is often required as default endpoints and authentication methods are pre-configured. For custom providers, users must specify the base URL and API key. The following example demonstrates configuring a custom Deepseek provider using the OpenAI-compatible API:

```json
{
  "$schema": "https://charm.land/crush.json",
  "providers": {
    "deepseek": {
      "type": "openai",
      "base_url": "https://api.deepseek.com/v1",
      "api_key": "$DEEPSEEK_API_KEY",
      "models": [
        {
          "id": "deepseek-chat",
          "name": "Deepseek V3",
          "cost_per_1m_in": 0.27,
          "cost_per_1m_out": 1.1,
          "cost_per_1m_in_cached": 0.07,
          "cost_per_1m_out_cached": 1.1,
          "context_window": 64000,
          "default_max_tokens": 5000
        }
      ]
    }
  }
}
```

Local models running through services like Ollama or LM Studio can also be configured using the OpenAI-compatible interface:

```json
{
  "providers": {
    "ollama": {
      "name": "Ollama",
      "base_url": "http://localhost:11434/v1/",
      "type": "openai",
      "models": [
        {
          "name": "Qwen 3 30B",
          "id": "qwen3:30b",
          "context_window": 256000,
          "default_max_tokens": 20000
        }
      ]
    }
  }
}
```

**Section sources**
- [crush.json](file://crush.json)
- [README.md](file://README.md#L247-L318)

## Provider Configuration Fields

The `ProviderConfig` struct defines all available configuration options for AI providers. Each provider configuration includes several key fields that control authentication, endpoint routing, and behavior customization.

### Required Fields

**:type**
Specifies the provider type which determines the API format and client implementation. Supported values include:
- `openai`: OpenAI and OpenAI-compatible APIs
- `anthropic`: Anthropic API format
- `gemini`: Google Gemini API
- `azure`: Azure OpenAI Service
- `bedrock`: Amazon Bedrock
- `vertexai`: Google Vertex AI

**:api_key**
The API key used for authentication with the provider. The value can reference environment variables using the `$VAR_NAME` syntax, which will be automatically resolved during configuration loading.

**:base_url**
The base URL for the provider's API endpoint. This is required for custom providers and can override the default endpoint for official providers.

**:models**
An array of model configurations available from this provider. Each model entry includes:
- `id`: The model identifier used in API requests
- `name`: Human-readable name for display purposes
- `context_window`: Maximum context length supported by the model
- `default_max_tokens`: Default maximum tokens for completions
- `cost_per_1m_in`: Cost per million input tokens
- `cost_per_1m_out`: Cost per million output tokens

### Optional Fields

**:name**
A human-readable name for the provider, used in UI elements and logs.

**:disable**
Boolean flag to disable the provider without removing its configuration.

**:system_prompt_prefix**
Custom prefix to add to system prompts for this provider.

**:extra_headers**
Additional HTTP headers to include in requests to the provider. This is useful for providers requiring specific authentication headers or API versions.

**:extra_body**
Additional fields to include in request bodies sent to the provider.

```go
type ProviderConfig struct {
	ID                 string            `json:"id,omitempty"`
	Name               string            `json:"name,omitempty"`
	BaseURL            string            `json:"base_url,omitempty"`
	Type               catwalk.Type      `json:"type,omitempty"`
	APIKey             string            `json:"api_key,omitempty"`
	Disable            bool              `json:"disable,omitempty"`
	SystemPromptPrefix string            `json:"system_prompt_prefix,omitempty"`
	ExtraHeaders       map[string]string `json:"extra_headers,omitempty"`
	ExtraBody          map[string]any    `json:"extra_body,omitempty"`
	ExtraParams        map[string]string `json:"-"`
	Models             []catwalk.Model   `json:"models,omitempty"`
}
```

**Section sources**
- [config.go](file://internal/config/config.go#L68-L95)

## Environment Variable Resolution

Crush automatically resolves environment variables in provider configurations through the `VariableResolver` interface. This allows sensitive credentials like API keys to be stored securely in environment variables rather than in configuration files.

The system supports two types of variable resolution:
1. **Environment variables**: Referenced using `$VAR_NAME` syntax
2. **Shell command substitution**: Referenced using `$(command)` syntax

The `EnvironmentVariableResolver` implementation handles the resolution of environment variables. When a configuration value starts with `$`, the system extracts the variable name and retrieves its value from the environment. If the variable is not set or is empty, an error is returned.

```go
func (r *environmentVariableResolver) ResolveValue(value string) (string, error) {
	if !strings.HasPrefix(value, "$") {
		return value, nil
	}

	varName := strings.TrimPrefix(value, "$")
	resolvedValue := r.env.Get(varName)
	if resolvedValue == "" {
		return "", fmt.Errorf("environment variable %q not set", varName)
	}
	return resolvedValue, nil
}
```

For providers like Vertex AI, specific environment variables are required for authentication and configuration:
- `VERTEXAI_PROJECT`: Google Cloud project ID
- `VERTEXAI_LOCATION`: Google Cloud region

For Amazon Bedrock:
- `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`: AWS credentials
- `AWS_REGION` or `AWS_DEFAULT_REGION`: AWS region
- `AWS_PROFILE`: AWS profile name (optional)

The system validates the presence of these required environment variables during provider configuration and removes providers if credentials are missing.

**Section sources**
- [resolve.go](file://internal/config/resolve.go#L150-L175)
- [load.go](file://internal/config/load.go#L540-L587)

## Provider Initialization and Validation

Provider initialization occurs during application startup through the `configureProviders` method in the configuration loader. This process validates provider configurations, resolves environment variables, and prepares providers for use.

The initialization sequence:
1. Load known providers from the catwalk library
2. Process user-defined providers from configuration
3. Resolve environment variables in configuration values
4. Validate required fields (base_url, API key, models)
5. Merge custom configurations with known provider defaults
6. Apply provider-specific settings

```mermaid
flowchart TD
Start([Configuration Load]) --> LoadKnownProviders["Load Known Providers<br/>from catwalk"]
LoadKnownProviders --> ProcessUserProviders["Process User-Defined<br/>Providers"]
ProcessUserProviders --> ResolveVariables["Resolve Environment<br/>Variables"]
ResolveVariables --> ValidateFields["Validate Required Fields<br/>(base_url, API key, models)"]
ValidateFields --> MergeConfigs["Merge Custom Configurations<br/>with Defaults"]
MergeConfigs --> ApplySettings["Apply Provider-Specific<br/>Settings"]
ApplySettings --> Complete([Provider Initialization Complete])
```

**Diagram sources**
- [load.go](file://internal/config/load.go#L113-L168)
- [provider.go](file://internal/config/provider.go#L0-L55)

**Section sources**
- [load.go](file://internal/config/load.go#L113-L168)

Custom providers must meet specific validation criteria:
- Must have a `base_url` specified
- Must have at least one model defined
- Must use a supported provider type
- Cannot be disabled

If any of these conditions are not met, the provider is removed from the configuration. Known providers (like OpenAI, Anthropic) require valid API keys; if the API key cannot be resolved, the provider is also removed.

The system implements credential validation for cloud providers:
- Vertex AI providers are removed if `VERTEXAI_PROJECT` and `VERTEXAI_LOCATION` are not set
- Bedrock providers are removed if AWS credentials are not available

```go
func hasVertexCredentials(env env.Env) bool {
	hasProject := env.Get("VERTEXAI_PROJECT") != ""
	hasLocation := env.Get("VERTEXAI_LOCATION") != ""
	return hasProject && hasLocation
}

func hasAWSCredentials(env env.Env) bool {
	if env.Get("AWS_ACCESS_KEY_ID") != "" && env.Get("AWS_SECRET_ACCESS_KEY") != "" {
		return true
	}
	// Additional credential checks...
	return false
}
```

**Section sources**
- [load_test.go](file://internal/config/load_test.go#L489-L537)
- [load_test.go](file://internal/config/load_test.go#L716-L764)

## Request Routing and Authentication

Once initialized, providers handle API requests through the `Provider` interface in the LLM package. The system routes requests based on the selected model type (large/small) and configured provider preferences.

The `NewProvider` function creates provider clients with the necessary authentication and configuration:

```go
func NewProvider(cfg config.ProviderConfig, opts ...ProviderClientOption) (Provider, error) {
	restore := config.PushPopCrushEnv()
	defer restore()
	resolvedAPIKey, err := config.Get().Resolve(cfg.APIKey)
	if err != nil {
		return nil, fmt.Errorf("failed to resolve API key for provider %s: %w", cfg.ID, err)
	}

	// Resolve extra headers
	resolvedExtraHeaders := make(map[string]string)
	for key, value := range cfg.ExtraHeaders {
		resolvedValue, err := config.Get().Resolve(value)
		if err != nil {
			return nil, fmt.Errorf("failed to resolve extra header %s for provider %s: %w", key, cfg.ID, err)
		}
		resolvedExtraHeaders[key] = resolvedValue
	}

	clientOptions := providerClientOptions{
		baseURL:            cfg.BaseURL,
		config:             cfg,
		apiKey:             resolvedAPIKey,
		extraHeaders:       resolvedExtraHeaders,
		extraBody:          cfg.ExtraBody,
		extraParams:        cfg.ExtraParams,
		systemPromptPrefix: cfg.SystemPromptPrefix,
		model: func(tp config.SelectedModelType) catwalk.Model {
			return *config.Get().GetModelByType(tp)
		},
	}
	// Apply options...
	switch cfg.Type {
	case catwalk.TypeAnthropic:
		return &baseProvider[AnthropicClient]{/*...*/}, nil
	case catwalk.TypeOpenAI:
		return &baseProvider[OpenAIClient]{/*...*/}, nil
	// Additional provider types...
	}
	return nil, fmt.Errorf("provider not supported: %s", cfg.Type)
}
```

Authentication is handled differently based on provider type:
- **OpenAI/Azure**: Bearer token in `Authorization` header
- **Anthropic**: API key in `x-api-key` header
- **Gemini**: API key as query parameter
- **Bedrock**: AWS SigV4 signing
- **VertexAI**: Google OAuth 2.0

The system supports provider-specific headers through the `extra_headers` configuration field, allowing customization of authentication schemes or API versioning.

```mermaid
sequenceDiagram
participant Client as "Application"
participant Config as "Config Loader"
participant Provider as "Provider Client"
participant API as "LLM API"
Client->>Config : Load Configuration
Config->>Config : Resolve Environment Variables
Config->>Config : Validate Providers
Config->>Provider : Initialize Provider Client
Provider->>Provider : Set Authentication (API Key)
Provider->>Provider : Configure Headers
Provider->>Provider : Set Base URL
loop Request Processing
Client->>Provider : Send Messages
Provider->>API : Forward Request with Authentication
API-->>Provider : Return Response
Provider-->>Client : Process Response
end
```

**Diagram sources**
- [provider.go](file://internal/llm/provider/provider.go#L159-L207)
- [provider.go](file://internal/llm/provider/provider.go#L58-L101)

**Section sources**
- [provider.go](file://internal/llm/provider/provider.go#L159-L207)

## Common Configuration Issues

Several common issues can occur when configuring AI providers in Crush. Understanding these issues and their solutions helps ensure smooth operation.

### Invalid API Keys

When an API key cannot be resolved from environment variables, the provider is either:
- Removed from configuration (for known providers)
- Allowed to remain (for custom providers, assuming local/self-hosted)

Error message: `environment variable "VAR_NAME" not set`

Solution: Ensure the environment variable is set before starting Crush:
```bash
export OPENAI_API_KEY="your-key-here"
crush
```

### Missing Base URL

Custom providers require a `base_url` field. If omitted, the provider is removed from configuration.

Error message: `Skipping custom provider due to missing API endpoint`

Solution: Add the `base_url` field to your provider configuration:
```json
{
  "providers": {
    "custom": {
      "type": "openai",
      "base_url": "https://api.custom-ai.com/v1",
      "api_key": "$CUSTOM_API_KEY",
      "models": [{"id": "custom-model"}]
    }
  }
}
```

### Region-Specific Endpoints

Some providers require region-specific configuration:
- **Vertex AI**: Requires `VERTEXAI_PROJECT` and `VERTEXAI_LOCATION`
- **Amazon Bedrock**: Requires AWS region configuration

Solution: Set the required environment variables:
```bash
# Vertex AI
export VERTEXAI_PROJECT="my-project"
export VERTEXAI_LOCATION="us-central1"

# AWS Bedrock
export AWS_REGION="us-east-1"
export AWS_PROFILE="my-profile"
```

### Model Availability Constraints

Providers may have different model availability based on region, subscription, or API version. The configuration should only include models that are available in your account.

Solution: Verify model availability with the provider's documentation and update your configuration accordingly.

### Type Validation

Custom providers must use supported types (`openai`, `anthropic`, `gemini`, `azure`, `bedrock`, `vertexai`). Unsupported types are rejected.

Solution: Use a supported provider type in your configuration.

**Section sources**
- [load_test.go](file://internal/config/load_test.go#L489-L537)
- [load_test.go](file://internal/config/load_test.go#L534-L584)

## Best Practices for Credential Management

Proper credential management is essential for security and reliability when configuring AI providers.

### Use Environment Variables

Always store API keys in environment variables rather than hardcoding them in configuration files:

```json
{
  "providers": {
    "openai": {
      "api_key": "$OPENAI_API_KEY",
      "type": "openai"
    }
  }
}
```

Set the environment variable in your shell profile:
```bash
echo 'export OPENAI_API_KEY="your-key-here"' >> ~/.zshrc
source ~/.zshrc
```

### Secure Local Development

For local development with self-hosted models, consider using a `.env` file with proper file permissions:

```bash
# .env.local
OLLAMA_API_KEY="your-local-key"
```

Load the environment variables when starting Crush:
```bash
source .env.local && crush
```

Set restrictive permissions on credential files:
```bash
chmod 600 .env.local
```

### Credential Rotation

Implement a process for regular API key rotation:
1. Generate a new API key in the provider dashboard
2. Update your environment variables
3. Test the new configuration
4. Revoke the old API key

### Multiple Environment Support

Use different configuration profiles for development, staging, and production environments:

```bash
# Development
export OPENAI_API_KEY="$OPENAI_API_KEY_DEV"
crush

# Production
export OPENAI_API_KEY="$OPENAI_API_KEY_PROD"
crush
```

### Avoid Hardcoded Credentials

Never commit API keys to version control. Add configuration files containing credentials to your `.gitignore`:

```gitignore
# Ignore configuration files with credentials
crush.json
*.env
```

Use configuration templates for sharing:
```json
// crush.json.template
{
  "providers": {
    "openai": {
      "api_key": "$OPENAI_API_KEY",
      "type": "openai"
    }
  }
}
```

**Section sources**
- [resolve.go](file://internal/config/resolve.go#L150-L175)
- [README.md](file://README.md#L247-L439)
# Configuration API

<cite>
**Referenced Files in This Document**   
- [config.go](file://internal/config/config.go)
- [load.go](file://internal/config/load.go)
- [merge.go](file://internal/config/merge.go)
- [provider.go](file://internal/config/provider.go)
- [resolve.go](file://internal/config/resolve.go)
- [init.go](file://internal/config/init.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Config Structure](#config-structure)
3. [Configuration Loading Pipeline](#configuration-loading-pipeline)
4. [Provider Interface and Implementations](#provider-interface-and-implementations)
5. [Configuration Resolution and Precedence](#configuration-resolution-and-precedence)
6. [AI Provider Configuration](#ai-provider-configuration)
7. [Agent Configuration](#agent-configuration)
8. [LSP and MCP Configuration](#lsp-and-mcp-configuration)
9. [Security Settings](#security-settings)
10. [Programmatic Configuration Access](#programmatic-configuration-access)
11. [Schema Validation](#schema-validation)
12. [Hot-Reload and Event Propagation](#hot-reload-and-event-propagation)
13. [Error Handling](#error-handling)

## Introduction
The configuration system in the `internal/config/` package provides a comprehensive framework for managing application settings, AI provider configurations, agent behaviors, and security policies. This document details the API for interacting with the configuration system, covering the `Config` struct, its fields, accessors, validation logic, and the complete configuration lifecycle from loading to resolution.

**Section sources**
- [config.go](file://internal/config/config.go#L238-L263)
- [load.go](file://internal/config/load.go#L39-L91)

## Config Structure
The `Config` struct serves as the central configuration container, holding all application settings and provider configurations. It includes fields for AI providers, agents, LSP/MCP servers, and general options.

```mermaid
classDiagram
class Config {
+Schema string
+Models map[SelectedModelType]SelectedModel
+Providers *csync.Map[string, ProviderConfig]
+MCP MCPs
+LSP LSPs
+Options *Options
+Permissions *Permissions
+WorkingDir() string
+EnabledProviders() []ProviderConfig
+IsConfigured() bool
+GetModel(provider, model string) *catwalk.Model
+GetModelByType(modelType SelectedModelType) *catwalk.Model
+LargeModel() *catwalk.Model
+SmallModel() *catwalk.Model
+SetCompactMode(enabled bool) error
+Resolve(key string) (string, error)
+UpdatePreferredModel(modelType SelectedModelType, model SelectedModel) error
+SetConfigField(key string, value any) error
+SetProviderAPIKey(providerID, apiKey string) error
+Resolver() VariableResolver
}
class ProviderConfig {
+ID string
+Name string
+BaseURL string
+Type catwalk.Type
+APIKey string
+Disable bool
+SystemPromptPrefix string
+ExtraHeaders map[string]string
+ExtraBody map[string]any
+ExtraParams map[string]string
+Models []catwalk.Model
}
class SelectedModel {
+Model string
+Provider string
+ReasoningEffort string
+MaxTokens int64
+Think bool
}
class Options {
+ContextPaths []string
+TUI *TUIOptions
+Debug bool
+DebugLSP bool
+DisableAutoSummarize bool
+DataDirectory string
}
class TUIOptions {
+CompactMode bool
+DiffMode string
}
class Permissions {
+AllowedTools []string
+SkipRequests bool
}
class MCPConfig {
+Command string
+Env map[string]string
+Args []string
+Type MCPType
+URL string
+Disabled bool
+Timeout int
+Headers map[string]string
}
class LSPConfig {
+Disabled bool
+Command string
+Args []string
+Env map[string]string
+Options any
+FileTypes []string
}
class Agent {
+ID string
+Name string
+Description string
+Disabled bool
+Model SelectedModelType
+AllowedTools []string
+AllowedMCP map[string][]string
+AllowedLSP []string
+ContextPaths []string
}
Config --> ProviderConfig : "has many"
Config --> SelectedModel : "has many"
Config --> Options : "has"
Config --> Permissions : "has"
Config --> MCPConfig : "has many"
Config --> LSPConfig : "has many"
Config --> Agent : "has many"
Options --> TUIOptions : "has"
```

**Diagram sources **
- [config.go](file://internal/config/config.go#L238-L263)
- [config.go](file://internal/config/config.go#L68-L95)
- [config.go](file://internal/config/config.go#L50-L66)
- [config.go](file://internal/config/config.go#L139-L146)
- [config.go](file://internal/config/config.go#L128-L132)
- [config.go](file://internal/config/config.go#L134-L137)
- [config.go](file://internal/config/config.go#L106-L117)
- [config.go](file://internal/config/config.go#L119-L126)
- [config.go](file://internal/config/config.go#L210-L235)

**Section sources**
- [config.go](file://internal/config/config.go#L238-L263)

## Configuration Loading Pipeline
The configuration loading process follows a multi-step pipeline that reads configuration from various sources, merges them, and applies defaults and validations. The process begins with the `Load` function which orchestrates the entire configuration initialization.

```mermaid
flowchart TD
Start([Load Configuration]) --> ConfigPaths["Define Config Paths"]
ConfigPaths --> ReadFiles["Read Configuration Files"]
ReadFiles --> Merge["Merge Configuration Data"]
Merge --> LoadReader["Parse JSON Configuration"]
LoadReader --> SetDefaults["Apply Default Values"]
SetDefaults --> LoadProviders["Load Known Providers"]
LoadProviders --> ConfigureProviders["Configure Providers"]
ConfigureProviders --> ValidateModels["Configure Selected Models"]
ValidateModels --> SetupAgents["Setup Agents"]
SetupAgents --> ReturnConfig["Return Config Instance"]
subgraph "Config Paths"
ConfigPaths --> GlobalConfig["globalConfig()"]
ConfigPaths --> GlobalData["GlobalConfigData()"]
ConfigPaths --> WorkingDir["Working Directory .crush.json"]
ConfigPaths --> WorkingDirDot["Working Directory .crush.json"]
end
subgraph "Provider Configuration"
ConfigureProviders --> KnownProviders["Process Known Providers"]
ConfigureProviders --> CustomProviders["Validate Custom Providers"]
KnownProviders --> VertexAI["Handle Vertex AI Credentials"]
KnownProviders --> Azure["Handle Azure Endpoints"]
KnownProviders --> Bedrock["Handle Bedrock Credentials"]
CustomProviders --> ValidateBaseURL["Validate BaseURL"]
CustomProviders --> ValidateModels["Validate Models"]
CustomProviders --> ValidateType["Validate Provider Type"]
end
subgraph "Model Configuration"
ValidateModels --> DefaultSelection["defaultModelSelection()"]
ValidateModels --> UserSelection["Apply User Preferences"]
DefaultSelection --> KnownProvider["Use Known Provider Order"]
DefaultSelection --> EnabledProvider["Use First Enabled Provider"]
end
```

**Diagram sources **
- [load.go](file://internal/config/load.go#L39-L91)
- [load.go](file://internal/config/load.go#L511-L528)
- [load.go](file://internal/config/load.go#L530-L541)
- [load.go](file://internal/config/load.go#L121-L299)
- [load.go](file://internal/config/load.go#L375-L442)

**Section sources**
- [load.go](file://internal/config/load.go#L39-L91)

## Provider Interface and Implementations
The configuration system implements a provider-based architecture for managing AI services. The `ProviderClient` interface defines the contract for retrieving provider configurations, with implementations that handle both remote and cached provider data.

```mermaid
classDiagram
class ProviderClient {
<<interface>>
+GetProviders() []catwalk.Provider
}
class catwalkClient {
+GetProviders() []catwalk.Provider
}
class emptyProviderClient {
+GetProviders() []catwalk.Provider
}
class VariableResolver {
<<interface>>
+ResolveValue(value string) (string, error)
}
class shellVariableResolver {
+ResolveValue(value string) (string, error)
}
class environmentVariableResolver {
+ResolveValue(value string) (string, error)
}
ProviderClient <|-- catwalkClient
ProviderClient <|-- emptyProviderClient
VariableResolver <|-- shellVariableResolver
VariableResolver <|-- environmentVariableResolver
catwalkClient --> ProviderCache : "uses"
shellVariableResolver --> Shell : "uses"
shellVariableResolver --> Env : "uses"
environmentVariableResolver --> Env : "uses"
class ProviderCache {
+providerList []catwalk.Provider
+providerOnce sync.Once
+providerCacheFileData() string
+saveProvidersInCache(path, providers) error
+loadProvidersFromCache(path) []catwalk.Provider
+isCacheStale(path) bool
}
class Shell {
<<interface>>
+Exec(ctx, command) (stdout, stderr, err)
}
class Env {
<<interface>>
+Get(key) string
+Env() []string
}
```

**Diagram sources **
- [provider.go](file://internal/config/provider.go#L17-L19)
- [provider.go](file://internal/config/provider.go#L77-L82)
- [resolve.go](file://internal/config/resolve.go#L13-L14)
- [resolve.go](file://internal/config/resolve.go#L21-L23)
- [resolve.go](file://internal/config/resolve.go#L154-L155)
- [provider.go](file://internal/config/provider.go#L21-L24)
- [provider.go](file://internal/config/provider.go#L27-L45)
- [provider.go](file://internal/config/provider.go#L47-L62)
- [provider.go](file://internal/config/provider.go#L64-L74)
- [provider.go](file://internal/config/provider.go#L128-L134)
- [resolve.go](file://internal/config/resolve.go#L17-L19)
- [env.go](file://internal/env/env.go#L14-L16)

**Section sources**
- [provider.go](file://internal/config/provider.go#L17-L135)
- [resolve.go](file://internal/config/resolve.go#L13-L177)

## Configuration Resolution and Precedence
The configuration system implements a hierarchical resolution mechanism with clear precedence rules: file < environment < flags. The `VariableResolver` interface and its implementations handle the resolution of configuration values, supporting both environment variable substitution and command execution.

```mermaid
flowchart TD
Start["Configuration Value Resolution"] --> CheckFormat["Check Value Format"]
CheckFormat --> NoDollar{"Contains $?"}
NoDollar --> |No| ReturnOriginal["Return Original Value"]
NoDollar --> |Yes| CheckCommand["Check for $(command)"]
CheckCommand --> HasCommand{"Contains $(command)?"}
HasCommand --> |Yes| ExecuteCommand["Execute Command"]
ExecuteCommand --> ReadOutput["Read Command Output"]
ReadOutput --> TrimOutput["Trim Whitespace"]
TrimOutput --> ReplaceCommand["Replace $(command) with Output"]
ReplaceCommand --> ContinueResolution["Continue with Remaining String"]
HasCommand --> |No| CheckEnv["Check for $VAR or ${VAR}"]
CheckEnv --> HasEnv{"Contains $VAR or ${VAR}?"}
HasEnv --> |Yes| ExtractVarName["Extract Variable Name"]
ExtractVarName --> GetEnvValue["Get Environment Value"]
GetEnvValue --> CheckExists{"Variable Exists?"}
CheckExists --> |No| ReturnError["Return Error"]
CheckExists --> |Yes| ReplaceEnv["Replace Variable with Value"]
ReplaceEnv --> ContinueResolution
HasEnv --> |No| ReturnErrorFormat["Return Error: Invalid Format"]
ContinueResolution --> MoreSubstitutions{"More Substitutions?"}
MoreSubstitutions --> |Yes| CheckCommand
MoreSubstitutions --> |No| ReturnFinal["Return Final Value"]
ReturnOriginal --> End
ReturnFinal --> End
ReturnError --> End
ReturnErrorFormat --> End
style Start fill:#f9f,stroke:#333
style End fill:#f9f,stroke:#333
```

**Diagram sources **
- [resolve.go](file://internal/config/resolve.go#L37-L151)
- [resolve.go](file://internal/config/resolve.go#L164-L176)

**Section sources**
- [resolve.go](file://internal/config/resolve.go#L13-L177)

## AI Provider Configuration
The configuration system supports multiple AI providers with specific configuration requirements for each provider type. Providers are configured through the `Providers` field of the `Config` struct, with validation and credential handling specific to each provider.

### Provider Configuration Fields
The `ProviderConfig` struct contains the following fields for configuring AI providers:

| Field | Type | Description | Example |
|-------|------|-------------|-------|
| ID | string | Unique identifier for the provider | "openai" |
| Name | string | Human-readable name for the provider | "OpenAI" |
| BaseURL | string | Base URL for the provider's API | "https://api.openai.com/v1" |
| Type | catwalk.Type | Provider type that determines the API format | "openai", "anthropic", "gemini", "azure", "vertexai" |
| APIKey | string | API key for authentication with the provider | "$OPENAI_API_KEY" |
| Disable | bool | Whether this provider is disabled | false |
| SystemPromptPrefix | string | Custom prefix to add to system prompts for this provider | "You are a helpful assistant" |
| ExtraHeaders | map[string]string | Additional HTTP headers to send with requests | {"X-Custom-Header": "value"} |
| ExtraBody | map[string]any | Additional fields to include in request bodies | {"temperature": 0.7} |
| Models | []catwalk.Model | List of models available from this provider | [{"id": "gpt-4o", "name": "GPT-4 Turbo"}] |

### Provider-Specific Configuration
The configuration system handles provider-specific requirements during the provider configuration process:

- **Vertex AI**: Requires `VERTEXAI_PROJECT` and `VERTEXAI_LOCATION` environment variables
- **Azure**: Resolves API endpoint from environment variables and sets API version
- **Bedrock**: Requires AWS credentials and validates that models are Anthropic models
- **OpenAI/Anthropic/Gemini**: Validates API key and base URL availability

**Section sources**
- [config.go](file://internal/config/config.go#L68-L95)
- [load.go](file://internal/config/load.go#L121-L299)

## Agent Configuration
Agents are configured through the `Agents` field of the `Config` struct, with each agent having specific capabilities, tool access, and model preferences. The system provides two default agents: "coder" and "task".

### Agent Configuration Fields
The `Agent` struct contains the following fields for configuring agents:

| Field | Type | Description | Example |
|-------|------|-------------|-------|
| ID | string | Unique identifier for the agent | "coder" |
| Name | string | Human-readable name for the agent | "Coder" |
| Description | string | Description of the agent's purpose | "An agent that helps with executing coding tasks." |
| Disabled | bool | Whether this agent is disabled | false |
| Model | SelectedModelType | The model type to use for this agent | "large", "small" |
| AllowedTools | []string | List of tools that this agent can use | ["bash", "view", "grep"] |
| AllowedMCP | map[string][]string | MCP servers and their tools that this agent can use | {"github": ["search"]} |
| AllowedLSP | []string | LSP servers that this agent can use | ["gopls", "pyright"] |
| ContextPaths | []string | Paths to files containing context information for the agent | [".cursorrules", "CRUSH.md"] |

### Default Agents
The system configures two default agents during initialization:

- **Coder Agent**: Has access to all tools and uses the large model for coding tasks
- **Task Agent**: Has access to search and context tools, uses the large model for task completion

**Section sources**
- [config.go](file://internal/config/config.go#L210-L235)
- [config.go](file://internal/config/config.go#L417-L446)

## LSP and MCP Configuration
The configuration system supports Language Server Protocol (LSP) and Model Context Protocol (MCP) servers for enhanced code intelligence and tool integration.

### LSP Configuration
The `LSPConfig` struct contains the following fields for configuring LSP servers:

| Field | Type | Description | Example |
|------|------|-------------|-------|
| Disabled | bool | Whether this LSP server is disabled | false |
| Command | string | Command to execute for the LSP server | "gopls" |
| Args | []string | Arguments to pass to the LSP server command | ["-remote=auto"] |
| Env | map[string]string | Environment variables to set for the LSP server command | {"GOBIN": "/usr/local/go/bin"} |
| Options | any | LSP server-specific configuration options | {"hoverKind": "FullDocumentation"} |
| FileTypes | []string | File types this LSP server handles | ["go", "mod"] |

The system applies default file types for known LSP servers when not explicitly specified in the configuration.

### MCP Configuration
The `MCPConfig` struct contains the following fields for configuring MCP servers:

| Field | Type | Description | Example |
|------|------|-------------|-------|
| Command | string | Command to execute for stdio MCP servers | "npx" |
| Env | map[string]string | Environment variables to set for the MCP server | {"NODE_ENV": "production"} |
| Args | []string | Arguments to pass to the MCP server command | ["-g", "@modelcontextprotocol/server"] |
| Type | MCPType | Type of MCP connection | "stdio", "sse", "http" |
| URL | string | URL for HTTP or SSE MCP servers | "http://localhost:3000/mcp" |
| Disabled | bool | Whether this MCP server is disabled | false |
| Timeout | int | Timeout in seconds for MCP server connections | 30 |
| Headers | map[string]string | HTTP headers for HTTP/SSE MCP servers | {"Authorization": "Bearer token"} |

**Section sources**
- [config.go](file://internal/config/config.go#L119-L126)
- [config.go](file://internal/config/config.go#L106-L117)
- [load.go](file://internal/config/load.go#L344-L373)

## Security Settings
The configuration system includes security settings through the `Permissions` struct, which controls tool access and permission prompts.

### Permissions Configuration
The `Permissions` struct contains the following fields:

| Field | Type | Description | Example |
|------|------|-------------|-------|
| AllowedTools | []string | List of tools that don't require permission prompts | ["bash", "view"] |
| SkipRequests | bool | Automatically accept all permissions (YOLO mode) | false |

These settings allow users to pre-approve certain tools to avoid repeated permission prompts during agent operations.

**Section sources**
- [config.go](file://internal/config/config.go#L134-L137)

## Programmatic Configuration Access
The configuration system provides several methods for programmatic access and modification of configuration values.

### Configuration Access Methods
The `Config` struct provides the following methods for accessing configuration values:

| Method | Parameters | Return | Description |
|--------|----------|--------|-------------|
| GetModel | provider, model string | *catwalk.Model | Retrieves a specific model configuration |
| GetModelByType | modelType SelectedModelType | *catwalk.Model | Retrieves the model for a specific type (large/small) |
| LargeModel | - | *catwalk.Model | Retrieves the large model configuration |
| SmallModel | - | *catwalk.Model | Retrieves the small model configuration |
| GetProviderForModel | modelType SelectedModelType | *ProviderConfig | Retrieves the provider configuration for a specific model type |
| EnabledProviders | - | []ProviderConfig | Retrieves all enabled provider configurations |
| IsConfigured | - | bool | Checks if at least one provider is configured |

### Configuration Modification Methods
The `Config` struct provides the following methods for modifying configuration values:

| Method | Parameters | Return | Description |
|--------|----------|--------|-------------|
| SetConfigField | key string, value any | error | Sets a configuration field value and persists to file |
| SetProviderAPIKey | providerID, apiKey string | error | Sets the API key for a provider and updates configuration |
| UpdatePreferredModel | modelType SelectedModelType, model SelectedModel | error | Updates the preferred model for a model type |
| SetCompactMode | enabled bool | error | Sets the compact mode for the TUI interface |

**Section sources**
- [config.go](file://internal/config/config.go#L284-L293)
- [config.go](file://internal/config/config.go#L306-L312)
- [config.go](file://internal/config/config.go#L314-L320)
- [config.go](file://internal/config/config.go#L322-L328)
- [config.go](file://internal/config/config.go#L295-L304)
- [config.go](file://internal/config/config.go#L269-L277)
- [config.go](file://internal/config/config.go#L280-L282)
- [config.go](file://internal/config/config.go#L353-L372)
- [config.go](file://internal/config/config.go#L374-L415)
- [config.go](file://internal/config/config.go#L345-L351)
- [config.go](file://internal/config/config.go#L330-L336)

## Schema Validation
The configuration system uses JSON Schema for validation of configuration files. The schema is defined through JSON tags in the Go structs, with descriptions and examples provided for each field.

### Validation Process
The validation process occurs at multiple levels:

1. **File-level validation**: The configuration file is validated against the JSON Schema when loaded
2. **Provider validation**: Each provider configuration is validated during the configuration process
3. **Model validation**: Model configurations are validated to ensure they exist and are properly configured
4. **Credential validation**: Provider credentials are validated before the provider is enabled

The system also performs runtime validation through methods like `TestConnection` on `ProviderConfig`, which verifies that a provider can be reached with the given configuration.

**Section sources**
- [config.go](file://internal/config/config.go#L238-L263)
- [config.go](file://internal/config/config.go#L452-L501)

## Hot-Reload and Event Propagation
The configuration system supports hot-reload capabilities through the global configuration instance managed by an atomic pointer. When configuration changes occur, the new configuration is stored in the atomic pointer, making it immediately available to all components.

### Event Propagation
The system propagates configuration changes through the following mechanisms:

1. **Atomic pointer updates**: The global configuration instance is updated atomically, ensuring thread-safe access
2. **File monitoring**: Configuration files are monitored for changes, triggering reloads when modifications are detected
3. **Component reinitialization**: Components that depend on configuration values are reinitialized when the configuration changes

The `Init` function in `init.go` stores the configuration in a global atomic pointer, allowing for hot-reload capabilities across the application.

```mermaid
sequenceDiagram
participant FileWatcher
participant ConfigManager
participant GlobalStore
participant Components
FileWatcher->>ConfigManager : Detect file change
ConfigManager->>ConfigManager : Load new configuration
ConfigManager->>GlobalStore : Store new config (atomic)
GlobalStore->>Components : Notify of config change
Components->>Components : Reinitialize with new config
```

**Diagram sources **
- [init.go](file://internal/config/init.go#L21-L28)
- [init.go](file://internal/config/init.go#L31-L33)

**Section sources**
- [init.go](file://internal/config/init.go#L21-L33)

## Error Handling
The configuration system implements comprehensive error handling throughout the configuration lifecycle.

### Error Types
The system handles the following types of errors:

| Error Type | Description | Handling Strategy |
|-----------|-------------|-------------------|
| File I/O Errors | Errors reading or writing configuration files | Return wrapped errors with context |
| Validation Errors | Errors in configuration values or structure | Return descriptive errors with field information |
| Provider Errors | Errors configuring or connecting to providers | Log warnings and skip problematic providers |
| Resolution Errors | Errors resolving environment variables or commands | Return specific error messages about missing variables or failed commands |
| Merge Errors | Errors merging multiple configuration sources | Return errors with information about conflicting values |

### Error Propagation
Errors are propagated up the call stack with appropriate context, using Go's error wrapping to preserve the error chain. The system uses `fmt.Errorf` with the `%w` verb to wrap errors, allowing callers to inspect the underlying error if needed.

**Section sources**
- [load.go](file://internal/config/load.go#L39-L91)
- [load.go](file://internal/config/load.go#L121-L299)
- [resolve.go](file://internal/config/resolve.go#L37-L151)
- [config.go](file://internal/config/config.go#L353-L372)
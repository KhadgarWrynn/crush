# Configuration

<cite>
**Referenced Files in This Document**   
- [crush.json](file://crush.json)
- [schema.json](file://schema.json)
- [internal/config/config.go](file://internal/config/config.go)
- [internal/config/load.go](file://internal/config/load.go)
- [internal/config/merge.go](file://internal/config/merge.go)
- [internal/config/resolve.go](file://internal/config/resolve.go)
- [internal/env/env.go](file://internal/env/env.go)
</cite>

## Table of Contents
1. [Configuration](#configuration)
2. [Crush Configuration Structure](#crush-configuration-structure)
3. [Configuration Loading and Merging](#configuration-loading-and-merging)
4. [Environment Variable and Shell Resolution](#environment-variable-and-shell-resolution)
5. [Provider Configuration and Validation](#provider-configuration-and-validation)
6. [Model Selection and Agent Setup](#model-selection-and-agent-setup)
7. [LSP and MCP Configuration](#lsp-and-mcp-configuration)
8. [Advanced Configuration Patterns](#advanced-configuration-patterns)
9. [Troubleshooting Common Issues](#troubleshooting-common-issues)

## Crush Configuration Structure

The Crush configuration system is built around a hierarchical JSON-based structure defined in `crush.json` and validated against a JSON Schema in `schema.json`. The configuration supports multiple AI providers, model preferences, LSP integrations, and agent-specific settings.

The top-level structure of `crush.json` includes the following key components:

- **providers**: Configuration for AI providers such as OpenAI, Anthropic, Gemini, Azure, and VertexAI
- **models**: Model preferences for different model types (large/small)
- **lsp**: Language Server Protocol configurations
- **mcp**: Model Context Protocol server configurations
- **options**: General application options including TUI settings and debug flags
- **permissions**: Tool permission settings

Example `crush.json`:
```json
{
  "$schema": "https://charm.land/crush.json",
  "lsp": {
    "Go": {
      "command": "gopls"
    }
  }
}
```

The schema enforces strict typing and validation through `schema.json`, which defines the complete configuration structure with descriptions, defaults, and constraints for all fields.

**Section sources**
- [crush.json](file://crush.json)
- [schema.json](file://schema.json)

## Configuration Loading and Merging

Crush follows a hierarchical configuration loading process that merges settings from multiple sources in a specific order of precedence:

1. **Defaults**: Built-in default values
2. **System config**: Global configuration file
3. **User config**: Project-specific configuration
4. **Environment variables**: Resolved through shell variable substitution
5. **Command line flags**: Highest precedence

The `Load()` function in `load.go` orchestrates this process by searching for configuration files in the following order:

```go
func Load(workingDir, dataDir string, debug bool) (*Config, error) {
	configPaths := []string{
		globalConfig(),
		GlobalConfigData(),
		filepath.Join(workingDir, fmt.Sprintf("%s.json", appName)),
		filepath.Join(workingDir, fmt.Sprintf(".%s.json", appName)),
	}
	cfg, err := loadFromConfigPaths(configPaths)
	// ...
}
```

Configuration merging is handled by the `Merge()` function in `merge.go`, which combines multiple JSON sources:

```go
func Merge(data []io.Reader) (io.Reader, error) {
	got, err := jsons.Merge(data)
	if err != nil {
		return nil, err
	}
	return bytes.NewReader(got), nil
}
```

This merging strategy uses deep merging of JSON objects, where later configurations override earlier ones at the field level.

```mermaid
flowchart TD
A["Configuration Sources"] --> B["Global Config"]
A --> C["Project Config"]
A --> D["Environment Variables"]
A --> E["Command Line Flags"]
B --> F["Merge Process"]
C --> F
D --> F
E --> F
F --> G["Final Configuration"]
G --> H["Application Runtime"]
style A fill:#f9f,stroke:#333
style F fill:#bbf,stroke:#333,color:#fff
```

**Diagram sources**
- [internal/config/load.go](file://internal/config/load.go#L39-L91)
- [internal/config/merge.go](file://internal/config/merge.go#L1-L17)

**Section sources**
- [internal/config/load.go](file://internal/config/load.go#L39-L91)
- [internal/config/merge.go](file://internal/config/merge.go#L1-L17)

## Environment Variable and Shell Resolution

Crush supports dynamic value resolution through environment variables and shell command substitution. The `VariableResolver` interface in `resolve.go` handles this functionality:

```go
type VariableResolver interface {
	ResolveValue(value string) (string, error)
}
```

Two resolver implementations are available:
- `shellVariableResolver`: Supports both environment variables and command substitution
- `environmentVariableResolver`: Supports only environment variables

The resolver supports the following syntax:
- `$VAR` or `${VAR}`: Environment variable substitution
- `$(command)`: Shell command substitution

```go
func (r *shellVariableResolver) ResolveValue(value string) (string, error) {
	// Handle command substitution: $(command)
	// Handle environment variables: $VAR and ${VAR}
}
```

For example, an API key can be referenced as `$OPENAI_API_KEY` or retrieved from a command like `$(aws secretsmanager get-secret-value --secret-id openai-key --query SecretString --output text)`.

The resolver is integrated throughout the configuration system, allowing dynamic values in provider configurations, LSP settings, and MCP configurations.

**Section sources**
- [internal/config/resolve.go](file://internal/config/resolve.go#L1-L177)
- [internal/env/env.go](file://internal/env/env.go#L1-L59)

## Provider Configuration and Validation

AI provider configuration is managed through the `providers` field in the configuration. Each provider can be configured with:

- **id**: Unique identifier for the provider
- **name**: Human-readable name
- **base_url**: API endpoint URL
- **type**: Provider type (openai, anthropic, gemini, azure, vertexai)
- **api_key**: Authentication key (supports variable resolution)
- **disable**: Enable/disable flag
- **system_prompt_prefix**: Custom system prompt prefix
- **extra_headers**: Additional HTTP headers
- **extra_body**: Additional request body fields
- **models**: List of available models

The configuration system validates providers during loading and handles provider-specific requirements:

```go
func (c *Config) configureProviders(env env.Env, resolver VariableResolver, knownProviders []catwalk.Provider) error {
	// Handle specific providers that require additional configuration
	case catwalk.InferenceProviderVertexAI:
		if !hasVertexCredentials(env) {
			// Skip if credentials missing
		}
	case catwalk.InferenceProviderAzure:
		// Resolve endpoint and API version
	case catwalk.InferenceProviderBedrock:
		// Validate AWS credentials and region
}
```

Provider connections can be tested using the `TestConnection()` method:

```go
func (c *ProviderConfig) TestConnection(resolver VariableResolver) error {
	// Creates HTTP request to provider's models endpoint
	// Validates response status
}
```

**Section sources**
- [internal/config/config.go](file://internal/config/config.go#L100-L200)
- [internal/config/load.go](file://internal/config/load.go#L93-L200)

## Model Selection and Agent Setup

Crush supports model selection for different use cases through the `models` configuration field. Two model types are supported:
- **large**: For complex reasoning tasks
- **small**: For simple queries and fast responses

The `SelectedModel` struct defines model preferences:

```go
type SelectedModel struct {
	Model           string `json:"model"`
	Provider        string `json:"provider"`
	ReasoningEffort string `json:"reasoning_effort,omitempty"`
	MaxTokens       int64  `json:"max_tokens,omitempty"`
	Think           bool   `json:"think,omitempty"`
}
```

During configuration loading, Crush automatically selects default models based on available providers:

```go
func (c *Config) defaultModelSelection(knownProviders []catwalk.Provider) (largeModel SelectedModel, smallModel SelectedModel, err error) {
	// Use first enabled provider from known providers list
	// Fallback to first configured provider
}
```

The system also sets up default agents:
- **Coder agent**: For coding tasks, uses large model, all tools allowed
- **Task agent**: For research tasks, uses large model, restricted tool access

```go
func (c *Config) SetupAgents() {
	agents := map[string]Agent{
		"coder": {
			ID:          "coder",
			Name:        "Coder",
			Description: "An agent that helps with executing coding tasks.",
			Model:       SelectedModelTypeLarge,
		},
		"task": {
			ID:          "task",
			Name:        "Task",
			Description: "An agent that helps with searching for context and finding implementation details.",
			Model:       SelectedModelTypeLarge,
			AllowedTools: []string{
				"glob", "grep", "ls", "sourcegraph", "view",
			},
		},
	}
	c.Agents = agents
}
```

**Section sources**
- [internal/config/config.go](file://internal/config/config.go#L50-L100)
- [internal/config/load.go](file://internal/config/load.go#L202-L300)

## LSP and MCP Configuration

### LSP Configuration

Language Server Protocol (LSP) configurations are defined in the `lsp` field. Each LSP configuration includes:

- **command**: LSP server executable
- **args**: Command-line arguments
- **env**: Environment variables
- **options**: LSP-specific options
- **filetypes**: File extensions handled by the LSP

```go
type LSPConfig struct {
	Disabled  bool              `json:"enabled,omitempty"`
	Command   string            `json:"command"`
	Args      []string          `json:"args,omitempty"`
	Env       map[string]string `json:"env,omitempty"`
	Options   any               `json:"options,omitempty"`
	FileTypes []string          `json:"filetypes,omitempty"`
}
```

Crush provides default file type mappings for common LSP servers:

```go
var defaultLSPFileTypes = map[string][]string{
	"gopls":                      {"go", "mod", "sum", "work"},
	"typescript-language-server": {"ts", "tsx", "js", "jsx", "mjs", "cjs"},
	// ... other mappings
}
```

### MCP Configuration

Model Context Protocol (MCP) servers are configured through the `mcp` field:

```go
type MCPConfig struct {
	Command  string            `json:"command,omitempty"`
	Env      map[string]string `json:"env,omitempty"`
	Args     []string          `json:"args,omitempty"`
	Type     MCPType           `json:"type"`
	URL      string            `json:"url,omitempty"`
	Disabled bool              `json:"disabled,omitempty"`
	Timeout  int               `json:"timeout,omitempty"`
	Headers  map[string]string `json:"headers,omitempty"`
}
```

MCP types include:
- **stdio**: Standard input/output communication
- **sse**: Server-Sent Events
- **http**: HTTP endpoints

```mermaid
classDiagram
class LSPConfig {
+bool Disabled
+string Command
+string[] Args
+map[string]string Env
+any Options
+string[] FileTypes
}
class MCPConfig {
+string Command
+map[string]string Env
+string[] Args
+MCPType Type
+string URL
+bool Disabled
+int Timeout
+map[string]string Headers
}
class ProviderConfig {
+string ID
+string Name
+string BaseURL
+catwalk.Type Type
+string APIKey
+bool Disable
+string SystemPromptPrefix
+map[string]string ExtraHeaders
+map[string]any ExtraBody
+map[string]string ExtraParams
+[]catwalk.Model Models
}
LSPConfig --> "1" Config : contained in
MCPConfig --> "1" Config : contained in
ProviderConfig --> "1" Config : contained in
```

**Diagram sources**
- [internal/config/config.go](file://internal/config/config.go#L200-L300)

**Section sources**
- [internal/config/config.go](file://internal/config/config.go#L200-L300)

## Advanced Configuration Patterns

### Conditional Provider Fallbacks

Crush automatically handles provider fallbacks based on availability and configuration. Providers are prioritized according to the `knownProviders` order, with fallback to the first configured provider.

### Per-Project Configurations

Project-specific configurations can be placed in:
- `crush.json` in the project root
- `.crush.json` in the project root

These configurations merge with global settings, allowing project-specific provider settings, model preferences, and LSP configurations.

### Dynamic Configuration Updates

The configuration system supports runtime updates through `SetConfigField()`:

```go
func (c *Config) SetConfigField(key string, value any) error {
	// Updates configuration field and persists to data config file
}
```

This enables dynamic updates to settings like compact mode:

```go
func (c *Config) SetCompactMode(enabled bool) error {
	return c.SetConfigField("options.tui.compact_mode", enabled)
}
```

### API Key Management

API keys can be securely managed through environment variables:

```go
func (c *Config) SetProviderAPIKey(providerID, apiKey string) error {
	// Saves API key to config file
	// Updates in-memory provider configuration
}
```

**Section sources**
- [internal/config/config.go](file://internal/config/config.go#L400-L500)
- [internal/config/load.go](file://internal/config/load.go#L300-L400)

## Troubleshooting Common Issues

### Environment Variable Precedence

When multiple configuration sources define the same setting, the precedence order is:
1. Command line flags (highest)
2. Environment variables
3. User/project config
4. System config
5. Defaults (lowest)

Ensure environment variables are set before starting Crush, as they are resolved during configuration loading.

### Schema Validation Errors

Common schema validation issues include:
- Missing required fields (e.g., `command` for LSP)
- Invalid enum values (e.g., incorrect `type` for providers)
- Type mismatches (e.g., string where boolean expected)

Validate configurations against `schema.json` to identify issues.

### Provider Configuration Issues

Common provider issues and solutions:
- **Missing API keys**: Ensure environment variables are set or configure in `crush.json`
- **Invalid endpoints**: Verify `base_url` format and accessibility
- **Authentication failures**: Test connections using `TestConnection()`
- **Credential issues**: For cloud providers (VertexAI, Bedrock), ensure proper environment variables are set

### LSP Integration Problems

Troubleshooting LSP issues:
- Verify LSP server is installed and in PATH
- Check `filetypes` configuration matches file extensions
- Validate command arguments
- Enable `debug_lsp` option for detailed logging

The configuration system provides comprehensive logging through the `log.Setup()` function, which can help diagnose configuration issues.

**Section sources**
- [internal/config/config.go](file://internal/config/config.go)
- [internal/config/load.go](file://internal/config/load.go)
- [internal/config/resolve.go](file://internal/config/resolve.go)
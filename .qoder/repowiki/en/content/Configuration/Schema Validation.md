# Schema Validation

<cite>
**Referenced Files in This Document**   
- [schema.json](file://schema.json)
- [crush.json](file://crush.json)
- [internal/config/config.go](file://internal/config/config.go)
- [internal/config/load.go](file://internal/config/load.go)
- [internal/cmd/schema.go](file://internal/cmd/schema.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Schema Structure and Validation](#schema-structure-and-validation)
3. [Core Configuration Fields](#core-configuration-fields)
4. [Provider Configuration](#provider-configuration)
5. [LSP and MCP Settings](#lsp-and-mcp-settings)
6. [Model Selection and Configuration](#model-selection-and-configuration)
7. [Validation Error Handling](#validation-error-handling)
8. [Extensibility and Custom Integrations](#extensibility-and-custom-integrations)
9. [Common Schema Issues](#common-schema-issues)
10. [Configuration Loading Process](#configuration-loading-process)

## Introduction
The Crush configuration system uses JSON Schema validation to ensure configuration files adhere to the expected structure, types, and constraints. The schema.json file defines the complete validation rules for crush.json configuration files, providing a robust mechanism for validating provider configurations, model selections, LSP/MCP settings, and application options. This documentation explains how the schema enforces configuration integrity, handles validation errors, and supports extensibility for custom integrations.

## Schema Structure and Validation
The JSON schema defined in schema.json enforces a strict structure for Crush configuration files, ensuring all required fields are present and values conform to expected types and constraints. The schema uses JSON Schema Draft 2020-12 specification and is automatically generated from Go struct definitions using the jsonschema library.

The schema defines a hierarchical structure with top-level properties including models, providers, mcp, lsp, options, and permissions. Each property references its corresponding definition in the $defs section, creating a comprehensive validation framework. The schema enforces additionalProperties: false at multiple levels, preventing unrecognized fields from being accepted.

```mermaid
classDiagram
class Config {
+string $schema
+map[SelectedModelType]SelectedModel models
+map[string]ProviderConfig providers
+map[string]MCPConfig mcp
+map[string]LSPConfig lsp
+Options options
+Permissions permissions
}
class SelectedModel {
+string model
+string provider
+string reasoning_effort
+int64 max_tokens
+bool think
}
class ProviderConfig {
+string id
+string name
+string base_url
+string type
+string api_key
+bool disable
+string system_prompt_prefix
+map[string]string extra_headers
+map[string]any extra_body
+[]Model models
}
class MCPConfig {
+string command
+map[string]string env
+[]string args
+MCPType type
+string url
+bool disabled
+int timeout
+map[string]string headers
}
class LSPConfig {
+bool enabled
+string command
+[]string args
+map[string]string env
+any options
+[]string filetypes
}
class Options {
+[]string context_paths
+TUIOptions tui
+bool debug
+bool debug_lsp
+bool disable_auto_summarize
+string data_directory
}
class Permissions {
+[]string allowed_tools
}
class TUIOptions {
+bool compact_mode
+string diff_mode
}
Config --> SelectedModel : "has"
Config --> ProviderConfig : "has"
Config --> MCPConfig : "has"
Config --> LSPConfig : "has"
Config --> Options : "has"
Config --> Permissions : "has"
Options --> TUIOptions : "has"
```

**Diagram sources**
- [schema.json](file://schema.json#L6-L436)
- [internal/config/config.go](file://internal/config/config.go#L239-L264)

**Section sources**
- [schema.json](file://schema.json#L1-L437)
- [internal/config/config.go](file://internal/config/config.go#L239-L264)

## Core Configuration Fields
The schema defines several top-level configuration fields that control different aspects of Crush's behavior. These fields are validated according to their specific requirements, with appropriate defaults and constraints.

The models field contains model configurations for different model types (large and small), specifying which model and provider to use for different tasks. The providers field contains AI provider configurations, including API endpoints, authentication keys, and model availability. The mcp and lsp fields configure Model Context Protocol and Language Server Protocol servers respectively, while options and permissions control general application behavior and tool access.

```mermaid
flowchart TD
Config["Config"] --> Models["models: Model configurations"]
Config --> Providers["providers: AI provider configurations"]
Config --> MCP["mcp: Model Context Protocol servers"]
Config --> LSP["lsp: Language Server Protocol servers"]
Config --> Options["options: General application options"]
Config --> Permissions["permissions: Tool usage permissions"]
Models --> SelectedModel["SelectedModel"]
Providers --> ProviderConfig["ProviderConfig"]
MCP --> MCPConfig["MCPConfig"]
LSP --> LSPConfig["LSPConfig"]
Options --> TUIOptions["TUIOptions"]
```

**Diagram sources**
- [schema.json](file://schema.json#L11-L40)
- [internal/config/config.go](file://internal/config/config.go#L242-L254)

**Section sources**
- [schema.json](file://schema.json#L11-L40)
- [internal/config/config.go](file://internal/config/config.go#L242-L254)

## Provider Configuration
The provider configuration schema defines the structure for AI provider settings, including authentication, endpoints, and model availability. Each provider configuration must specify a type (openai, anthropic, gemini, azure, or vertexai) and can include an API key, base URL, and additional headers or body parameters.

The schema enforces required fields and provides default values where appropriate. For example, the type field defaults to "openai" if not specified, while the disable field defaults to false. Provider configurations support environment variable expansion through shell variable syntax, allowing sensitive information like API keys to be referenced from environment variables.

```mermaid
classDiagram
class ProviderConfig {
+string id
+string name
+string base_url
+string type
+string api_key
+bool disable
+string system_prompt_prefix
+map[string]string extra_headers
+map[string]any extra_body
+[]Model models
}
ProviderConfig --> Model : "contains"
class Model {
+string id
+string name
+number cost_per_1m_in
+number cost_per_1m_out
+number cost_per_1m_in_cached
+number cost_per_1m_out_cached
+integer context_window
+integer default_max_tokens
+bool can_reason
+bool has_reasoning_efforts
+string default_reasoning_effort
+bool supports_attachments
}
```

**Diagram sources**
- [schema.json](file://schema.json#L296-L368)
- [internal/config/config.go](file://internal/config/config.go#L69-L96)

**Section sources**
- [schema.json](file://schema.json#L296-L368)
- [internal/config/config.go](file://internal/config/config.go#L69-L96)

## LSP and MCP Settings
The schema defines specific configurations for Language Server Protocol (LSP) and Model Context Protocol (MCP) servers, enabling Crush to integrate with external tools for enhanced code understanding and functionality.

LSP configurations require a command field specifying the executable to run, with optional arguments, environment variables, and file type associations. The schema provides default file type mappings for common LSP servers like gopls, typescript-language-server, and rust-analyzer, automatically applying these when filetypes are not explicitly specified.

MCP configurations support three connection types: stdio, http, and sse. The type field is required, defaulting to "stdio". HTTP and SSE connections require a URL field with URI format validation, while stdio connections require a command and optional arguments. Both support environment variables, timeouts, and custom headers with environment variable expansion.

```mermaid
classDiagram
class LSPConfig {
+bool enabled
+string command
+[]string args
+map[string]string env
+any options
+[]string filetypes
}
class MCPConfig {
+string command
+map[string]string env
+[]string args
+MCPType type
+string url
+bool disabled
+int timeout
+map[string]string headers
}
class MCPType {
+stdio
+sse
+http
}
MCPConfig --> MCPType : "has"
```

**Diagram sources**
- [schema.json](file://schema.json#L45-L173)
- [internal/config/config.go](file://internal/config/config.go#L119-L116)

**Section sources**
- [schema.json](file://schema.json#L45-L173)
- [internal/config/config.go](file://internal/config/config.go#L105-L125)

## Model Selection and Configuration
The model selection schema defines how Crush selects and configures AI models for different tasks. The SelectedModel structure requires both a model ID and provider ID, ensuring that model references are always associated with their corresponding provider.

The schema supports model-specific configuration options like max_tokens (constrained between 1 and 200,000), reasoning_effort (limited to low, medium, or high), and think (a boolean flag for Anthropic models). These settings allow fine-tuning of model behavior while maintaining compatibility across different provider types.

During configuration loading, Crush applies default model selections based on available providers and their configured models. If no models are explicitly selected, the system automatically chooses default large and small models from the first enabled provider with available models.

```mermaid
classDiagram
class SelectedModel {
+string model
+string provider
+string reasoning_effort
+int64 max_tokens
+bool think
}
class SelectedModelType {
+large
+small
}
class Config {
+map[SelectedModelType]SelectedModel models
}
Config --> SelectedModel : "has"
SelectedModel --> SelectedModelType : "uses"
```

**Diagram sources**
- [schema.json](file://schema.json#L370-L414)
- [internal/config/config.go](file://internal/config/config.go#L51-L66)

**Section sources**
- [schema.json](file://schema.json#L370-L414)
- [internal/config/config.go](file://internal/config/config.go#L51-L66)

## Validation Error Handling
When configuration validation fails, Crush generates specific error messages that identify the problematic field and validation rule. The validation process occurs during configuration loading, with errors reported before the application proceeds with initialization.

The system uses the jsonschema library to validate configuration files against the schema, capturing detailed error information including the field path, expected type, and actual value. These errors are then formatted into user-friendly messages that help users understand and correct configuration issues.

For example, if a required field is missing, the error message will specify the exact path to the missing field. If a value has an incorrect type, the message will indicate the expected type and show the invalid value. This detailed error reporting helps users quickly identify and fix configuration problems.

```mermaid
sequenceDiagram
participant ConfigFile as "crush.json"
participant Loader as "Config Loader"
participant Validator as "JSON Schema Validator"
participant Error as "Error Handler"
ConfigFile->>Loader : Load configuration
Loader->>Validator : Validate against schema
alt Valid configuration
Validator-->>Loader : Success
Loader->>Loader : Process configuration
else Invalid configuration
Validator-->>Error : Validation errors
Error->>Error : Format error messages
Error-->>Loader : Return formatted errors
Loader-->>User : Display error messages
end
```

**Diagram sources**
- [internal/config/load.go](file://internal/config/load.go#L25-L36)
- [internal/config/config.go](file://internal/config/config.go#L239-L264)

**Section sources**
- [internal/config/load.go](file://internal/config/load.go#L25-L36)
- [internal/config/config.go](file://internal/config/config.go#L239-L264)

## Extensibility and Custom Integrations
The schema supports extensibility for custom providers and tools through flexible configuration options. Users can define custom providers by specifying the provider type, API endpoint, and authentication method, allowing integration with any compatible AI service.

Custom LSP and MCP servers can be added by specifying the appropriate command, URL, or connection type. The schema's support for environment variable expansion enables secure configuration of sensitive information like API keys and credentials.

The configuration system also supports merging multiple configuration files, allowing users to define base settings in global configurations and override them with project-specific settings. This hierarchical configuration approach enables flexible customization while maintaining consistency across projects.

```mermaid
flowchart TD
BaseConfig["Base Configuration"] --> Global["Global crush.json"]
BaseConfig --> Project["Project crush.json"]
BaseConfig --> Local["Local .crush.json"]
Global --> |Merge| Final["Final Configuration"]
Project --> |Merge| Final
Local --> |Merge| Final
CustomProvider["Custom Provider"] --> Providers
CustomLSP["Custom LSP Server"] --> LSP
CustomMCP["Custom MCP Server"] --> MCP
Providers --> Final
LSP --> Final
MCP --> Final
```

**Diagram sources**
- [internal/config/merge.go](file://internal/config/merge.go#L10-L15)
- [internal/config/load.go](file://internal/config/load.go#L42-L47)

**Section sources**
- [internal/config/merge.go](file://internal/config/merge.go#L10-L15)
- [internal/config/load.go](file://internal/config/load.go#L42-L47)

## Common Schema Issues
Several common issues can occur when configuring Crush, typically related to missing required fields, incorrect data types, or deprecated options. Understanding these issues helps users create valid configurations and troubleshoot problems effectively.

Missing required fields like the command in LSP configurations or the type in MCP configurations will cause validation errors. Incorrect data types, such as providing a string where a boolean is expected, will also fail validation. Users should ensure that all required fields are present and values conform to the expected types.

Deprecated options may still be accepted but generate warnings during configuration loading. Users should update their configurations to use current options and remove deprecated ones to ensure compatibility with future versions.

```mermaid
flowchart TD
Issue["Configuration Issue"] --> MissingField["Missing Required Field"]
Issue --> IncorrectType["Incorrect Data Type"]
Issue --> DeprecatedOption["Deprecated Option"]
Issue --> InvalidValue["Invalid Enum Value"]
MissingField --> |Example| LSPCommand["lsp.server.command missing"]
MissingField --> |Example| MCPType["mcp.server.type missing"]
IncorrectType --> |Example| EnabledBool["lsp.server.enabled as string"]
IncorrectType --> |Example| MaxTokensString["models.large.max_tokens as string"]
DeprecatedOption --> |Example| OldProviderField["provider.api_endpoint"]
DeprecatedOption --> |Example| OldOptionField["options.log_level"]
InvalidValue --> |Example| MCPTypeValue["mcp.server.type = 'websocket'"]
InvalidValue --> |Example| ReasoningEffort["models.large.reasoning_effort = 'very_high'"]
```

**Diagram sources**
- [schema.json](file://schema.json#L45-L173)
- [internal/config/load.go](file://internal/config/load.go#L121-L299)

**Section sources**
- [schema.json](file://schema.json#L45-L173)
- [internal/config/load.go](file://internal/config/load.go#L121-L299)

## Configuration Loading Process
The configuration loading process in Crush follows a systematic approach to validate and process configuration files. The process begins by locating configuration files in the standard search paths, merging them in priority order, and then validating the merged result against the JSON schema.

After validation, the system applies default values for missing optional fields and performs additional processing such as environment variable expansion and provider configuration. The loading process also handles special cases like provider credential validation and model selection, ensuring that the final configuration is complete and consistent.

The configuration loader supports debugging mode, which can be enabled to provide detailed logging of the loading process. This helps users understand how their configuration is being processed and identify potential issues.

```mermaid
sequenceDiagram
participant User as "User"
participant Loader as "Config Loader"
participant Merger as "Config Merger"
participant Validator as "Schema Validator"
participant Processor as "Config Processor"
User->>Loader : Request configuration load
Loader->>Loader : Locate config files
Loader->>Merger : Merge configurations
Merger-->>Loader : Merged config
Loader->>Validator : Validate against schema
alt Valid
Validator-->>Processor : Valid config
Processor->>Processor : Apply defaults
Processor->>Processor : Expand variables
Processor->>Processor : Configure providers
Processor-->>Loader : Processed config
Loader-->>User : Return configuration
else Invalid
Validator-->>Loader : Validation errors
Loader-->>User : Return error
end
```

**Diagram sources**
- [internal/config/load.go](file://internal/config/load.go#L39-L91)
- [internal/config/merge.go](file://internal/config/merge.go#L10-L15)

**Section sources**
- [internal/config/load.go](file://internal/config/load.go#L39-L91)
- [internal/config/merge.go](file://internal/config/merge.go#L10-L15)
# Schema Command

<cite>
**Referenced Files in This Document**   
- [schema.json](file://schema.json)
- [internal/cmd/schema.go](file://internal/cmd/schema.go)
- [internal/config/config.go](file://internal/config/config.go)
- [internal/config/resolve.go](file://internal/config/resolve.go)
- [Taskfile.yaml](file://Taskfile.yaml)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Command Implementation](#command-implementation)
3. [Schema Structure](#schema-structure)
4. [Runtime Validation Integration](#runtime-validation-integration)
5. [External Tooling Integration](#external-tooling-integration)
6. [Configuration Validation](#configuration-validation)
7. [Use Cases](#use-cases)
8. [Integration with Configuration Pipeline](#integration-with-configuration-pipeline)

## Introduction
The `crush schema` command generates a JSON Schema definition for configuration validation in the Crush application. This schema serves as a contract for the structure and constraints of the configuration file (crush.json), enabling external tooling integration, IDE support, and configuration linting. The command outputs the schema definition to stdout, supporting both compact and pretty-printed formats. This documentation details the implementation, usage, and integration points of the schema command within the Crush ecosystem.

## Command Implementation

The `crush schema` command is implemented as a Cobra command in the internal CLI structure. It uses reflection to generate the JSON Schema from the Go configuration struct, ensuring that the schema remains synchronized with the codebase. The command is hidden from normal help output but accessible for tooling purposes.

```mermaid
sequenceDiagram
participant User
participant CLI as Command Line Interface
participant SchemaCmd as schemaCmd
participant Reflector as jsonschema.Reflector
participant ConfigStruct as config.Config{}
User->>CLI : Execute "crush schema"
CLI->>SchemaCmd : Invoke RunE function
SchemaCmd->>Reflector : Create new reflector
Reflector->>ConfigStruct : Reflect configuration struct
ConfigStruct-->>Reflector : Return type information
Reflector-->>SchemaCmd : Generate JSON Schema
SchemaCmd->>SchemaCmd : Marshal with indentation
SchemaCmd-->>CLI : Return schema bytes
CLI-->>User : Output schema to stdout
```

**Diagram sources**
- [internal/cmd/schema.go](file://internal/cmd/schema.go#L12-L25)

**Section sources**
- [internal/cmd/schema.go](file://internal/cmd/schema.go#L12-L30)

## Schema Structure

The generated JSON Schema defines the complete structure of the Crush configuration, including all configurable components such as AI providers, Model Context Protocol (MCP) servers, Language Server Protocol (LSP) configurations, and application options. The schema uses JSON Schema Draft 2020-12 specification and includes comprehensive descriptions, examples, and validation rules for each configuration property.

```mermaid
erDiagram
CONFIG ||--o{ PROVIDERS : "has"
CONFIG ||--o{ MCP : "has"
CONFIG ||--o{ LSP : "has"
CONFIG ||--|| OPTIONS : "has one"
CONFIG ||--|| PERMISSIONS : "has one"
CONFIG ||--o{ MODELS : "has"
class CONFIG {
string $schema
object providers
object mcp
object lsp
object options
object permissions
object models
}
class PROVIDERS {
string id
string name
string base_url
string type
string api_key
boolean disable
object extra_headers
object extra_body
array models
}
class MCP {
string type
string command
array args
object env
string url
boolean disabled
integer timeout
object headers
}
class LSP {
boolean enabled
string command
array args
object env
any options
array filetypes
}
class OPTIONS {
array context_paths
object tui
boolean debug
boolean debug_lsp
boolean disable_auto_summarize
string data_directory
}
class PERMISSIONS {
array allowed_tools
}
class MODELS {
string model
string provider
string reasoning_effort
integer max_tokens
boolean think
}
```

**Diagram sources**
- [schema.json](file://schema.json#L1-L437)
- [internal/config/config.go](file://internal/config/config.go#L51-L415)

**Section sources**
- [schema.json](file://schema.json#L1-L437)
- [internal/config/config.go](file://internal/config/config.go#L51-L415)

## Runtime Validation Integration

The same schema used by the `crush schema` command is utilized at runtime for configuration validation through the `resolve.go` module. This ensures consistency between the documented schema and actual validation behavior. The configuration loading pipeline uses the schema to validate configuration files before they are used by the application, providing early error detection for invalid configurations.

```mermaid
flowchart TD
A[Configuration File] --> B{Load Configuration}
B --> C[Parse JSON]
C --> D[Validate Against Schema]
D --> E{Valid?}
E --> |Yes| F[Resolve Variables]
E --> |No| G[Return Validation Errors]
F --> H[Apply Configuration]
H --> I[Application Runtime]
G --> J[User Feedback]
J --> K[Configuration Fix]
K --> B
style D fill:#f9f,stroke:#333,stroke-width:2px
style G fill:#f88,stroke:#333,stroke-width:2px
```

**Diagram sources**
- [internal/config/resolve.go](file://internal/config/resolve.go#L1-L177)
- [internal/config/config.go](file://internal/config/config.go#L339-L344)

**Section sources**
- [internal/config/resolve.go](file://internal/config/resolve.go#L1-L177)
- [internal/config/config.go](file://internal/config/config.go#L339-L344)

## External Tooling Integration

The `crush schema` command enables various external tooling integrations by providing a machine-readable definition of the configuration structure. This facilitates IDE support with autocompletion and validation, configuration linting, and integration with CI/CD pipelines to ensure configuration correctness before deployment.

### IDE Support
The JSON Schema can be referenced in configuration files using the `$schema` property, enabling IDEs to provide intelligent code completion, hover documentation, and real-time validation:

```json
{
  "$schema": "https://github.com/charmbracelet/crush/schema.json"
}
```

### JSON Processing with jq
The schema output can be processed using jq for various purposes such as extracting specific configuration options or generating documentation:

```bash
# Extract all configuration properties with their descriptions
crush schema | jq -r '.properties | to_entries[] | "\(.key): \(.value.description // "No description")"'

# List all possible provider types
crush schema | jq -r '.definitions.ProviderConfig.properties.type.enum[]'

# Find all properties with default values
crush schema | jq -r '.. | select(has("default")) | "\(.description): \(.default)"'
```

### CI/CD Pipeline Integration
The schema can be integrated into CI/CD pipelines to validate configuration files automatically:

```yaml
# Example GitHub Actions workflow
- name: Validate crush.json
  run: |
    # Generate current schema
    go run main.go schema > schema.json
    # Validate configuration against schema
    npx @microsoft/powerdev validate-config \
      --schema schema.json \
      --config crush.json
```

**Section sources**
- [Taskfile.yaml](file://Taskfile.yaml#L75-L81)
- [schema.json](file://schema.json#L1-L437)

## Configuration Validation

Custom configurations can be validated against the schema using standard JSON Schema validation tools. This ensures that configuration files adhere to the expected structure and constraints before being used by the application.

### Validation Examples
```bash
# Validate configuration using ajv CLI
npx ajv validate -s schema.json -d crush.json

# Validate and show detailed errors
npx ajv validate -s schema.json -d crush.json --verbose

# Use in a shell script for automated validation
#!/bin/bash
crush schema > schema.json
if npx ajv validate -s schema.json -d crush.json; then
  echo "Configuration is valid"
  exit 0
else
  echo "Configuration validation failed"
  exit 1
fi
```

### Error Handling for Schema Mismatches
When configuration validation fails, the application provides detailed error messages indicating the specific validation rule that was violated. This includes information about the invalid property, the expected type or format, and examples of valid values when available.

**Section sources**
- [internal/config/resolve.go](file://internal/config/resolve.go#L37-L152)
- [internal/config/config.go](file://internal/config/config.go#L339-L344)

## Use Cases

### Automation
The schema command enables automation of configuration management tasks, such as generating configuration templates, validating configuration changes in pull requests, and creating documentation from the schema itself.

### Configuration Templating
The schema can be used to generate configuration templates with comments and examples:

```bash
# Generate a commented configuration template
crush schema | jq -r '
def describe(path):
  getpath(path + ["description"]) // "No description";
.properties |
"# Crush Configuration\n\n" +
to_entries[] |
"# \(.[1].description // "Property")\n\(.[0]): \(if .[1].type == "object" then "{}" elif .[1].type == "array" then "[]" else "null" end)\n"
'
```

### Schema Evolution Across Versions
As the application evolves, the schema automatically reflects changes to the configuration structure. This enables tooling to detect breaking changes and provide migration guidance when upgrading between versions.

**Section sources**
- [Taskfile.yaml](file://Taskfile.yaml#L75-L81)
- [internal/cmd/schema.go](file://internal/cmd/schema.go#L12-L25)

## Integration with Configuration Pipeline

The schema command is integrated into the development workflow through the Taskfile.yaml, which includes a dedicated task for schema generation. This ensures that the schema is always up-to-date with the current codebase and can be easily regenerated when configuration changes are made.

The configuration loading pipeline uses the same underlying configuration struct to generate the schema and validate runtime configurations, ensuring consistency between documentation and behavior. Variable resolution, including environment variables and command substitution, is handled separately from schema validation, allowing the schema to focus on structure while the runtime system handles dynamic value resolution.

```mermaid
graph TD
A[Go Configuration Struct] --> B[Schema Generation]
A --> C[Runtime Validation]
B --> D[External Tooling]
C --> E[Application Runtime]
D --> F[IDE Support]
D --> G[Linting]
D --> H[CI/CD]
E --> I[Variable Resolution]
I --> J[Resolved Configuration]
style A fill:#ffcccc,stroke:#333,stroke-width:2px
style B fill:#ccffcc,stroke:#333,stroke-width:2px
style C fill:#ccffcc,stroke:#333,stroke-width:2px
```

**Diagram sources**
- [internal/cmd/schema.go](file://internal/cmd/schema.go#L19-L20)
- [internal/config/config.go](file://internal/config/config.go#L238-L263)
- [internal/config/resolve.go](file://internal/config/resolve.go#L37-L152)

**Section sources**
- [internal/cmd/schema.go](file://internal/cmd/schema.go#L12-L30)
- [internal/config/config.go](file://internal/config/config.go#L238-L263)
- [internal/config/resolve.go](file://internal/config/resolve.go#L37-L152)
- [Taskfile.yaml](file://Taskfile.yaml#L75-L81)
# Team and Shared Configurations

<cite>
**Referenced Files in This Document**   
- [load.go](file://internal/config/load.go)
- [merge.go](file://internal/config/merge.go)
- [config.go](file://internal/config/config.go)
- [resolve.go](file://internal/config/resolve.go)
- [crush.json](file://crush.json)
- [schema.json](file://schema.json)
</cite>

## Table of Contents
1. [Configuration Loading Hierarchy](#configuration-loading-hierarchy)
2. [Configuration Merging and Precedence](#configuration-merging-and-precedence)
3. [Environment Variable Overrides](#environment-variable-overrides)
4. [Schema Validation](#schema-validation)
5. [Organization-Wide Configuration Templates](#organization-wide-configuration-templates)
6. [Security Best Practices](#security-best-practices)

## Configuration Loading Hierarchy

Crush implements a hierarchical configuration loading system that sources settings from multiple locations, allowing teams to establish shared configurations while maintaining flexibility for project-specific needs. The configuration loading process follows a specific priority order, ensuring consistent behavior across different environments.

The configuration loading hierarchy, from highest to lowest precedence, is:
1. Project-level `.crush.json` file
2. Project-level `crush.json` file
3. User-level global configuration at `$HOME/.config/crush/crush.json` (Windows: `%USERPROFILE%\AppData\Local\crush\crush.json`)
4. System-level data directory configuration at `$HOME/.local/share/crush/crush.json` (Windows: `%LOCALAPPDATA%\crush\crush.json`)

This hierarchy enables teams to establish organization-wide defaults at the user or system level while allowing individual projects to override settings as needed. The loading process is implemented in `internal/config/load.go` through the `Load` function, which systematically checks each configuration path and merges them according to the precedence rules.

The configuration system supports both JSON files and environment variables, providing flexibility for different deployment scenarios. This approach allows development teams to share a common `crush.json` configuration file through version control while keeping sensitive information like API keys in environment variables or local configuration files.

**Section sources**
- [load.go](file://internal/config/load.go#L39-L91)
- [crush.json](file://crush.json)

## Configuration Merging and Precedence

When multiple configuration sources are present, Crush merges them using a well-defined merging strategy that prioritizes more specific configurations over general ones. The merging process is handled by the `Merge` function in `internal/config/merge.go`, which utilizes the `go-jsons` library to combine JSON configurations from different sources.

The configuration merging follows these rules:
- Settings from higher-precedence sources completely override settings from lower-precedence sources
- For object-type configurations, properties are merged recursively
- Array properties are replaced entirely rather than concatenated
- The final configuration represents the most specific settings available

```mermaid
flowchart TD
A[Start Configuration Load] --> B[Initialize Empty Config]
B --> C[Load Global Config]
C --> D[Load System Data Config]
D --> E[Load Project .crush.json]
E --> F[Load Project crush.json]
F --> G[Merge Configurations]
G --> H[Apply Defaults]
H --> I[Resolve Variables]
I --> J[Validate Schema]
J --> K[Return Final Config]
```

**Diagram sources**
- [load.go](file://internal/config/load.go#L40-L47)
- [merge.go](file://internal/config/merge.go#L10-L15)

The merging process ensures that project-specific configurations take precedence over user-level settings, which in turn take precedence over system defaults. This allows teams to establish baseline configurations at the organizational level while permitting individual projects to customize settings as needed without affecting other projects.

**Section sources**
- [load.go](file://internal/config/load.go#L512-L541)
- [merge.go](file://internal/config/merge.go#L10-L15)

## Environment Variable Overrides

Crush supports environment variable overrides for dynamic configuration in CI/CD pipelines and different deployment environments. The system uses a variable resolver pattern implemented in `internal/config/resolve.go` to process environment variables and command substitutions within configuration values.

Environment variables can be referenced in configuration files using the `$VARIABLE_NAME` syntax or the `${VARIABLE_NAME}` syntax for more complex cases. Additionally, Crush supports command substitution using the `$(command)` syntax, allowing dynamic values to be injected from shell commands.

The variable resolution process follows these steps:
1. First, command substitutions `$(command)` are executed and replaced with their output
2. Then, environment variable references `$VAR` or `${VAR}` are replaced with their values
3. If a referenced environment variable is not set, the configuration loading fails

This system enables powerful configuration patterns for CI/CD pipelines, such as:
- Using different API keys for different environments (development, staging, production)
- Dynamically setting provider endpoints based on deployment targets
- Injecting build-specific information into the configuration

```mermaid
sequenceDiagram
participant Config as Configuration
participant Resolver as VariableResolver
participant Env as Environment
participant Shell as Shell
Config->>Resolver : ResolveValue("$API_KEY")
Resolver->>Env : Get("API_KEY")
Env-->>Resolver : API Key Value
Resolver-->>Config : Resolved Value
Config->>Resolver : ResolveValue("$(echo $HOSTNAME)")
Resolver->>Shell : Exec("echo $HOSTNAME")
Shell-->>Resolver : Hostname Output
Resolver-->>Config : Resolved Hostname
```

**Diagram sources**
- [resolve.go](file://internal/config/resolve.go#L41-L149)
- [env.go](file://internal/env/env.go#L5-L8)

**Section sources**
- [resolve.go](file://internal/config/resolve.go#L13-L15)
- [config.go](file://internal/config/config.go#L260)

## Schema Validation

Crush enforces configuration consistency through comprehensive schema validation using the JSON Schema specification defined in `schema.json`. The schema defines the structure, data types, and constraints for all configuration options, ensuring that configurations are valid before they are applied.

The schema validation covers all aspects of the configuration:
- Required fields and their data types
- Enumerated values for configuration options
- Default values for optional fields
- Examples for proper usage
- Descriptions for documentation purposes

Key validation rules include:
- Provider configurations must have valid types (openai, anthropic, gemini, azure, vertexai)
- Model configurations require both model ID and provider ID
- LSP configurations require a command field
- MCP configurations require a type field
- All configuration properties are strictly defined with no additional properties allowed

The validation process occurs during configuration loading, preventing the application from starting with invalid configurations. This ensures that shared configurations across development teams maintain consistency and adhere to organizational standards.

**Section sources**
- [schema.json](file://schema.json)
- [config.go](file://internal/config/config.go#L238-L263)

## Organization-Wide Configuration Templates

Development teams can create standardized configuration templates to ensure consistency across projects. These templates can be shared through version control and serve as a foundation for project-specific configurations.

### AI Provider Settings Template

```json
{
  "$schema": "https://charm.land/crush.json",
  "providers": {
    "openai": {
      "type": "openai",
      "base_url": "https://api.openai.com/v1",
      "api_key": "$OPENAI_API_KEY",
      "models": [
        {
          "id": "gpt-4o",
          "name": "GPT-4o",
          "context_window": 128000,
          "default_max_tokens": 4096
        },
        {
          "id": "gpt-4-turbo",
          "name": "GPT-4 Turbo",
          "context_window": 128000,
          "default_max_tokens": 4096
        }
      ]
    },
    "anthropic": {
      "type": "anthropic",
      "base_url": "https://api.anthropic.com/v1",
      "api_key": "$ANTHROPIC_API_KEY",
      "extra_headers": {
        "anthropic-version": "2023-06-01"
      },
      "models": [
        {
          "id": "claude-3-opus-20240229",
          "name": "Claude 3 Opus",
          "context_window": 200000,
          "default_max_tokens": 4096
        }
      ]
    }
  }
}
```

### Agent Behaviors Template

```json
{
  "$schema": "https://charm.land/crush.json",
  "models": {
    "large": {
      "model": "gpt-4o",
      "provider": "openai"
    },
    "small": {
      "model": "gpt-3.5-turbo",
      "provider": "openai"
    }
  },
  "options": {
    "context_paths": [
      ".github/copilot-instructions.md",
      ".cursorrules",
      "CRUSH.md"
    ],
    "tui": {
      "compact_mode": false,
      "diff_mode": "unified"
    }
  }
}
```

### Tool Permissions Template

```json
{
  "$schema": "https://charm.land/crush.json",
  "permissions": {
    "allowed_tools": [
      "view",
      "ls",
      "grep",
      "edit",
      "multiedit",
      "write",
      "fetch"
    ]
  },
  "lsp": {
    "Go": {
      "command": "gopls",
      "args": ["-remote=auto"]
    },
    "TypeScript": {
      "command": "typescript-language-server",
      "args": ["--stdio"]
    }
  }
}
```

These templates can be placed in the user-level configuration directory to serve as defaults for all projects, or included in project repositories to ensure consistent setup across team members.

**Section sources**
- [crush.json](file://crush.json)
- [config.go](file://internal/config/config.go#L238-L263)

## Security Best Practices

When sharing configurations across development teams, it's essential to follow security best practices to protect sensitive information and maintain system integrity.

### Managing Sensitive Data

Never store API keys or other sensitive credentials directly in shared configuration files. Instead, use environment variables:

```json
{
  "providers": {
    "openai": {
      "api_key": "$OPENAI_API_KEY"
    },
    "anthropic": {
      "api_key": "$ANTHROPIC_API_KEY"
    }
  }
}
```

Team members should set these environment variables in their local shell profiles or use environment management tools like direnv.

### Using Secret Management Tools

For enhanced security, integrate with secret management tools:

```json
{
  "providers": {
    "openai": {
      "api_key": "$(aws ssm get-parameter --name /crush/openai_api_key --with-decryption --query Parameter.Value --output text)"
    }
  }
}
```

This approach retrieves secrets from secure storage systems like AWS SSM, HashiCorp Vault, or Azure Key Vault at runtime.

### Environment-Specific Configurations

Create different configuration profiles for various environments:

```json
// development.json
{
  "providers": {
    "openai": {
      "api_key": "$OPENAI_DEV_API_KEY"
    }
  }
}

// production.json
{
  "providers": {
    "openai": {
      "api_key": "$OPENAI_PROD_API_KEY"
    }
  }
}
```

Use environment variables to control which configuration is loaded in different deployment scenarios.

### Principle of Least Privilege

Configure tool permissions to follow the principle of least privilege:

```json
{
  "permissions": {
    "allowed_tools": [
      "view",
      "ls",
      "grep"
    ]
  }
}
```

Only grant permissions for tools that are necessary for the specific project or environment.

### Regular Security Audits

Conduct regular audits of shared configurations to ensure:
- No sensitive data is accidentally committed to version control
- Dependencies and providers are up to date
- Permissions are appropriate for the current project requirements
- Configuration templates follow current security policies

By following these security best practices, development teams can safely share configurations while protecting sensitive information and maintaining a secure development environment.

**Section sources**
- [resolve.go](file://internal/config/resolve.go#L37-L149)
- [config.go](file://internal/config/config.go#L79)
- [crush.json](file://crush.json)
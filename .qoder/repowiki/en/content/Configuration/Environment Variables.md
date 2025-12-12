# Environment Variables

<cite>
**Referenced Files in This Document**   
- [internal/config/resolve.go](file://internal/config/resolve.go)
- [internal/env/env.go](file://internal/env/env.go)
- [internal/config/config.go](file://internal/config/config.go)
- [internal/config/load.go](file://internal/config/load.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Environment Variable Resolution Mechanism](#environment-variable-resolution-mechanism)
3. [Naming Convention for Variable Overrides](#naming-convention-for-variable-overrides)
4. [Environment Variable Parsing and Validation](#environment-variable-parsing-and-validation)
5. [Variable Interpolation and Type Coercion](#variable-interpolation-and-type-coercion)
6. [Configuration Precedence Rules](#configuration-precedence-rules)
7. [Common Issues and Security Considerations](#common-issues-and-security-considerations)
8. [Debugging Configuration Source Origins](#debugging-configuration-source-origins)

## Introduction
Crush implements a robust environment variable handling system that allows runtime configuration overrides through environment variables. This mechanism enables flexible configuration management across different environments while maintaining security and ease of use. The system supports variable interpolation, command substitution, and follows a strict precedence hierarchy to determine configuration values.

**Section sources**
- [internal/config/resolve.go](file://internal/config/resolve.go#L1-L176)
- [internal/env/env.go](file://internal/env/env.go#L1-L59)

## Environment Variable Resolution Mechanism
Crush utilizes the `config.Resolve()` mechanism to override configuration values at runtime. The resolution process is handled by the `VariableResolver` interface, which provides the `ResolveValue` method for processing configuration values containing environment variable references.

The system implements two resolver types:
- `shellVariableResolver`: Supports both environment variables and command substitution
- `environmentVariableResolver`: Handles simple environment variable references

During application startup in the `Load` function, a `shellVariableResolver` is created and assigned to the configuration's resolver field, enabling comprehensive variable resolution throughout the application lifecycle.

```mermaid
sequenceDiagram
participant Config as Config
participant Resolver as VariableResolver
participant Env as env.Env
participant Shell as Shell
Config->>Resolver : ResolveValue(value)
Resolver->>Resolver : Check for $ character
alt No $ found
Resolver-->>Config : Return original value
else Contains $
Resolver->>Resolver : Process command substitution $(command)
Resolver->>Shell : Exec(command)
Shell-->>Resolver : Command output
Resolver->>Resolver : Process environment variables $VAR or ${VAR}
Resolver->>Env : Get(varName)
Env-->>Resolver : Environment value
Resolver-->>Config : Resolved value
end
```

**Diagram sources**
- [internal/config/resolve.go](file://internal/config/resolve.go#L41-L151)
- [internal/config/load.go](file://internal/config/load.go#L76-L77)

**Section sources**
- [internal/config/resolve.go](file://internal/config/resolve.go#L13-L15)
- [internal/config/load.go](file://internal/config/load.go#L76-L77)

## Naming Convention for Variable Overrides
Crush follows a systematic naming convention for environment variable overrides, particularly for provider-specific configurations. The pattern follows the format `CRUSH_[CONFIG_PATH]_[SETTING_NAME]`, where the configuration path components are converted to uppercase with underscores.

For provider API keys, the naming convention is exemplified by `CRUSH_PROVIDERS_OPENAI_API_KEY`. This hierarchical naming system allows for precise targeting of configuration settings while maintaining readability and consistency.

The system also handles provider-specific environment variables for authentication, such as:
- `VERTEXAI_PROJECT` and `VERTEXAI_LOCATION` for Vertex AI provider
- `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` for AWS Bedrock provider
- `AZURE_OPENAI_API_VERSION` for Azure provider

These variables are automatically detected and applied during provider configuration without requiring explicit mapping in the configuration file.

```mermaid
flowchart TD
A[Environment Variable] --> B{Name Pattern}
B --> |CRUSH_*| C[Apply as Configuration Override]
B --> |Provider Specific| D[Apply to Provider Configuration]
B --> |Standard| E[Apply Directly]
C --> F[Parse Configuration Path]
F --> G[Set Value in Config Hierarchy]
D --> H[Set Provider Credentials]
E --> I[Use as Direct Value]
```

**Diagram sources**
- [internal/config/load.go](file://internal/config/load.go#L122-L243)
- [internal/config/resolve.go](file://internal/config/resolve.go#L164-L175)

**Section sources**
- [internal/config/load.go](file://internal/config/load.go#L195-L224)
- [internal/config/resolve.go](file://internal/config/resolve.go#L164-L175)

## Environment Variable Parsing and Validation
The `internal/env` package provides the foundation for environment variable handling through the `Env` interface, which defines two essential methods: `Get(key string)` for retrieving individual variables and `Env()` for accessing all environment variables as key-value pairs.

The implementation uses an adapter pattern with two concrete types:
- `osEnv`: Direct interface to the operating system's environment variables
- `mapEnv`: In-memory environment backed by a map, useful for testing and isolated contexts

The `New()` function returns an `osEnv` instance that delegates to Go's `os.Getenv()` and `os.Environ()` functions, ensuring compatibility with the host system's environment. For testing scenarios, `NewFromMap()` creates a `mapEnv` instance that operates on a provided map, allowing controlled environment simulation.

```mermaid
classDiagram
class Env {
<<interface>>
+Get(key string) string
+Env() []string
}
class osEnv {
+Get(key string) string
+Env() []string
}
class mapEnv {
-m map[string]string
+Get(key string) string
+Env() []string
}
Env <|-- osEnv
Env <|-- mapEnv
```

**Diagram sources**
- [internal/env/env.go](file://internal/env/env.go#L5-L8)
- [internal/env/env.go](file://internal/env/env.go#L10-L23)
- [internal/env/env.go](file://internal/env/env.go#L29-L51)

**Section sources**
- [internal/env/env.go](file://internal/env/env.go#L5-L59)

## Variable Interpolation and Type Coercion
The `resolve.go` file implements sophisticated variable interpolation capabilities that go beyond simple environment variable substitution. The `shellVariableResolver` supports two primary interpolation methods:

1. **Command substitution**: `$(command)` syntax executes shell commands and substitutes their output
2. **Environment variable references**: Both `$VAR` and `${VAR}` formats are supported

The resolution process handles nested substitutions and performs automatic whitespace trimming on command outputs. Type coercion is implicitly handled through string-based resolution, with configuration values being treated as strings that may represent various data types.

The resolver implements strict validation rules:
- Variable names must start with a letter or underscore
- Only alphanumeric characters and underscores are allowed in variable names
- Unmatched parentheses or braces result in resolution errors
- Empty environment variables are treated as unset and cause resolution failures

```mermaid
flowchart TD
    Start(["Input String"]) --> CheckDollar{"Contains $?"}
    CheckDollar --> |No| ReturnOriginal["Return as-is"]
    CheckDollar --> |Yes| CheckLoneDollar{"Lone $?"}
    CheckLoneDollar --> |Yes| Error["Invalid format error"]
    CheckLoneDollar --> |No| ProcessCommand["Process $(command) substitutions"]
    ProcessCommand --> ValidateCommand{"Unmatched $(?"}
    ValidateCommand --> |Yes| Error
    ValidateCommand --> |No| ExecuteCommand["Execute command"]
    ExecuteCommand --> TrimOutput["Trim whitespace"]
    TrimOutput --> ReplaceCommand["Replace $(command) with output"]
    ReplaceCommand --> ProcessEnvVars["Process $VAR and ${VAR} references"]
    ProcessEnvVars --> ValidateVar{"Valid variable name?"}
    ValidateVar --> |No| Error
    ValidateVar --> |Yes| GetEnvValue["Get environment value"]
    GetEnvValue --> CheckSet{"Variable set?"}
    CheckSet --> |No| Error
    CheckSet --> |Yes| ReplaceVar["Replace variable reference"]
    ReplaceVar --> Continue["Continue processing"]
    Continue --> CheckMore{"More substitutions?"}
    CheckMore --> |Yes| ProcessCommand
    CheckMore --> |No| ReturnResult["Return resolved string"]
    ReturnOriginal --> End(["Return"])
    ReturnResult --> End
    Error --> End
```

**Diagram sources**
- [internal/config/resolve.go](file://internal/config/resolve.go#L54-L149)
- [internal/config/resolve_test.go](file://internal/config/resolve_test.go#L106-L142)

**Section sources**
- [internal/config/resolve.go](file://internal/config/resolve.go#L37-L151)

## Configuration Precedence Rules
Crush follows a well-defined precedence hierarchy when resolving configuration values, with environment variables having higher priority than configuration files but potentially being overridden by CLI flags depending on the specific implementation context.

The precedence order from highest to lowest is:
1. CLI flags (when explicitly implemented in command handlers)
2. Environment variables
3. Configuration files (merged from multiple sources)
4. Default values

This hierarchy is implemented through the configuration loading process, where environment variables are resolved during the parsing of configuration files. The `PushPopCrushEnv` function demonstrates a specialized mechanism that temporarily overrides environment variables prefixed with `CRUSH_`, effectively creating a higher-precedence configuration layer.

The system also implements provider-specific precedence rules, where configuration file settings can override default provider settings, but environment variables always take precedence for sensitive credentials like API keys.

```mermaid
graph TD
A[CLI Flags] --> |Highest Priority| B[Environment Variables]
B --> C[Configuration Files]
C --> D[Default Values]
D --> |Lowest Priority| E[Final Configuration]
F[CRUSH_* Variables] --> |Special Override| B
G[Provider Defaults] --> C
H[API Keys] --> |Env vars override config| I[Provider Configuration]
```

**Diagram sources**
- [internal/config/load.go](file://internal/config/load.go#L94-L119)
- [internal/config/config.go](file://internal/config/config.go#L79-L80)

**Section sources**
- [internal/config/load.go](file://internal/config/load.go#L94-L119)
- [internal/config/config.go](file://internal/config/config.go#L79-L80)

## Common Issues and Security Considerations
Several common issues can arise when working with environment variables in Crush:

**Variable Escaping**: Special characters in environment variable values may require proper escaping, particularly when used in command substitution contexts. The system does not perform automatic escaping, so values containing spaces, quotes, or shell metacharacters should be handled carefully.

**Platform-Specific Differences**: While the Go runtime abstracts most platform differences, certain environment variable behaviors may vary between operating systems, particularly regarding case sensitivity (Windows vs. Unix-like systems) and maximum variable length.

**Security Considerations**:
- Sensitive data like API keys should always be provided through environment variables rather than configuration files
- The system logs resolution errors but avoids logging actual credential values
- Environment variables are inherited by child processes, so command substitution should be used cautiously with sensitive data
- The `PushPopCrushEnv` mechanism temporarily modifies the global environment, which could affect other processes if not properly isolated

The configuration system validates that required environment variables are set and provides meaningful error messages when variables are missing or contain invalid values, helping prevent misconfiguration issues.

**Section sources**
- [internal/config/resolve.go](file://internal/config/resolve.go#L142-L145)
- [internal/config/resolve.go](file://internal/config/resolve.go#L172-L173)
- [internal/config/load.go](file://internal/config/load.go#L114-L117)

## Debugging Configuration Source Origins
To assist with troubleshooting configuration issues, Crush provides several debugging capabilities:

1. **Resolution Error Logging**: The system logs detailed error messages when environment variable resolution fails, including the variable name and original value.

2. **Debug Mode**: When debug mode is enabled, the application logs provider configuration steps, including when environment variables are applied.

3. **Configuration Tracing**: The `resolveEnvs` function in `config.go` includes error handling that logs issues with environment variable resolution while continuing processing other variables.

4. **Testing Utilities**: The codebase includes comprehensive tests that validate environment variable resolution behavior, which can serve as examples for debugging complex scenarios.

For tracing the origin of specific configuration values, developers can:
- Check for `CRUSH_*` environment variables that might be overriding settings
- Verify the order of configuration file loading
- Examine debug logs for provider configuration messages
- Use the `config.Resolve()` method directly to test variable resolution

**Section sources**
- [internal/config/config.go](file://internal/config/config.go#L504-L520)
- [internal/config/resolve_test.go](file://internal/config/resolve_test.go#L24-L260)
- [internal/config/load.go](file://internal/config/load.go#L57-L58)
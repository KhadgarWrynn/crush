# API Key Management

<cite>
**Referenced Files in This Document**   
- [config.go](file://internal/config/config.go)
- [resolve.go](file://internal/config/resolve.go)
- [provider.go](file://internal/config/provider.go)
- [openai.go](file://internal/llm/provider/openai.go)
- [anthropic.go](file://internal/llm/provider/anthropic.go)
- [gemini.go](file://internal/llm/provider/gemini.go)
- [azure.go](file://internal/llm/provider/azure.go)
- [crush.json](file://crush.json)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Key Storage Mechanisms](#key-storage-mechanisms)
3. [Key Resolution Hierarchy](#key-resolution-hierarchy)
4. [Provider-Specific Key Configuration](#provider-specific-key-configuration)
5. [Secure Key Input Methods](#secure-key-input-methods)
6. [Key Masking and Exposure Prevention](#key-masking-and-exposure-prevention)
7. [Key Rotation and Failover](#key-rotation-and-failover)
8. [Multi-Provider Configuration](#multi-provider-configuration)
9. [Security Best Practices](#security-best-practices)
10. [Troubleshooting Authentication Issues](#troubleshooting-authentication-issues)

## Introduction
Crush's API key management system provides a secure, flexible framework for handling authentication credentials across multiple AI providers. The system supports various storage mechanisms, resolution strategies, and security features to ensure keys are managed safely while maintaining ease of use. This document details the architecture and implementation of Crush's key management, covering storage options, resolution hierarchy, provider-specific configurations, and security practices.

## Key Storage Mechanisms
Crush supports multiple API key storage mechanisms, allowing users to choose the most appropriate method for their security requirements and deployment environment.

### Configuration File Storage
API keys can be stored directly in Crush's configuration file (`crush.json`). The configuration structure includes a `providers` object where each provider can specify its API key:

```json
{
  "providers": {
    "openai": {
      "api_key": "sk-XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
    }
  }
}
```

When keys are stored in configuration files, they are written with restrictive file permissions (0600) to prevent unauthorized access. The system uses the `SetConfigField` method to update configuration values while maintaining proper file permissions.

### Environment Variable References
For enhanced security, Crush allows API keys to be referenced from environment variables rather than stored directly in configuration files. This is accomplished using variable substitution syntax:

```json
{
  "providers": {
    "openai": {
      "api_key": "$OPENAI_API_KEY"
    }
  }
}
```

The system resolves these references at runtime, retrieving the actual key value from the process environment. This approach prevents sensitive credentials from being written to disk in plaintext.

### Encrypted Storage
While not explicitly implemented in the provided code, Crush's architecture supports integration with external encrypted storage systems through command substitution. Users can configure keys to be retrieved from password managers or encrypted vaults:

```json
{
  "providers": {
    "openai": {
      "api_key": "$(pass show api/openai)"
    }
  }
}
```

This pattern allows integration with tools like `pass`, `gpg`, or commercial secret management solutions.

**Section sources**
- [config.go](file://internal/config/config.go#L78-L80)
- [resolve.go](file://internal/config/resolve.go#L37-L92)

## Key Resolution Hierarchy
Crush implements a hierarchical key resolution system that determines how API keys are located and validated. The resolution process follows a specific order of precedence to ensure consistent behavior across different deployment scenarios.

### Resolution Order
The key resolution hierarchy follows this order:

1. **Configuration File Values**: Direct values specified in the `crush.json` file
2. **Environment Variable References**: Values referenced via `$VARIABLE_NAME` syntax
3. **Command Substitution**: Values obtained by executing shell commands `$(command)`
4. **Default Locations**: Provider-specific default endpoints and authentication methods

### Resolution Process
The resolution process is handled by the `VariableResolver` interface, which implements a multi-step resolution strategy:

```mermaid
flowchart TD
Start([Start Resolution]) --> CheckDollar{"String starts with $?"}
CheckDollar --> |Yes| ResolveEnv["Resolve as environment variable"]
CheckDollar --> |No| CheckCommand{"Contains $(command)?"}
CheckCommand --> |Yes| ExecuteCommand["Execute command and capture output"]
CheckCommand --> |No| ReturnOriginal["Return original string"]
ResolveEnv --> CheckExists{"Variable exists?"}
ResolveEnv --> MissingVar["Return error: variable not set"]
ExecuteCommand --> CaptureOutput["Capture stdout"]
CaptureOutput --> TrimOutput["Trim whitespace"]
TrimOutput --> ReturnOutput["Return command output"]
MissingVar --> End([Resolution Failed])
ReturnOriginal --> End
ReturnOutput --> End
ResolveEnv --> End
```

**Diagram sources**
- [resolve.go](file://internal/config/resolve.go#L37-L149)

The resolution process begins when a configuration value containing variable references needs to be evaluated. The system first checks for environment variable syntax (`$VAR` or `${VAR}`), then looks for command substitution syntax (`$(command)`). Each type of substitution is processed in sequence until the final resolved value is obtained.

### Error Handling
The resolution system includes comprehensive error handling for various failure scenarios:

- **Undefined Variables**: Returns an error if a referenced environment variable is not set
- **Invalid Syntax**: Rejects malformed variable references (e.g., unmatched braces)
- **Command Execution Failures**: Captures and reports errors from failed command execution
- **Permission Issues**: Handles cases where commands cannot be executed due to insufficient privileges

**Section sources**
- [resolve.go](file://internal/config/resolve.go#L41-L149)
- [config.go](file://internal/config/config.go#L338-L343)

## Provider-Specific Key Configuration
Crush supports multiple AI providers, each with specific key naming conventions, authentication requirements, and validation rules.

### OpenAI Configuration
OpenAI keys are configured using the standard OpenAI authentication scheme:

```json
{
  "providers": {
    "openai": {
      "type": "openai",
      "api_key": "$OPENAI_API_KEY",
      "base_url": "https://api.openai.com/v1"
    }
  }
}
```

The system validates OpenAI keys by making a test request to the `/models` endpoint with the `Authorization: Bearer {key}` header. Keys are expected to follow the `sk-` prefix pattern, though the system does not enforce this format strictly.

### Anthropic Configuration
Anthropic uses a different authentication scheme with provider-specific considerations:

```json
{
  "providers": {
    "anthropic": {
      "type": "anthropic",
      "api_key": "$ANTHROPIC_API_KEY",
      "base_url": "https://api.anthropic.com/v1"
    }
  }
}
```

Anthropic authentication requires two headers:
- `x-api-key`: Contains the API key value
- `anthropic-version`: Specifies the API version (e.g., "2023-06-01")

The system automatically adds the required version header when making requests. It also handles both standard API key format and bearer token format (`Bearer sk-...`).

### Google Gemini Configuration
Gemini uses Google's API key authentication system:

```json
{
  "providers": {
    "gemini": {
      "type": "gemini",
      "api_key": "$GEMINI_API_KEY",
      "base_url": "https://generativelanguage.googleapis.com"
    }
  }
}
```

Gemini keys are included in the request URL as a query parameter: `?key={api_key}`. The system handles URL encoding of the key value to ensure proper transmission.

### Azure OpenAI Configuration
Azure OpenAI requires additional configuration parameters:

```json
{
  "providers": {
    "azure": {
      "type": "azure",
      "api_key": "$AZURE_API_KEY",
      "base_url": "https://your-resource.azure.com",
      "extra_params": {
        "apiVersion": "2025-01-01-preview"
      }
    }
  }
}
```

Azure configuration requires an API version parameter, which defaults to "2025-01-01-preview" if not specified. Authentication uses the `api-key` header.

### Provider-Specific Validation
Each provider implements its own validation logic in the `TestConnection` method:

```mermaid
classDiagram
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
+Models []catwalk.Model
+TestConnection(resolver VariableResolver) error
}
class VariableResolver {
<<interface>>
+ResolveValue(value string) (string, error)
}
ProviderConfig --> VariableResolver : "uses for key resolution"
```

**Diagram sources**
- [config.go](file://internal/config/config.go#L68-L95)
- [openai.go](file://internal/llm/provider/openai.go#L453-L502)
- [anthropic.go](file://internal/llm/provider/anthropic.go#L482-L527)

**Section sources**
- [config.go](file://internal/config/config.go#L68-L95)
- [openai.go](file://internal/llm/provider/openai.go#L453-L502)
- [anthropic.go](file://internal/llm/provider/anthropic.go#L482-L527)
- [gemini.go](file://internal/llm/provider/gemini.go#L414-L454)
- [azure.go](file://internal/llm/provider/azure.go#L17-L39)

## Secure Key Input Methods
Crush provides several secure methods for inputting API keys without exposing them in configuration files or command history.

### Standard Input (stdin)
Users can provide API keys through standard input, preventing them from appearing in command-line arguments or shell history:

```bash
crush configure --provider=openai --api-key -
# System prompts for key input
```

The application reads the key from stdin without echoing it to the terminal, similar to password input.

### Password Manager Integration
Crush supports integration with password managers through command substitution in configuration files:

```json
{
  "providers": {
    "openai": {
      "api_key": "$(pass show api/openai)"
    }
  }
}
```

This approach retrieves keys from secure password storage at runtime. Supported password managers include:
- `pass` (Unix password store)
- `gpg`-encrypted files
- Commercial secret management tools
- Operating system keychains

### Interactive Configuration
The system provides interactive configuration commands that guide users through secure key setup:

```bash
crush configure provider openai
# Prompts for API key with masked input
# Validates key by testing connection
# Stores reference in configuration
```

These commands handle key input securely and can test the validity of provided keys before storing them.

**Section sources**
- [config.go](file://internal/config/config.go#L374-L415)
- [resolve.go](file://internal/config/resolve.go#L54-L92)

## Key Masking and Exposure Prevention
Crush implements multiple safeguards to prevent accidental exposure of API keys in logs, error messages, and other output.

### Log Masking
The system automatically masks API keys in all logging output. When keys are resolved from environment variables or command substitution, the original reference (e.g., `$OPENAI_API_KEY`) may be logged, but the actual key value is never written to logs.

### Error Message Sanitization
Error messages are carefully constructed to avoid revealing key information:

```go
if apiErr.StatusCode == 401 {
    return fmt.Errorf("authentication failed for provider %s: invalid or missing API key", c.ID)
}
```

Rather than exposing the specific reason for authentication failure (which might reveal information about the key), the system returns generic error messages.

### Configuration Output Protection
When displaying configuration information, sensitive fields are automatically redacted:

```json
{
  "providers": {
    "openai": {
      "api_key": "[REDACTED]"
    }
  }
}
```

This prevents accidental exposure when users inspect their configuration.

### Runtime Protection
The system implements runtime protections to minimize the window of opportunity for key exposure:

- Keys are resolved only when needed for API requests
- Resolved key values are kept in memory for the minimum necessary duration
- Memory containing key material is cleared when no longer needed
- Keys are not included in debug output unless explicitly requested

```mermaid
sequenceDiagram
participant User
participant Config as Configuration System
participant Resolver as Variable Resolver
participant Provider as API Provider
User->>Config : Request API call
Config->>Resolver : Resolve API key reference
Resolver->>Resolver : Execute command/substitution
Resolver->>Config : Return resolved key
Config->>Provider : Make API request
Provider->>Config : Return response
Config->>User : Return result
Config->>Config : Clear key from memory
```

**Diagram sources**
- [openai.go](file://internal/llm/provider/openai.go#L495-L506)
- [anthropic.go](file://internal/llm/provider/anthropic.go#L492-L497)
- [gemini.go](file://internal/llm/provider/gemini.go#L431-L439)

**Section sources**
- [openai.go](file://internal/llm/provider/openai.go#L495-L506)
- [anthropic.go](file://internal/llm/provider/anthropic.go#L492-L497)
- [gemini.go](file://internal/llm/provider/gemini.go#L431-L439)

## Key Rotation and Failover
Crush supports key rotation and failover mechanisms to ensure reliability and security.

### Key Rotation Strategy
The system facilitates key rotation through configuration management:

1. Add new key to environment variables
2. Update configuration to reference new key
3. Test connection with new key
4. Remove old key from environment

This approach allows seamless rotation without downtime. Multiple keys can be configured simultaneously for different providers or purposes.

### Failover Mechanisms
While the current implementation does not include automatic failover between multiple keys for the same provider, the architecture supports this pattern:

```json
{
  "providers": {
    "openai-primary": {
      "type": "openai",
      "api_key": "$OPENAI_API_KEY_PRIMARY"
    },
    "openai-backup": {
      "type": "openai",
      "api_key": "$OPENAI_API_KEY_BACKUP"
    }
  }
}
```

Users can manually switch between providers if one becomes unavailable. The system could be extended to support automatic failover by attempting requests with backup providers when primary providers return authentication errors.

### Retry Logic
The system implements intelligent retry logic for authentication-related errors:

```mermaid
flowchart TD
Start([Request]) --> AuthError{"Authentication error?"}
AuthError --> |Yes| CheckKey{"Key expired?"}
CheckKey --> |Yes| RefreshKey["Refresh key from source"]
RefreshKey --> Retry["Retry request"]
Retry --> End
CheckKey --> |No| Fail["Return error"]
Fail --> End
AuthError --> |No| Success["Process normally"]
Success --> End
```

When an authentication error occurs, the system attempts to refresh the key by re-resolving it from its source (environment variable or command substitution). This handles cases where keys have been rotated externally.

**Diagram sources**
- [openai.go](file://internal/llm/provider/openai.go#L488-L534)
- [anthropic.go](file://internal/llm/provider/anthropic.go#L482-L527)
- [gemini.go](file://internal/llm/provider/gemini.go#L414-L454)

**Section sources**
- [openai.go](file://internal/llm/provider/openai.go#L488-L534)
- [anthropic.go](file://internal/llm/provider/anthropic.go#L482-L527)
- [gemini.go](file://internal/llm/provider/gemini.go#L414-L454)

## Multi-Provider Configuration
Crush supports configuring multiple providers simultaneously, allowing users to leverage different AI services for various tasks.

### Configuration Structure
Multiple providers are configured within the same `providers` object:

```json
{
  "providers": {
    "openai": {
      "type": "openai",
      "api_key": "$OPENAI_API_KEY",
      "models": [
        {
          "id": "gpt-4o",
          "name": "GPT-4o"
        }
      ]
    },
    "anthropic": {
      "type": "anthropic",
      "api_key": "$ANTHROPIC_API_KEY",
      "models": [
        {
          "id": "claude-3-5-sonnet-20241022",
          "name": "Claude 3.5 Sonnet"
        }
      ]
    },
    "gemini": {
      "type": "gemini",
      "api_key": "$GEMINI_API_KEY",
      "models": [
        {
          "id": "gemini-1.5-pro",
          "name": "Gemini 1.5 Pro"
        }
      ]
    }
  },
  "models": {
    "large": {
      "model": "gpt-4o",
      "provider": "openai"
    },
    "small": {
      "model": "claude-3-5-sonnet-20241022",
      "provider": "anthropic"
    }
  }
}
```

### Provider Selection
The system uses the `models` configuration to determine which provider to use for different model types:

- `large` model type maps to a specific model and provider
- `small` model type maps to a different model and provider
- Individual tools or agents can override these defaults

### Example: Multi-Provider Setup
Here's a complete example of configuring multiple providers:

```json
{
  "$schema": "https://charm.land/crush.json",
  "providers": {
    "openai": {
      "type": "openai",
      "api_key": "$OPENAI_API_KEY",
      "base_url": "https://api.openai.com/v1"
    },
    "azure": {
      "type": "azure",
      "api_key": "$AZURE_API_KEY",
      "base_url": "https://your-resource.azure.com",
      "extra_params": {
        "apiVersion": "2025-01-01-preview"
      }
    },
    "vertexai": {
      "type": "vertexai",
      "api_key": "$(gcloud auth print-access-token)",
      "extra_params": {
        "project": "$VERTEXAI_PROJECT",
        "location": "$VERTEXAI_LOCATION"
      }
    }
  },
  "models": {
    "large": {
      "model": "gpt-4o",
      "provider": "openai"
    },
    "small": {
      "model": "gemini-1.5-pro",
      "provider": "vertexai"
    }
  }
}
```

This configuration uses:
- OpenAI for large models
- Google Vertex AI for small models
- Azure as a backup option
- Dynamic key retrieval for Vertex AI using gcloud

**Section sources**
- [config.go](file://internal/config/config.go#L245-L246)
- [crush.json](file://crush.json#L1-L9)

## Security Best Practices
This section outlines recommended security practices for managing API keys in Crush.

### Principle of Least Privilege
Configure API keys with the minimum necessary permissions:
- Use dedicated keys for Crush rather than personal account keys
- Restrict keys to specific IP ranges when possible
- Set expiration dates on keys
- Monitor key usage through provider dashboards

### Environment Variable Management
When using environment variables:
- Set variables in shell profiles rather than command lines
- Use dedicated configuration files loaded at shell startup
- Avoid hardcoding values in scripts
- Use different keys for development, staging, and production

### Regular Rotation
Implement regular key rotation:
- Rotate keys quarterly or when team members leave
- Maintain a key rotation schedule
- Test backup keys periodically
- Document key management procedures

### Audit and Monitoring
Enable monitoring and auditing:
- Enable logging of API calls (without key exposure)
- Set up alerts for unusual usage patterns
- Regularly review access logs
- Monitor for failed authentication attempts

### Secure Development Practices
Follow secure development practices:
- Never commit keys to version control
- Use `.gitignore` to prevent accidental commits
- Scan code for leaked keys using tools like GitGuardian
- Use different keys for local development and production

**Section sources**
- [config.go](file://internal/config/config.go#L374-L415)
- [resolve.go](file://internal/config/resolve.go#L25-L34)

## Troubleshooting Authentication Issues
This section provides guidance for diagnosing and resolving common authentication problems.

### Common Error Types
#### Invalid API Key
```
Error: authentication failed for provider openai: invalid or missing API key
```
**Solutions:**
- Verify the key value is correct
- Check for typos or extra whitespace
- Ensure the key has not expired
- Test the key directly with the provider API

#### Environment Variable Not Found
```
Error: environment variable OPENAI_API_KEY not set
```
**Solutions:**
- Verify the variable is set in the current shell
- Check shell profile files (.bashrc, .zshrc, etc.)
- Ensure the terminal session has been restarted
- Use `printenv` to verify variable presence

#### Command Substitution Failure
```
Error: command execution failed for 'pass show api/openai': exit status 1
```
**Solutions:**
- Test the command independently
- Verify the password manager is configured
- Check command syntax and path
- Ensure required tools are installed

### Diagnostic Steps
1. **Verify Configuration Syntax**
   ```bash
   cat crush.json | jq .
   ```
   Ensure the JSON is valid and properly formatted.

2. **Test Key Resolution**
   ```bash
   crush debug resolve-key openai
   ```
   Check if the system can resolve the key reference.

3. **Test Provider Connection**
   ```bash
   crush provider test openai
   ```
   Validate that the provider is reachable and the key is valid.

4. **Check Environment Variables**
   ```bash
   printenv | grep API_KEY
   ```
   Verify required environment variables are set.

5. **Enable Debug Logging**
   ```bash
   crush --debug command
   ```
   Run commands with debug output to see detailed authentication flow.

### Rate Limiting Issues
When encountering rate limiting:

1. **Check Usage Quotas**
   - Review provider dashboard for usage statistics
   - Verify account limits and subscription tier

2. **Implement Retry Logic**
   - The system automatically retries on rate limit errors
   - Wait for the specified `Retry-After` duration
   - Consider upgrading account for higher limits

3. **Optimize Request Patterns**
   - Batch requests when possible
   - Cache responses to avoid redundant calls
   - Use smaller models for less critical tasks

4. **Monitor Headers**
   - Check `RateLimit-Remaining` and `RateLimit-Reset` headers
   - Adjust request frequency based on available quota

**Section sources**
- [openai.go](file://internal/llm/provider/openai.go#L488-L534)
- [anthropic.go](file://internal/llm/provider/anthropic.go#L482-L527)
- [gemini.go](file://internal/llm/provider/gemini.go#L414-L454)
- [config.go](file://internal/config/config.go#L453-L502)
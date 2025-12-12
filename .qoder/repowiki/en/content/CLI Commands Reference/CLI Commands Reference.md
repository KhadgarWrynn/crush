# CLI Commands Reference

<cite>
**Referenced Files in This Document**   
- [main.go](file://main.go)
- [internal/cmd/root.go](file://internal/cmd/root.go)
- [internal/cmd/run.go](file://internal/cmd/run.go)
- [internal/cmd/logs.go](file://internal/cmd/logs.go)
- [internal/cmd/schema.go](file://internal/cmd/schema.go)
- [internal/app/app.go](file://internal/app/app.go)
- [internal/config/config.go](file://internal/config/config.go)
</cite>

## Table of Contents
1. [Root Command: crush](#root-command-crush)
2. [crush run - Non-Interactive Execution](#crush-run---non-interactive-execution)
3. [crush logs - View Execution History](#crush-logs---view-execution-history)
4. [crush schema - Output JSON Schema](#crush-schema---output-json-schema)
5. [Command Architecture and Integration](#command-architecture-and-integration)
6. [Error Conditions and Exit Codes](#error-conditions-and-exit-codes)
7. [Scripting and Automation Use Cases](#scripting-and-automation-use-cases)

## Root Command: crush

The `crush` command serves as the primary entry point for the terminal-based AI assistant. When executed without subcommands, it launches an interactive TUI (Text User Interface) session for conversational development assistance.

**Syntax**
```bash
crush [flags]
```

**Global Flags**
- `--config`: Not explicitly defined; configuration is managed via `crush.json` in the working directory
- `--verbose`: Not directly implemented; use `--debug` for detailed output
- `--debug` or `-d`: Enables debug logging mode for detailed runtime information
- `--cwd` or `-c`: Specifies the current working directory (defaults to current directory)
- `--data-dir` or `-D`: Sets a custom data directory (defaults to `.crush/`)
- `--yolo` or `-y`: Automatically accepts all permission requests (dangerous mode)
- `--help` or `-h`: Displays help information

**Return Values**
- Returns `0` on successful execution
- Returns `1` on error or failure

**Exit Codes**
- `0`: Success
- `1`: General error or failure to initialize

**Usage Example**
```bash
# Launch interactive mode
crush

# Launch with debug logging
crush --debug

# Launch in specific project directory
crush --cwd /path/to/project --debug
```

**Section sources**
- [internal/cmd/root.go](file://internal/cmd/root.go#L20-L187)
- [main.go](file://main.go#L1-L32)

## crush run - Non-Interactive Execution

The `crush run` command enables non-interactive execution of AI prompts, ideal for scripting and automation workflows. It processes a single prompt and exits, returning the AI response to stdout.

**Syntax**
```bash
crush run [prompt...] [flags]
```

**Parameters**
- `prompt...`: One or more strings forming the AI prompt. Can be provided as arguments or piped from stdin.
- `--quiet` or `-q`: Hides the spinner animation during processing.

**Integration with App Service**
The command integrates with the internal `App` service through:
- `setupApp()`: Initializes the application context, configuration, and database connection
- `App.RunNonInteractive()`: Executes the prompt processing flow
- `Config.IsConfigured()`: Validates that at least one AI provider is configured

**Return Values**
- Outputs AI response to stdout on success
- Returns `0` on successful execution
- Returns non-zero on error

**Exit Codes**
- `0`: Success
- `1`: Configuration error or failed execution

**Usage Examples**
```bash
# Run a simple prompt
crush run "Explain the use of context in Go"

# Pipe input from another command
echo "What does this function do?" | cat function.go - | crush run

# Run with quiet mode
crush run -q "Generate unit tests for this code"
```

**Expected Output**
```
In Go, the context package provides a way to carry deadlines, cancellation signals, and other request-scoped values across API boundaries and between goroutines...
```

**Section sources**
- [internal/cmd/run.go](file://internal/cmd/run.go#L1-L59)
- [internal/app/app.go](file://internal/app/app.go#L188-L300)

## crush logs - View Execution History

The `crush logs` command provides access to the application's log files for debugging and monitoring purposes. It supports both static viewing and real-time log tailing.

**Syntax**
```bash
crush logs [flags]
```

**Parameters**
- `--follow` or `-f`: Follows log output in real-time (similar to `tail -f`)
- `--tail` or `-t`: Shows only the last N lines of logs (default: 1000)

**Filtering Capabilities**
- Automatically detects and reads from the log file at `<data-directory>/logs/crush.log`
- Filters log entries by severity level (INFO, DEBUG, ERROR, WARN)
- Formats structured JSON logs into human-readable output
- Displays source file and line number information when available

**Return Values**
- Outputs formatted log entries to stdout
- Returns `0` on successful execution
- Returns non-zero on error

**Exit Codes**
- `0`: Success
- `1`: Failed to read logs or invalid parameters

**Usage Examples**
```bash
# Show last 1000 lines of logs
crush logs

# Show last 50 lines of logs
crush logs --tail 50

# Follow logs in real-time
crush logs --follow

# Combine with grep for filtering
crush logs --tail 1000 | grep ERROR
```

**Expected Output**
```
INFO  [2025-04-24 10:30:45] Starting Crush application
DEBUG [2025-04-24 10:30:45] Connected to database
INFO  [2025-04-24 10:30:46] Created session for non-interactive run session_id=abc123
ERROR [2025-04-24 10:30:47] Failed to connect to provider status=401
```

**Section sources**
- [internal/cmd/logs.go](file://internal/cmd/logs.go#L1-L213)

## crush schema - Output JSON Schema

The `crush schema` command generates a JSON Schema document that describes the structure and constraints of the `crush.json` configuration file.

**Syntax**
```bash
crush schema
```

**Parameters**
- No parameters or flags (command is hidden from normal help output)

**Integration with Config Service**
- Uses the `invopop/jsonschema` library to reflect on the `config.Config` struct
- Generates schema based on struct tags and jsonschema annotations
- Outputs indented JSON to stdout

**Return Values**
- Outputs JSON Schema document to stdout
- Returns `0` on successful execution
- Returns non-zero on error

**Exit Codes**
- `0`: Success
- `1`: Failed to generate schema

**Usage Example**
```bash
# Generate configuration schema
crush schema > schema.json

# Validate configuration file
crush schema | jsonschema -i crush.json -
```

**Expected Output**
```json
{
  "type": "object",
  "properties": {
    "models": {
      "type": "object",
      "description": "Model configurations for different model types",
      "properties": {
        "large": {
          "type": "object",
          "properties": {
            "model": {
              "type": "string",
              "description": "The model ID as used by the provider API"
            },
            "provider": {
              "type": "string",
              "description": "The model provider ID that matches a key in the providers config"
            }
          },
          "required": ["model", "provider"]
        }
      }
    },
    "providers": {
      "type": "object",
      "description": "AI provider configurations",
      "additionalProperties": {
        "type": "object",
        "properties": {
          "id": { "type": "string" },
          "name": { "type": "string" },
          "base_url": { "type": "string", "format": "uri" },
          "type": {
            "type": "string",
            "enum": ["openai", "anthropic", "gemini", "azure", "vertexai"]
          },
          "api_key": { "type": "string" }
        },
        "required": ["type"]
      }
    }
  }
}
```

**Section sources**
- [internal/cmd/schema.go](file://internal/cmd/schema.go#L1-L31)
- [internal/config/config.go](file://internal/config/config.go#L1-L521)

## Command Architecture and Integration

The CLI commands are structured using the Cobra framework, with a clear separation between command definitions and business logic implementation.

**Cobra Command Structure in root.go**
```mermaid
graph TD
rootCmd[rootCmd: *cobra.Command] --> runCmd[runCmd: *cobra.Command]
rootCmd --> logsCmd[logsCmd: *cobra.Command]
rootCmd --> schemaCmd[schemaCmd: *cobra.Command]
rootCmd --> init[init function]
rootCmd --> Execute[Execute function]
setupApp[setupApp function] --> config[config.Init]
setupApp --> db[db.Connect]
setupApp --> app[app.New]
```

**Diagram sources**
- [internal/cmd/root.go](file://internal/cmd/root.go#L20-L187)

**Section sources**
- [internal/cmd/root.go](file://internal/cmd/root.go#L20-L187)

### Command Registration and Persistent Flags

The root command in `root.go` establishes the foundation for all CLI operations:

- **Persistent Flags**: Available to all subcommands
  - `--cwd`: Current working directory
  - `--data-dir`: Custom data directory
  - `--debug`: Debug mode

- **Regular Flags**: Specific to root command
  - `--help`: Help display
  - `--yolo`: Auto-accept permissions

- **Subcommand Registration**: Uses `rootCmd.AddCommand()` to register `run`, `logs`, and `schema` commands

### Integration Points with Internal Services

**App Service Integration**
```mermaid
sequenceDiagram
participant CLI as Command Line
participant Root as rootCmd
participant Setup as setupApp()
participant Config as config.Init()
participant DB as db.Connect()
participant App as app.New()
CLI->>Root : Execute()
Root->>Setup : setupApp(cmd)
Setup->>Config : config.Init(cwd, dataDir, debug)
Setup->>DB : db.Connect(ctx, dataDir)
Setup->>App : app.New(ctx, conn, cfg)
App-->>Setup : *App
Setup-->>Root : *App
Root->>TUI : tea.NewProgram(tui.New(app))
```

**Diagram sources**
- [internal/cmd/root.go](file://internal/cmd/root.go#L100-L150)
- [internal/app/app.go](file://internal/app/app.go#L1-L50)

**Section sources**
- [internal/cmd/root.go](file://internal/cmd/root.go#L100-L187)
- [internal/app/app.go](file://internal/app/app.go#L1-L347)

### Configuration and Dependency Flow

The initialization process follows a strict dependency chain:

1. **Command Execution**: `Execute()` called from `main.go`
2. **App Setup**: `setupApp()` initializes core services
3. **Configuration Loading**: `config.Init()` reads and validates configuration
4. **Database Connection**: `db.Connect()` establishes database connection
5. **Application Instance**: `app.New()` creates the main application object

This architecture ensures that all commands share the same initialization logic and service instances.

## Error Conditions and Exit Codes

The CLI handles various error conditions with appropriate messaging and exit codes.

**Invalid Session Errors**
- Occurs when attempting to run commands with invalid or non-existent sessions
- Handled by `App.RunNonInteractive()` which validates session creation
- Returns descriptive error message: `"failed to create session for non-interactive mode"`

**Failed Tool Execution**
- Triggered when AI agent tools (bash, view, edit, etc.) fail
- Propagated through the agent result channel
- Results in error message: `"agent processing failed: [error details]"`

**Configuration Errors**
- No providers configured: `"no providers configured - please run 'crush' to set up a provider interactively"`
- Invalid API keys: `"failed to connect to provider status=401"`
- Missing configuration file: Handled by creating default configuration

**General Error Handling Pattern**
```go
if err != nil {
    return fmt.Errorf("descriptive context: %w", err)
}
```

All errors are wrapped with contextual information and returned to Cobra, which handles logging and exit code setting.

**Section sources**
- [internal/app/app.go](file://internal/app/app.go#L200-L250)
- [internal/cmd/run.go](file://internal/cmd/run.go#L30-L40)

## Scripting and Automation Use Cases

The CLI is designed to support various scripting and automation scenarios.

### Non-Interactive Workflows
```bash
#!/bin/bash
# analyze_code.sh
FILE_PATH="$1"
PROMPT="Analyze the following code and suggest improvements:\n\n$(cat $FILE_PATH)"
crush run --quiet "$PROMPT"
```

### CI/CD Integration
```yaml
# .github/workflows/ai-review.yml
- name: AI Code Review
  run: |
    echo "Generating AI review for changes"
    git diff HEAD~1 | crush run "Review these code changes and suggest improvements" > review.md
    echo "Review generated in review.md"
```

### Log Monitoring Script
```bash
#!/bin/bash
# monitor_errors.sh
echo "Monitoring Crush logs for errors..."
crush logs --follow | grep --line-buffered "ERROR"
```

### Configuration Validation
```bash
#!/bin/bash
# validate_config.sh
echo "Validating crush.json configuration..."
crush schema | jsonschema -i crush.json - 
if [ $? -eq 0 ]; then
    echo "Configuration is valid"
else
    echo "Configuration validation failed"
    exit 1
fi
```

### Batch Processing
```bash
#!/bin/bash
# batch_documentation.sh
for file in src/*.go; do
    echo "Generating documentation for $file"
    crush run "Generate documentation for this Go function" < "$file" > "docs/$(basename $file .go).md"
done
```

These use cases leverage the CLI's ability to process stdin, output to stdout, and operate in quiet mode, making it suitable for integration into larger automation pipelines.

**Section sources**
- [internal/cmd/run.go](file://internal/cmd/run.go#L1-L59)
- [internal/app/app.go](file://internal/app/app.go#L188-L300)
- [internal/cmd/logs.go](file://internal/cmd/logs.go#L1-L213)
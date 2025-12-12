# Getting Started

<cite>
**Referenced Files in This Document**   
- [main.go](file://main.go)
- [root.go](file://internal/cmd/root.go)
- [init.go](file://internal/config/init.go)
- [config.go](file://internal/config/config.go)
- [schema.json](file://schema.json)
- [crush.json](file://crush.json)
- [Taskfile.yaml](file://Taskfile.yaml)
</cite>

## Table of Contents
1. [Installation](#installation)
2. [Initialization and Configuration](#initialization-and-configuration)
3. [Setting API Keys](#setting-api-keys)
4. [Running Crush](#running-crush)
5. [Basic Usage Workflow](#basic-usage-workflow)
6. [Common Flags](#common-flags)
7. [First-Run Experience](#first-run-experience)
8. [Configuration Validation](#configuration-validation)
9. [Troubleshooting Common Issues](#troubleshooting-common-issues)
10. [Further Exploration](#further-exploration)

## Installation

Crush can be installed through multiple methods depending on your environment and preferences.

### Package Managers

Install Crush using your preferred package manager:

```bash
# Homebrew (macOS/Linux)
brew install charmbracelet/tap/crush

# NPM
npm install -g @charmland/crush

# Arch Linux
yay -S crush-bin

# Nix
nix run github:numtide/nix-ai-tools#crush

# Debian/Ubuntu
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://repo.charm.sh/apt/gpg.key | sudo gpg --dearmor -o /etc/apt/keyrings/charm.gpg
echo "deb [signed-by=/etc/apt/keyrings/charm.gpg] https://repo.charm.sh/apt/ * *" | sudo tee /etc/apt/sources.list.d/charm.list
sudo apt update && sudo apt install crush

# Fedora/RHEL
echo '[charm]
name=Charm
baseurl=https://repo.charm.sh/yum/
enabled=1
gpgcheck=1
gpgkey=https://repo.charm.sh/yum/gpg.key' | sudo tee /etc/yum.repos.d/charm.repo
sudo yum install crush

# Windows (Winget)
winget install charmbracelet.crush

# Windows (Scoop)
scoop bucket add charm https://github.com/charmbracelet/scoop-bucket.git
scoop install crush
```

### Direct Installation

Alternatively, download pre-built binaries from the [releases page](https://github.com/charmbracelet/crush/releases) for Linux, macOS, Windows, FreeBSD, OpenBSD, or NetBSD.

### Go Installation

If you have Go installed, you can build from source:

```bash
go install github.com/charmbracelet/crush@latest
```

### Building from Source with Taskfile

The project includes a `Taskfile.yaml` for building and managing development tasks:

```bash
# Install Task runner (if not already installed)
# macOS: brew install go-task/tap/go-task
# Linux: snap install task --classic

# Build Crush from source
task build

# Run tests
task test

# Install locally
task install
```

**Section sources**
- [Taskfile.yaml](file://Taskfile.yaml)

## Initialization and Configuration

After installation, initialize Crush to generate the configuration file.

### Using `crush init`

Run the initialization command:

```bash
crush init
```

This command creates a `crush.json` configuration file in your current directory with default settings.

The configuration follows a hierarchy with the following precedence:
1. `.crush.json` (project-specific, highest priority)
2. `crush.json` (project-specific)
3. `$HOME/.config/crush/crush.json` (global configuration)

### Sample Configuration

A basic `crush.json` file:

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

This configuration enables the Go language server (`gopls`) for enhanced code context.

**Section sources**
- [crush.json](file://crush.json)
- [init.go](file://internal/config/init.go#L1-L50)

## Setting API Keys

Crush requires API keys for AI providers. You can set these via environment variables or in the configuration file.

### Environment Variables

Set API keys using environment variables:

| Environment Variable       | Provider                                           |
| -------------------------- | -------------------------------------------------- |
| `ANTHROPIC_API_KEY`        | Anthropic                                          |
| `OPENAI_API_KEY`           | OpenAI                                             |
| `OPENROUTER_API_KEY`       | OpenRouter                                         |
| `GEMINI_API_KEY`           | Google Gemini                                      |
| `VERTEXAI_PROJECT`         | Google Cloud VertexAI (Gemini)                     |
| `VERTEXAI_LOCATION`        | Google Cloud VertexAI (Gemini)                     |
| `GROQ_API_KEY`             | Groq                                               |
| `AWS_ACCESS_KEY_ID`        | AWS Bedrock (Claude)                               |
| `AWS_SECRET_ACCESS_KEY`    | AWS Bedrock (Claude)                               |
| `AWS_REGION`               | AWS Bedrock (Claude)                               |
| `AZURE_OPENAI_ENDPOINT`    | Azure OpenAI models                                |
| `AZURE_OPENAI_API_KEY`     | Azure OpenAI models                                |
| `AZURE_OPENAI_API_VERSION` | Azure OpenAI models                                |

Example:
```bash
export OPENAI_API_KEY="your-openai-key-here"
export ANTHROPIC_API_KEY="your-anthropic-key-here"
```

### Configuration File

You can also specify API keys in `crush.json`:

```json
{
  "$schema": "https://charm.land/crush.json",
  "providers": {
    "openai": {
      "api_key": "$OPENAI_API_KEY",
      "models": [
        {
          "id": "gpt-4o",
          "name": "GPT-4o",
          "context_window": 128000
        }
      ]
    }
  }
}
```

Note the use of `$VARIABLE_NAME` syntax for environment variable expansion.

**Section sources**
- [config.go](file://internal/config/config.go#L100-L150)
- [provider.go](file://internal/config/provider.go)

## Running Crush

Crush supports both interactive and non-interactive modes.

### Interactive Mode

Launch the interactive terminal interface:

```bash
crush
```

This starts the TUI (Text User Interface) where you can chat with the AI assistant, view code context, and manage sessions.

### Non-Interactive Mode

Run a single prompt without entering interactive mode:

```bash
crush run "Explain how to reverse a linked list in Go"
```

This executes the prompt and returns the AI response directly in the terminal.

### Specifying Working Directory

Use the `-c` flag to specify a working directory:

```bash
crush -c /path/to/project "Analyze the main package"
```

**Section sources**
- [root.go](file://internal/cmd/root.go#L20-L50)
- [run.go](file://internal/cmd/run.go)

## Basic Usage Workflow

Let's walk through a simple workflow to demonstrate Crush's capabilities.

### Step 1: Ask a Coding Question

In interactive mode, ask a question:

```
How would I implement a binary search algorithm in Python?
```

The AI will respond with an explanation and code example.

### Step 2: View AI Response

The response appears in the chat interface with syntax-highlighted code:

```python
def binary_search(arr, target):
    left, right = 0, len(arr) - 1
    
    while left <= right:
        mid = (left + right) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    
    return -1
```

### Step 3: Accept a Suggested File Edit

If the AI suggests creating or modifying a file, it will present a diff. You can accept the changes by confirming the edit.

For example, if asked to create a utility file:

```
Would you like me to create a file `utils/search.py` with this implementation?
```

Confirming will create the file with the suggested code.

**Section sources**
- [app.go](file://internal/app/app.go)
- [tui.go](file://internal/tui/tui.go)

## Common Flags

Crush supports several command-line flags to customize behavior.

### Model Selection

Specify a particular model:

```bash
crush --model gpt-4o
crush run "Summarize this code" --model claude-3-sonnet
```

### Provider Selection

Specify which AI provider to use:

```bash
crush --provider anthropic
crush run "Generate test cases" --provider openai
```

### Session Management

Work with specific sessions:

```bash
crush --session "api-refactor"
crush run "Update documentation" --session "docs-update"
```

Sessions allow you to maintain separate contexts for different tasks.

### Debug Mode

Enable debug logging:

```bash
crush --debug
crush -d  # shorthand
```

This provides detailed logs of AI interactions and system operations.

### YOLO Mode

Automatically accept all permissions (use with caution):

```bash
crush --yolo
crush -y  # shorthand
```

This bypasses permission prompts for tool execution.

**Section sources**
- [root.go](file://internal/cmd/root.go#L30-L46)
- [schema.go](file://internal/cmd/schema.go)

## First-Run Experience

When running Crush for the first time, several initialization steps occur automatically.

### Configuration Creation

If no `crush.json` file exists, Crush will:
1. Create a default configuration file
2. Set up the data directory (`.crush` by default)
3. Initialize the SQLite database for session storage

### Database Initialization

Crush uses SQLite to store:
- Chat sessions
- Message history
- File state
- Metadata

The database is initialized with the following tables:
- `sessions` - stores session metadata
- `messages` - stores chat messages
- `files` - stores file content and state

Database migrations are applied automatically from the `internal/db/migrations` directory.

### Data Directory Structure

After first run, your project will have:

```
.project-root/
├── crush.json
└── .crush/
    ├── crush.db          # SQLite database
    ├── logs/
    │   └── crush.log     # Log file
    └── .gitignore        # Prevents database from being committed
```

The `.gitignore` file in `.crush/` contains `*` to prevent the entire directory from being committed to version control.

**Section sources**
- [root.go](file://internal/cmd/root.go#L157-L186)
- [db.go](file://internal/db/db.go)
- [connect.go](file://internal/db/connect.go)

## Configuration Validation

Crush uses JSON Schema to validate configuration files.

### Schema Reference

The `crush.json` file should include a `$schema` reference:

```json
{
  "$schema": "https://charm.land/crush.json"
}
```

This enables IDE support with autocompletion and error checking.

### Schema Structure

The schema is defined in `schema.json` and includes validation for:

- **Providers**: OpenAI, Anthropic, Gemini, Azure, VertexAI
- **LSP configurations**: Language server settings
- **MCP servers**: Model Context Protocol integrations
- **Permissions**: Tool execution policies
- **Options**: Application behavior settings

### Validation Rules

Key validation rules include:

- Required fields for providers (`type`, `api_key`)
- Model requirements (`id`, `name`, `context_window`)
- LSP server requirements (`command`)
- Enumerated values for type fields
- Type checking for all configuration values

Invalid configurations will produce clear error messages indicating the specific issue and location.

```mermaid
flowchart TD
A["Load crush.json"] --> B["Parse JSON"]
B --> C{"Valid JSON?"}
C --> |No| D["Show parse error"]
C --> |Yes| E["Validate against schema"]
E --> F{"Valid against schema?"}
F --> |No| G["Show validation error<br/>with path and message"]
F --> |Yes| H["Load configuration"]
H --> I["Initialize application"]
style D fill:#f8d7da,stroke:#df5b66
style G fill:#f8d7da,stroke:#df5b66
style H fill:#d1e7dd,stroke:#4a9e5d
style I fill:#d1e7dd,stroke:#4a9e5d
```

**Diagram sources**
- [schema.json](file://schema.json)
- [load.go](file://internal/config/load.go)

**Section sources**
- [schema.json](file://schema.json)
- [config.go](file://internal/config/config.go)

## Troubleshooting Common Issues

### Missing API Keys

**Symptom**: "No provider available" or "API key not found" errors.

**Solution**: 
1. Verify environment variables are set:
   ```bash
   echo $OPENAI_API_KEY  # Should not be empty
   ```
2. Check that variables are exported in your shell session
3. Alternatively, add keys to `crush.json` configuration

### SQLite Permissions

**Symptom**: "Failed to open database" or permission errors.

**Solution**:
1. Check directory permissions:
   ```bash
   ls -la .crush/
   ```
2. Ensure your user owns the directory:
   ```bash
   chmod 700 .crush/
   chmod 600 .crush/crush.db
   ```
3. Verify disk space is available

### LSP Not Starting

**Symptom**: Language server features not working.

**Solution**:
1. Verify the LSP binary is installed:
   ```bash
   which gopls  # For Go
   which typescript-language-server  # For TypeScript
   ```
2. Check `crush.json` configuration:
   ```json
   {
     "lsp": {
       "go": {
         "command": "gopls"
       }
     }
   }
   ```
3. Ensure the command is in your PATH

### Network Issues

**Symptom**: Timeouts when connecting to AI providers.

**Solution**:
1. Check internet connectivity
2. Verify API endpoints are accessible:
   ```bash
   curl -H "Authorization: Bearer $OPENAI_API_KEY" https://api.openai.com/v1/models
   ```
3. Check for firewall restrictions

**Section sources**
- [config.go](file://internal/config/config.go)
- [db.go](file://internal/db/db.go)
- [provider.go](file://internal/config/provider.go)

## Further Exploration

For more detailed information, explore these resources:

### Configuration Reference

The complete configuration schema is documented in `schema.json`, which defines all available options for:
- AI providers
- Language servers (LSP)
- Model Context Protocol (MCP) servers
- Tool permissions
- Application options

### CLI Commands

Additional CLI commands available:
```bash
crush logs          # View application logs
crush logs --follow # Stream logs in real-time
crush version       # Show version information
```

### Advanced Features

Explore advanced capabilities:
- **Session persistence**: Save and restore work contexts
- **LSP integration**: Enhanced code understanding
- **MCP servers**: Extend AI capabilities
- **Custom providers**: Configure local or private AI models

**Section sources**
- [schema.json](file://schema.json)
- [root.go](file://internal/cmd/root.go)
- [logs.go](file://internal/cmd/logs.go)
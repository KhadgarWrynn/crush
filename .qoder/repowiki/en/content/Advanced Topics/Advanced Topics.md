# Advanced Topics

<cite>
**Referenced Files in This Document**   
- [main.go](file://main.go)
- [config.go](file://internal/config/config.go)
- [prompt.go](file://internal/llm/prompt/prompt.go)
- [coder.go](file://internal/llm/prompt/coder.go)
- [agent.go](file://internal/llm/agent/agent.go)
- [tools.go](file://internal/llm/tools/tools.go)
- [lsp.go](file://internal/app/lsp.go)
- [shell.go](file://internal/shell/shell.go)
- [Taskfile.yaml](file://Taskfile.yaml)
- [crush.json](file://crush.json)
- [anthropic.md](file://internal/llm/prompt/anthropic.md)
- [openai.md](file://internal/llm/prompt/openai.md)
- [v2.md](file://internal/llm/prompt/v2.md)
- [db.go](file://internal/db/db.go)
- [session.go](file://internal/session/session.go)
</cite>

## Table of Contents
1. [Custom Prompt Engineering and Template Overrides](#custom-prompt-engineering-and-template-overrides)
2. [Environment Integration with Shell Profiles and IDEs](#environment-integration-with-shell-profiles-and-ides)
3. [Performance Tuning: Caching and Connection Pooling](#performance-tuning-caching-and-connection-pooling)
4. [Debugging Techniques: Verbose Logging and Trace Output](#debugging-techniques-verbose-logging-and-trace-output)
5. [Configuration Management for Team Environments](#configuration-management-for-team-environments)
6. [Extending Crush with Custom Tools and Agents](#extending-crush-with-custom-tools-and-agents)
7. [Taskfile.yaml for Development Tasks and Builds](#taskfileyaml-for-development-tasks-and-builds)
8. [Complex Workflows with Multiple Agents and Tools](#complex-workflows-with-multiple-agents-and-tools)
9. [Optimization Tips for Large Codebases and Slow Networks](#optimization-tips-for-large-codebases-and-slow-networks)
10. [Internationalization and Localization Considerations](#internationalization-and-localization-considerations)

## Custom Prompt Engineering and Template Overrides

Crush supports dynamic prompt engineering through provider-specific templates stored in `internal/llm/prompt/`. These templates are embedded into the binary and selected based on the active LLM provider (e.g., Anthropic, OpenAI, Gemini). The system allows for template overrides via environment variables and configuration files.

The `CoderPrompt` function in `coder.go` dynamically selects the appropriate prompt template based on the provider and environment flags such as `CRUSH_CODER_V2`. This enables users to test experimental prompt versions without modifying source code.

Prompt templates are written in Markdown and embedded using Go’s `//go:embed` directive. Supported templates include:
- `anthropic.md`: Optimized for Anthropic’s Claude models
- `openai.md`: Tailored for OpenAI’s GPT models
- `gemini.md`: Designed for Google’s Gemini
- `v2.md`: Experimental unified prompt format

Users can override default prompts by modifying the configuration or setting environment variables. For example, setting `CRUSH_CODER_V2=true` forces the use of the `v2.md` template regardless of the provider.

```mermaid
classDiagram
class PromptManager {
+string selectedTemplate
+map[string]string templates
+SelectPrompt(provider string) string
+OverrideWithEnv() void
}
class TemplateLoader {
+LoadEmbedded() map[string]string
+ApplyOverrides(config Config) map[string]string
}
PromptManager --> TemplateLoader : "uses"
```

**Diagram sources**
- [coder.go](file://internal/llm/prompt/coder.go#L1-L104)
- [prompt.go](file://internal/llm/prompt/prompt.go#L1-L50)

**Section sources**
- [coder.go](file://internal/llm/prompt/coder.go#L1-L104)
- [anthropic.md](file://internal/llm/prompt/anthropic.md#L1-L109)
- [openai.md](file://internal/llm/prompt/openai.md#L1-L97)
- [v2.md](file://internal/llm/prompt/v2.md#L1-L268)

## Environment Integration with Shell Profiles and IDEs

Crush integrates seamlessly with shell environments and IDEs through persistent shell sessions and LSP (Language Server Protocol) support. The `shell` package manages long-running shell processes that preserve environment state across commands.

Shell integration is configured via `crush.json` using the `shell` key:
```json
{
  "shell": {
    "persistent": true,
    "init_command": "source ~/.env && export PS1='crush> '"
  }
}
```

For IDE integration, Crush uses LSP to provide semantic context from language servers. LSP configurations are defined in `crush.json` under the `lsp` key:
```json
{
  "lsp": {
    "go": {
      "command": "gopls",
      "args": ["--mode=stdio"]
    }
  }
}
```

The LSP client in `internal/app/lsp.go` establishes bidirectional communication with language servers, enabling Crush to access real-time diagnostics, symbol definitions, and code navigation data.

```mermaid
sequenceDiagram
participant User
participant Crush as Crush CLI
participant Shell as Persistent Shell
participant LSPClient as LSP Client
participant LanguageServer as Language Server (e.g., gopls)
User->>Crush : Run command
Crush->>Shell : Execute in persistent session
Shell-->>Crush : Return output
Crush->>LSPClient : Request file context
LSPClient->>LanguageServer : Send LSP request
LanguageServer-->>LSPClient : Return diagnostics/symbols
LSPClient-->>Crush : Provide enriched context
Crush-->>User : Display result with context
```

**Diagram sources**
- [shell.go](file://internal/shell/shell.go#L1-L50)
- [lsp.go](file://internal/app/lsp.go#L1-L30)

**Section sources**
- [shell.go](file://internal/shell/shell.go#L1-L50)
- [lsp.go](file://internal/app/lsp.go#L1-L30)

## Performance Tuning: Caching and Connection Pooling

Crush implements performance optimizations through database-backed session storage and connection reuse. The `db` package uses SQLite with connection pooling to manage session state, message history, and file metadata.

Database connections are managed by `internal/db/db.go` using Go’s `sql.DB` with configurable connection limits:
```go
db.SetMaxOpenConns(10)
db.SetMaxIdleConns(5)
db.SetConnMaxLifetime(time.Hour)
```

Caching is disabled for Amazon Bedrock but can be configured for other providers via cost and caching parameters in `crush.json`:
```json
{
  "providers": {
    "openai": {
      "models": [
        {
          "id": "gpt-4-turbo",
          "cost_per_1m_in_cached": 0.07,
          "cost_per_1m_out_cached": 0.14
        }
      ]
    }
  }
}
```

For local models like Ollama or LM Studio, Crush minimizes latency by maintaining persistent HTTP connections to the local API endpoint (`http://localhost:11434/v1`).

```mermaid
flowchart TD
Start([Request Initiated]) --> CheckCache["Check Local Cache"]
CheckCache --> CacheHit{"Cache Hit?"}
CacheHit --> |Yes| ReturnCached["Return Cached Response"]
CacheHit --> |No| ConnectDB["Acquire DB Connection"]
ConnectDB --> QueryDB["Query Session/Message Data"]
QueryDB --> ProcessData["Process Request with LLM"]
ProcessData --> StoreResult["Store Result in DB"]
StoreResult --> ReleaseConn["Release DB Connection"]
ReleaseConn --> ReturnResult["Return Response"]
ReturnCached --> End([Exit])
ReturnResult --> End
```

**Diagram sources**
- [db.go](file://internal/db/db.go#L1-L50)
- [config.go](file://internal/config/config.go#L1-L30)

**Section sources**
- [db.go](file://internal/db/db.go#L1-L50)
- [config.go](file://internal/config/config.go#L1-L30)

## Debugging Techniques: Verbose Logging and Trace Output

Crush provides comprehensive logging through the `logs` command and debug flags. Logs are stored in `./.crush/logs/crush.log` and can be viewed using:
```bash
crush logs --tail 1000 --follow
```

Verbose logging is enabled via the `--debug` flag or configuration:
```json
{
  "options": {
    "debug": true,
    "debug_lsp": true
  }
}
```

The logging system in `internal/log/log.go` captures:
- LLM API requests/responses
- Tool execution traces
- LSP communication
- Configuration loading steps
- Session state changes

For performance profiling, Crush supports Go’s built-in pprof when compiled with profiling enabled. The `Taskfile.yaml` includes tasks for CPU, heap, and allocation profiling.

```mermaid
flowchart LR
A[User Action] --> B{Debug Mode?}
B --> |Yes| C[Log Full Request/Response]
B --> |No| D[Log Minimal Metadata]
C --> E[Write to crush.log]
D --> E
E --> F[Rotate Logs Daily]
F --> G[Purge After 7 Days]
```

**Diagram sources**
- [log.go](file://internal/log/log.go#L1-L30)
- [logs.go](file://internal/cmd/logs.go#L1-L20)

**Section sources**
- [log.go](file://internal/log/log.go#L1-L30)
- [logs.go](file://internal/cmd/logs.go#L1-L20)

## Configuration Management for Team Environments

Crush supports hierarchical configuration with project-local and global settings. The configuration resolution order is:
1. `.crush.json` (project-specific, version-controlled)
2. `crush.json` (project-specific, not version-controlled)
3. `$HOME/.config/crush/crush.json` (global user settings)

This allows teams to share base configurations via `.crush.json` while permitting individual overrides. Sensitive data like API keys should be set via environment variables rather than configuration files.

Example team configuration:
```json
{
  "lsp": {
    "go": { "command": "gopls" },
    "typescript": { "command": "typescript-language-server" }
  },
  "mcp": {
    "filesystem": { "type": "stdio", "command": "mcp-fs" }
  },
  "permissions": {
    "allowed_tools": ["view", "ls", "grep"]
  }
}
```

The configuration system in `internal/config/` merges settings from all sources and resolves environment variables using `$(echo $VAR)` syntax.

**Section sources**
- [config.go](file://internal/config/config.go#L1-L150)
- [resolve.go](file://internal/config/resolve.go#L1-L40)
- [provider.go](file://internal/config/provider.go#L1-L30)

## Extending Crush with Custom Tools and Agents

Crush supports extensibility through custom tools and agents. The `internal/llm/tools/` directory contains built-in tools like `bash`, `edit`, `grep`, and `ls`. New tools can be implemented by satisfying the `Tool` interface:

```go
type Tool interface {
    Name() string
    Description() string
    Execute(args map[string]interface{}) *ToolResult
}
```

Agents in `internal/llm/agent/` can be extended to support new workflows. The `Agent` interface allows for custom decision-making logic and tool routing.

Model Context Protocol (MCP) servers can be integrated via three transports:
- `stdio`: For command-line tools
- `http`: For REST APIs
- `sse`: For Server-Sent Events

Example MCP configuration:
```json
{
  "mcp": {
    "github": {
      "type": "http",
      "url": "https://api.github.com/mcp",
      "headers": { "Authorization": "$(echo $GITHUB_TOKEN)" }
    }
  }
}
```

```mermaid
classDiagram
class Agent {
+string Name
+[]Tool tools
+Decide(context string) Tool
+ExecuteTool(tool Tool, args map) Result
}
class Tool {
<<interface>>
+Name() string
+Description() string
+Execute(args) *ToolResult
}
class MCPClient {
+Connect(type, endpoint) Client
+Call(method, params) Response
}
Agent --> Tool : "uses"
Agent --> MCPClient : "invokes"
MCPClient --> HTTP : "http"
MCPClient --> Stdio : "stdio"
MCPClient --> SSE : "sse"
```

**Diagram sources**
- [agent.go](file://internal/llm/agent/agent.go#L1-L50)
- [tools.go](file://internal/llm/tools/tools.go#L1-L30)
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L1-L20)

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L1-L50)
- [tools.go](file://internal/llm/tools/tools.go#L1-L30)

## Taskfile.yaml for Development Tasks and Builds

The `Taskfile.yaml` defines common development workflows using the Task runner. It includes tasks for:
- Building the binary
- Running tests
- Linting with golangci-lint
- Formatting with gofumpt
- Generating JSON schema
- Performance profiling

Key tasks:
```yaml
tasks:
  build:
    cmds: [go build .]
  test:
    cmds: [go test ./... {{.CLI_ARGS}}]
  lint:
    cmds: [golangci-lint run --config=".golangci.yml" --timeout=5m]
  schema:
    cmds: [go run main.go schema > schema.json]
  profile:cpu:
    cmds: [go tool pprof -http :6061 'http://localhost:6060/debug/pprof/profile?seconds=10']
```

The `dev` task enables profiling with `CRUSH_PROFILE=true`. The `schema` task generates `schema.json` for configuration validation.

**Section sources**
- [Taskfile.yaml](file://Taskfile.yaml#L1-L82)

## Complex Workflows with Multiple Agents and Tools

Crush enables complex workflows by combining multiple tools and agents within a single session. For example, a workflow might:
1. Use `ls` and `grep` to locate relevant files
2. Use `view` to read file contents
3. Use LLM reasoning to plan changes
4. Use `edit` to modify files
5. Use LSP diagnostics to validate changes
6. Use `bash` to run tests

The agent orchestrates tool calls based on the prompt context and user goals. MCP servers can be chained to access external services like GitHub, filesystems, or databases.

Example workflow:
```bash
# Find all Go files with HTTP handlers
crush> grep -r "http.HandlerFunc" .

# View the main handler file
crush> view main.go

# Ask Crush to add logging middleware
crush> Add structured logging to all HTTP handlers using Zap
```

The system maintains context across tool calls and preserves session state in the database.

**Section sources**
- [session.go](file://internal/session/session.go#L1-L30)
- [agent.go](file://internal/llm/agent/agent.go#L1-L50)

## Optimization Tips for Large Codebases and Slow Networks

For large codebases:
- Use `.crushignore` to exclude irrelevant directories
- Configure LSPs for faster semantic indexing
- Limit context window usage via `default_max_tokens`
- Use `--yolo` to skip permission prompts (use cautiously)

For slow networks:
- Prefer local models (Ollama, LM Studio)
- Use providers with low-latency endpoints
- Enable caching where supported
- Increase timeout settings in configuration

Example `.crushignore`:
```
vendor/
node_modules/
dist/
*.log
test/data/
```

The `fsext` package efficiently handles large directory trees using optimized file walking and filtering.

**Section sources**
- [fsext/ls.go](file://internal/fsext/ls.go#L1-L40)
- [config.go](file://internal/config/config.go#L1-L150)

## Internationalization and Localization Considerations

Crush currently operates primarily in English, with all prompts, logs, and UI elements in English. However, the architecture supports localization through:
- Externalized prompt templates
- Configurable UI strings
- Locale-aware formatting

Future enhancements could include:
- Multi-language prompt templates
- Translated error messages
- Locale-specific date/number formatting
- Right-to-left text support

The `tui` package uses Charm’s Bubble Tea framework, which has built-in internationalization support for terminal UIs.

**Section sources**
- [tui/tui.go](file://internal/tui/tui.go#L1-L30)
- [prompt/*.md](file://internal/llm/prompt/*.md)
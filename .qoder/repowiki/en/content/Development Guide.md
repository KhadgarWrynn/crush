# Development Guide

<cite>
**Referenced Files in This Document**   
- [main.go](file://main.go)
- [Taskfile.yaml](file://Taskfile.yaml)
- [README.md](file://README.md)
- [CLA.md](file://CLA.md)
- [internal/config/load.go](file://internal/config/load.go)
- [internal/config/load_test.go](file://internal/config/load_test.go)
- [internal/config/merge.go](file://internal/config/merge_test.go)
- [internal/config/merge_test.go](file://internal/config/merge_test.go)
- [internal/config/provider.go](file://internal/config/provider.go)
- [internal/config/resolve.go](file://internal/config/resolve.go)
- [internal/config/resolve_test.go](file://internal/config/resolve_test.go)
- [internal/cmd/root.go](file://internal/cmd/root.go)
- [internal/cmd/run.go](file://internal/cmd/run.go)
- [internal/cmd/logs.go](file://internal/cmd/logs.go)
- [internal/cmd/schema.go](file://internal/cmd/schema.go)
- [internal/tui/tui.go](file://internal/tui/tui.go)
- [internal/tui/components/chat/chat.go](file://internal/tui/components/chat/chat.go)
- [internal/llm/prompt/prompt.go](file://internal/llm/prompt/prompt.go)
- [internal/llm/provider/provider.go](file://internal/llm/provider/provider.go)
- [internal/llm/tools/tools.go](file://internal/llm/tools/tools.go)
- [internal/app/app.go](file://internal/app/app.go)
- [internal/db/db.go](file://internal/db/db.go)
- [internal/session/session.go](file://internal/session/session.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Build Process](#build-process)
4. [Testing Strategy](#testing-strategy)
5. [Code Organization and Package Structure](#code-organization-and-package-structure)
6. [Contribution Guidelines](#contribution-guidelines)
7. [Release Process and Versioning](#release-process-and-versioning)
8. [Development Environment Setup](#development-environment-setup)
9. [TUI Component Development](#tui-component-development)
10. [CLI Command and Configuration Development](#cli-command-and-configuration-development)
11. [Debugging Complex Interactions](#debugging-complex-interactions)
12. [Documentation Standards and Code Review](#documentation-standards-and-code-review)

## Introduction
This development guide provides comprehensive documentation for contributing to Crush, a terminal-based AI coding assistant that integrates with various LLM providers. The guide covers the complete development workflow, from setting up the environment to submitting contributions. Crush enables developers to interact with AI models directly in their terminal, leveraging LSPs for context awareness and supporting extensibility through MCP servers. The application is built using Go with a modular architecture that separates concerns into distinct packages for configuration, UI, LLM integration, and data management.

## Project Structure
The Crush repository follows a well-organized structure with clear separation of concerns. The codebase is primarily organized under the `internal` directory, which contains domain-specific packages that are not intended for external import. The top-level structure includes essential files like `main.go`, `Taskfile.yaml`, and configuration files, while the `internal` directory houses the core application logic.

```mermaid
graph TD
A[Root] --> B[main.go]
A --> C[Taskfile.yaml]
A --> D[crush.json]
A --> E[CLA.md]
A --> F[README.md]
A --> G[internal]
G --> H[config]
G --> I[cmd]
G --> J[tui]
G --> K[llm]
G --> L[db]
G --> M[app]
G --> N[session]
H --> O[load.go]
H --> P[merge.go]
H --> Q[resolve.go]
I --> R[root.go]
I --> S[run.go]
I --> T[logs.go]
I --> U[schema.go]
J --> V[tui.go]
J --> W[components]
K --> X[prompt]
K --> Y[provider]
K --> Z[tools]
```

**Diagram sources**
- [main.go](file://main.go)
- [internal/config/load.go](file://internal/config/load.go)
- [internal/cmd/root.go](file://internal/cmd/root.go)
- [internal/tui/tui.go](file://internal/tui/tui.go)
- [internal/llm/prompt/prompt.go](file://internal/llm/prompt/prompt.go)

**Section sources**
- [main.go](file://main.go)
- [internal/config/load.go](file://internal/config/load.go)
- [internal/cmd/root.go](file://internal/cmd/root.go)

## Build Process
The build process for Crush is managed through Taskfile.yaml, which defines a series of tasks for development, testing, and deployment. The build system leverages Go modules for dependency management and provides a consistent interface across different development environments.

### Taskfile Configuration
The Taskfile.yaml defines several key tasks for the development workflow:

- **build**: Compiles the application using `go build .`
- **install**: Installs the application globally using `go install -v .`
- **lint**: Runs golangci-lint with project-specific configuration
- **lint-fix**: Runs linters with automatic fixing of issues
- **fmt**: Formats code using gofumpt
- **test**: Executes all tests with support for passing additional arguments
- **schema**: Generates JSON schema for configuration from code
- **dev**: Runs the application with profiling enabled
- **profile:cpu**, **profile:heap**, **profile:allocs**: Analyze performance using pprof

The build environment is configured with `CGO_ENABLED=0` to produce statically linked binaries and uses Go's experimental garbage collector (`GOEXPERIMENT: greenteagc`).

### Build Commands
To build Crush, execute the following command:
```bash
task build
```

To install Crush globally:
```bash
task install
```

For development with profiling enabled:
```bash
task dev
```

The build process generates a binary named `crush` in the current directory. The Taskfile also supports generating the JSON schema for configuration by running `task schema`, which executes the application with the schema command and outputs to schema.json.

**Section sources**
- [Taskfile.yaml](file://Taskfile.yaml)
- [main.go](file://main.go)
- [internal/cmd/schema.go](file://internal/cmd/schema.go)

## Testing Strategy
Crush employs a comprehensive testing strategy that includes both unit and integration tests to ensure code quality and functionality. The testing framework leverages Go's built-in testing package with additional tools for validation and coverage.

### Unit Testing
Unit tests focus on individual functions and methods, verifying their correctness in isolation. The codebase includes test files for various components, following the Go convention of filename_test.go. Key areas with unit tests include:

- Configuration loading and merging
- Environment variable resolution
- Provider configuration
- Data structure operations

For example, the configuration package includes tests for loading configuration from multiple sources, merging JSON data, and resolving environment variables:

```go
func TestConfig_LoadFromReaders(t *testing.T) {
    data1 := strings.NewReader(`{"providers": {"openai": {"api_key": "key1"}}}`)
    data2 := strings.NewReader(`{"providers": {"openai": {"api_key": "key2"}}}`)
    
    loadedConfig, err := loadFromReaders([]io.Reader{data1, data2})
    require.NoError(t, err)
    require.NotNil(t, loadedConfig)
    pc, _ := loadedConfig.Providers.Get("openai")
    require.Equal(t, "key2", pc.APIKey) // Last value wins in merge
}
```

### Integration Testing
Integration tests verify the interaction between multiple components. While specific integration tests are not explicitly shown in the provided files, the architecture supports integration testing through the application's modular design. The TUI components and LLM integration points are natural candidates for integration testing.

### Running Tests
Tests can be executed using the Taskfile:
```bash
task test
```

Or directly with Go:
```bash
go test ./...
```

Additional test arguments can be passed through the CLI_ARGS variable in the Taskfile. The codebase also includes golden file testing in the diffview experimental component, which compares output against expected results stored in testdata.

**Section sources**
- [internal/config/load_test.go](file://internal/config/load_test.go)
- [internal/config/merge_test.go](file://internal/config/merge_test.go)
- [Taskfile.yaml](file://Taskfile.yaml)

## Code Organization and Package Structure
Crush follows a modular package structure that separates concerns into distinct, cohesive units. The architecture is designed to promote maintainability, testability, and clear dependency relationships.

### Core Packages
The main packages in the codebase include:

- **config**: Handles configuration loading, merging, and resolution from multiple sources (project-level, global, environment variables)
- **cmd**: Contains CLI command implementations using Cobra
- **tui**: Implements the terminal user interface using Bubble Tea
- **llm**: Manages LLM provider integration, prompt handling, and tool execution
- **db**: Handles database operations with SQLC-generated code
- **app**: Contains the main application logic and state management
- **session**: Manages user sessions and context

### Dependency Relationships
The package dependencies follow a clear hierarchy:

```mermaid
graph TD
A[cmd] --> B[app]
B --> C[config]
B --> D[session]
B --> E[tui]
B --> F[llm]
F --> G[provider]
F --> H[tools]
B --> I[db]
C --> J[env]
E --> K[components]
```

**Diagram sources**
- [internal/cmd/root.go](file://internal/cmd/root.go)
- [internal/app/app.go](file://internal/app/app.go)
- [internal/config/config.go](file://internal/config/config.go)
- [internal/tui/tui.go](file://internal/tui/tui.go)
- [internal/llm/provider/provider.go](file://internal/llm/provider/provider.go)

**Section sources**
- [internal/app/app.go](file://internal/app/app.go)
- [internal/config/config.go](file://internal/config/config.go)
- [internal/cmd/root.go](file://internal/cmd/root.go)

## Contribution Guidelines
Contributions to Crush are welcome and follow a structured process to ensure code quality and consistency. All contributors must agree to the Contributor License Agreement (CLA) by submitting a pull request.

### New Features
When adding new features:
1. Create an issue to discuss the proposed feature
2. Fork the repository and create a feature branch
3. Implement the feature with comprehensive tests
4. Ensure code adheres to existing style and patterns
5. Update documentation as needed
6. Submit a pull request for review

### Bug Fixes
For bug fixes:
1. Identify and reproduce the issue
2. Create a test that fails with the current code
3. Implement the fix
4. Verify the test now passes
5. Submit a pull request with a clear description of the issue and solution

### Code Style
Follow existing code patterns and conventions:
- Use Go formatting tools (gofumpt)
- Follow package naming conventions
- Maintain consistent error handling
- Write clear, concise comments
- Include comprehensive tests

All contributions are subject to automated linting and testing through GitHub Actions.

**Section sources**
- [CLA.md](file://CLA.md)
- [README.md](file://README.md)
- [Taskfile.yaml](file://Taskfile.yaml)

## Release Process and Versioning
The release process for Crush follows semantic versioning (semver) principles with automated builds and publishing through GitHub Actions. While specific release automation details are not visible in the provided files, the project structure and tooling support a robust release workflow.

### Versioning Scheme
Crush uses semantic versioning with the format MAJOR.MINOR.PATCH:
- MAJOR: Incompatible API changes
- MINOR: Backward-compatible functionality additions
- PATCH: Backward-compatible bug fixes

Version information is managed in the codebase, with the version package likely containing the current version string.

### Release Automation
Based on the presence of GitHub Actions badges in the README, releases are automated through GitHub Actions workflows. The process likely includes:
1. Building binaries for multiple platforms
2. Running comprehensive tests
3. Creating GitHub releases with assets
4. Updating package repositories (Homebrew, npm, etc.)

Releases are tagged in the repository and available through the GitHub releases page.

**Section sources**
- [README.md](file://README.md)
- [Taskfile.yaml](file://Taskfile.yaml)

## Development Environment Setup
Setting up a development environment for Crush requires Go and a few additional tools. The process is straightforward and consistent across platforms.

### Prerequisites
- Go 1.25 or later
- Task (optional, but recommended)
- golangci-lint
- gofumpt

### Installation
Install dependencies:
```bash
# Install Task (https://taskfile.dev)
go install github.com/go-task/task/v3/cmd/task@latest

# Install linters
task lint:install
```

Clone and build the project:
```bash
git clone https://github.com/charmbracelet/crush.git
cd crush
task build
```

### Environment Configuration
For development with profiling:
```bash
export CRUSH_PROFILE=true
```

This enables pprof endpoints at localhost:6060 for performance analysis.

**Section sources**
- [Taskfile.yaml](file://Taskfile.yaml)
- [main.go](file://main.go)
- [README.md](file://README.md)

## TUI Component Development
The terminal user interface (TUI) of Crush is built using Bubble Tea, a framework for building terminal applications in Go. The TUI components are organized in a hierarchical structure that follows functional grouping.

### Component Architecture
The TUI components are located in `internal/tui/components/` and include:
- **chat**: Main chat interface with editor, messages, and sidebar
- **completions**: Autocomplete functionality
- **core**: Layout and status management
- **dialogs**: Modal dialogs for various actions
- **files**: File management interface
- **lsp**: LSP integration components
- **mcp**: MCP server integration

Each component follows the Bubble Tea model-view-update pattern, with distinct model, update, and view functions.

### Bubble Tea Patterns
Components implement the Bubble Tea interface:
```go
type Model struct {
    // Component state
}

func (m Model) Init() tea.Cmd {
    // Initialization logic
}

func (m Model) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
    // State transition logic
}

func (m Model) View() string {
    // Render component
}
```

The main TUI application in `tui.go` composes these components into a cohesive interface, managing focus, navigation, and state propagation between components.

**Section sources**
- [internal/tui/tui.go](file://internal/tui/tui.go)
- [internal/tui/components/chat/chat.go](file://internal/tui/components/chat/chat.go)

## CLI Command and Configuration Development
Crush uses Cobra for CLI command management, with commands organized in the `internal/cmd` package. The configuration system supports multiple sources with a defined precedence order.

### CLI Commands
The main commands are:
- **root**: Base command with global flags
- **run**: Main application execution
- **logs**: Log viewing and management
- **schema**: JSON schema generation

Commands are registered in `root.go` and follow Cobra conventions for flag definition and command registration.

### Configuration System
The configuration system loads settings from multiple sources in order of precedence:
1. `.crush.json` (project-specific)
2. `crush.json` (project-specific)
3. `$HOME/.config/crush/crush.json` (global)

The configuration loading process:
1. Discovers configuration files in the search path
2. Loads and merges configurations from all found files
3. Resolves environment variables in configuration values
4. Applies defaults for missing values
5. Validates the final configuration

Configuration is represented as a struct with JSON tags, enabling easy serialization and deserialization.

```mermaid
flowchart TD
A[Start] --> B[Discover Config Files]
B --> C{Files Found?}
C --> |Yes| D[Load Each File]
C --> |No| E[Use Defaults]
D --> F[Merge Configurations]
F --> G[Resolve Environment Variables]
G --> H[Apply Default Values]
H --> I[Validate Configuration]
I --> J[Return Config]
```

**Diagram sources**
- [internal/config/load.go](file://internal/config/load.go)
- [internal/config/resolve.go](file://internal/config/resolve.go)
- [internal/config/merge.go](file://internal/config/merge.go)

**Section sources**
- [internal/config/load.go](file://internal/config/load.go)
- [internal/config/resolve.go](file://internal/config/resolve.go)
- [internal/config/merge.go](file://internal/config/merge.go)
- [internal/cmd/root.go](file://internal/cmd/root.go)

## Debugging Complex Interactions
Debugging complex interactions in Crush involves understanding the flow between components and using available tools to trace execution.

### Logging and Debugging
The application supports debug logging through:
- `--debug` flag for verbose output
- Configuration option `"options": {"debug": true}`
- LSP-specific debugging with `"debug_lsp": true`

Logs are stored in `./.crush/logs/crush.log` relative to the project directory and can be viewed with the `crush logs` command.

### Profiling
When built with `CRUSH_PROFILE=true`, the application exposes pprof endpoints at localhost:6060. The Taskfile provides convenient commands for profiling:
```bash
task profile:cpu     # 10-second CPU profile
task profile:heap    # Heap memory profile
task profile:allocs  # Memory allocations profile
```

These generate interactive visualizations through the pprof web interface.

### Debugging Strategies
For complex issues:
1. Enable debug logging to trace execution flow
2. Use pprof to identify performance bottlenecks
3. Add strategic log statements in suspected components
4. Use the `logs` command to inspect recent activity
5. Reproduce issues with minimal configuration

The modular architecture allows isolating components for targeted debugging.

**Section sources**
- [main.go](file://main.go)
- [Taskfile.yaml](file://Taskfile.yaml)
- [README.md](file://README.md)

## Documentation Standards and Code Review
Crush maintains high standards for documentation and code review to ensure code quality and maintainability.

### Documentation
Documentation is maintained in:
- README.md: Project overview and user documentation
- Inline code comments: Explaining complex logic
- Package documentation: Overview of package purpose and usage
- Configuration examples: In README and configuration files

The project also supports generating JSON schema for configuration validation and IDE support.

### Code Review Expectations
Pull requests are expected to:
- Include comprehensive tests
- Follow existing code style
- Maintain backward compatibility when possible
- Include appropriate documentation
- Address all feedback from reviewers
- Pass all automated checks (linting, tests)

The code review process focuses on code quality, performance, security, and adherence to project goals. Reviewers may request changes to improve clarity, efficiency, or maintainability.

All contributions must comply with the CLA, ensuring proper licensing and intellectual property rights.

**Section sources**
- [README.md](file://README.md)
- [CLA.md](file://CLA.md)
- [Taskfile.yaml](file://Taskfile.yaml)
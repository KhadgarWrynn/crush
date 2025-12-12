# Root Command

<cite>
**Referenced Files in This Document**   
- [main.go](file://main.go)
- [internal/cmd/root.go](file://internal/cmd/root.go)
- [internal/config/init.go](file://internal/config/init.go)
- [internal/config/config.go](file://internal/config/config.go)
- [internal/log/log.go](file://internal/log/log.go)
- [internal/app/app.go](file://internal/app/app.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Dependency Analysis](#dependency-analysis)
7. [Performance Considerations](#performance-considerations)
8. [Troubleshooting Guide](#troubleshooting-guide)
9. [Conclusion](#conclusion)

## Introduction
The `crush` CLI is a terminal-based AI assistant designed to support software development tasks through an interactive interface powered by large language models (LLMs). The root command serves as the primary entry point for all CLI operations, implemented using the Cobra framework. It orchestrates application initialization, configuration loading, logging setup, and subcommand execution. This document provides a comprehensive analysis of the root command’s implementation, behavior, and integration with core components such as configuration management, logging, and application context initialization.

## Project Structure
The project follows a modular Go structure with internal packages organized by functionality. The root command is located in `internal/cmd/root.go`, while the main package in `main.go` initializes and executes the command. Key directories include:
- `internal/config`: Handles configuration loading and resolution
- `internal/log`: Manages logging setup and panic recovery
- `internal/app`: Contains the core application logic and services
- `internal/cmd`: Implements CLI commands using Cobra

```mermaid
graph TD
main[main.go] --> rootCmd[internal/cmd/root.go]
rootCmd --> config[internal/config]
rootCmd --> log[internal/log]
rootCmd --> app[internal/app]
config --> configInit[internal/config/init.go]
app --> appGo[internal/app/app.go]
```

**Diagram sources**
- [main.go](file://main.go#L1-L32)
- [internal/cmd/root.go](file://internal/cmd/root.go#L1-L188)
- [internal/config/init.go](file://internal/config/init.go#L1-L107)
- [internal/app/app.go](file://internal/app/app.go#L1-L347)

**Section sources**
- [main.go](file://main.go#L1-L32)
- [internal/cmd/root.go](file://internal/cmd/root.go#L1-L188)

## Core Components
The root command is implemented as a Cobra `Command` instance (`rootCmd`) with persistent flags for global options. It integrates with the application lifecycle through the `setupApp` function, which initializes configuration, database connection, and the main application instance. The command supports both interactive and non-interactive modes, with the TUI launched by default.

Key responsibilities:
- Parse global flags (`--debug`, `--cwd`, `--data-dir`)
- Initialize configuration via `config.Init`
- Set up structured JSON logging
- Connect to the embedded SQLite database
- Instantiate the `app.App` service container
- Launch the Bubble Tea TUI or execute non-interactive prompts

**Section sources**
- [internal/cmd/root.go](file://internal/cmd/root.go#L21-L187)
- [internal/app/app.go](file://internal/app/app.go#L15-L80)

## Architecture Overview
The root command acts as the orchestrator of the application startup sequence, following a strict initialization order to ensure proper dependency resolution.

```mermaid
sequenceDiagram
participant Main as main()
participant Root as rootCmd.Execute()
participant Setup as setupApp()
participant Config as config.Init()
participant Log as log.Setup()
participant DB as db.Connect()
participant App as app.New()
Main->>Root : Execute()
Root->>Setup : setupApp(cmd)
Setup->>Config : config.Init(cwd, dataDir, debug)
Config-->>Setup : *Config
Setup->>Log : log.Setup(logFile, debug)
Setup->>DB : db.Connect(ctx, dataDir)
DB-->>Setup : *sql.DB
Setup->>App : app.New(ctx, conn, cfg)
App-->>Setup : *App
Setup-->>Root : appInstance
Root->>TUI : tea.NewProgram(tui.New(app))
TUI->>App : Subscribe(events)
loop Event Processing
App->>TUI : Send(tea.Msg)
end
```

**Diagram sources**
- [internal/cmd/root.go](file://internal/cmd/root.go#L100-L187)
- [internal/config/init.go](file://internal/config/init.go#L15-L30)
- [internal/log/log.go](file://internal/log/log.go#L10-L25)
- [internal/app/app.go](file://internal/app/app.go#L15-L45)

## Detailed Component Analysis

### Root Command Implementation
The `rootCmd` is defined as a Cobra command with both persistent and local flags. Persistent flags are inherited by all subcommands, enabling global configuration.

#### Command Structure
```mermaid
classDiagram
class rootCmd {
+Use : string
+Short : string
+Long : string
+Example : string
+RunE : func(*cobra.Command, []string) error
}
class PersistentFlags {
+cwd : string
+data-dir : string
+debug : bool
}
class Flags {
+help : bool
+yolo : bool
}
rootCmd --> PersistentFlags : has
rootCmd --> Flags : has
```

**Diagram sources**
- [internal/cmd/root.go](file://internal/cmd/root.go#L21-L60)

#### Initialization Flow
The `init()` function registers persistent flags and adds subcommands. The `Execute()` function wraps Cobra execution with fang for version and signal handling.

```mermaid
flowchart TD
Start([Command Init]) --> RegisterFlags["Register Persistent Flags<br/>--cwd, --data-dir, --debug"]
RegisterFlags --> AddSubcommands["Add Subcommands<br/>runCmd"]
AddSubcommands --> Execute["Execute()"]
Execute --> FangExecute["fang.Execute(rootCmd)"]
FangExecute --> HandleSignals["Handle Interrupt Signal"]
FangExecute --> ReturnError["Return Error if Failed"]
```

**Diagram sources**
- [internal/cmd/root.go](file://internal/cmd/root.go#L21-L30)
- [internal/cmd/root.go](file://internal/cmd/root.go#L90-L98)

**Section sources**
- [internal/cmd/root.go](file://internal/cmd/root.go#L21-L187)

### Application Setup and Initialization
The `setupApp` function orchestrates the creation of the application context, ensuring all dependencies are properly initialized.

#### Initialization Sequence
```mermaid
flowchart TD
A[setupApp] --> B[ResolveCwd]
B --> C[config.Init]
C --> D[createDotCrushDir]
D --> E[db.Connect]
E --> F[app.New]
F --> G[Return App Instance]
```

**Diagram sources**
- [internal/cmd/root.go](file://internal/cmd/root.go#L110-L150)

#### Configuration Loading
The configuration system loads settings from multiple sources, with `config.Init` as the entry point.

```mermaid
classDiagram
class Config {
+WorkingDir() string
+IsConfigured() bool
+GetModel(provider, model) *catwalk.Model
+SetConfigField(key, value) error
}
class config {
+Init(workingDir, dataDir, debug) (*Config, error)
+Get() *Config
}
config --> Config : returns
```

**Diagram sources**
- [internal/config/config.go](file://internal/config/config.go#L500-L520)
- [internal/config/init.go](file://internal/config/init.go#L15-L30)

**Section sources**
- [internal/config/init.go](file://internal/config/init.go#L15-L30)
- [internal/config/config.go](file://internal/config/config.go#L1-L520)

### Logging and Error Handling
The logging system is initialized during application setup, using structured JSON logging with rotation.

#### Log Setup
```mermaid
classDiagram
class log {
+Setup(logFile, debug)
+RecoverPanic(name, cleanup)
+Initialized() bool
}
class lumberjack.Logger {
+Filename : string
+MaxSize : int
+MaxBackups : int
+MaxAge : int
}
log --> lumberjack.Logger : uses
```

**Diagram sources**
- [internal/log/log.go](file://internal/log/log.go#L10-L25)

**Section sources**
- [internal/log/log.go](file://internal/log/log.go#L1-L71)

## Dependency Analysis
The root command has direct dependencies on several internal packages, forming a dependency chain from CLI parsing to service instantiation.

```mermaid
graph TD
rootCmd --> config
rootCmd --> db
rootCmd --> app
rootCmd --> tui
config --> env
app --> message
app --> session
app --> permission
app --> lsp
db --> sqlc
```

**Diagram sources**
- [internal/cmd/root.go](file://internal/cmd/root.go#L1-L188)
- [go.mod](file://go.mod#L1-L20)

**Section sources**
- [internal/cmd/root.go](file://internal/cmd/root.go#L1-L188)

## Performance Considerations
The root command's initialization sequence impacts startup performance. Key considerations:

- **Configuration Loading**: Involves file system operations to locate and parse config files. Caching via atomic pointer reduces repeated loads.
- **Database Connection**: `db.Connect` runs migrations which may take time on first run.
- **LSP Client Initialization**: Done asynchronously but consumes resources.
- **Logging Setup**: Minimal overhead with rotating file handler.
- **Memory Usage**: The `App` struct holds service instances and event channels, with typical memory footprint under 50MB on startup.

Optimization opportunities include lazy initialization of LSP clients and connection pooling.

**Section sources**
- [internal/cmd/root.go](file://internal/cmd/root.go#L110-L150)
- [internal/app/app.go](file://internal/app/app.go#L15-L45)

## Troubleshooting Guide
Common issues during root command execution and their resolutions:

### Configuration File Not Found
**Symptom**: `Failed to load config` error  
**Cause**: Missing config file in data directory  
**Solution**: Run `crush` in a directory with `crush.json` or let it initialize `.crush/`

### Permission Errors
**Symptom**: `failed to create data directory`  
**Cause**: Insufficient write permissions in current directory  
**Solution**: Ensure write access to current directory or specify `--data-dir` with writable path

### Environment Variable Conflicts
**Symptom**: API connection failures despite correct config  
**Cause**: Environment variables overriding config values  
**Solution**: Check for conflicting `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, etc. in environment

### Debug Mode Not Working
**Symptom**: No debug logs with `--debug` flag  
**Cause**: Logging setup must occur before debug flag is processed  
**Solution**: Ensure `log.Setup` is called with debug flag from `setupApp`

### Database Migration Failures
**Symptom**: `db.Connect` returns error  
**Cause**: Corrupted database or failed migration  
**Solution**: Remove `.crush/crush.db` and restart to trigger re-migration

**Section sources**
- [internal/cmd/root.go](file://internal/cmd/root.go#L110-L150)
- [internal/config/init.go](file://internal/config/init.go#L15-L30)
- [internal/log/log.go](file://internal/log/log.go#L50-L70)

## Conclusion
The `crush` root command effectively serves as the central orchestrator for the CLI application, leveraging Cobra for robust command-line interface management. Its design emphasizes clean separation of concerns, with well-defined responsibilities for configuration, logging, and application initialization. The integration with internal components follows a predictable startup sequence, ensuring reliable operation across different environments. The implementation demonstrates strong adherence to Go best practices, including proper error handling, resource cleanup, and structured logging. Future improvements could include configuration validation and more granular startup performance metrics.
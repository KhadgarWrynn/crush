# Startup Issues

<cite>
**Referenced Files in This Document**   
- [main.go](file://main.go)
- [root.go](file://internal/cmd/root.go)
- [config.go](file://internal/config/config.go)
- [load.go](file://internal/config/load.go)
- [crush.json](file://crush.json)
- [connect.go](file://internal/db/connect.go)
- [db.go](file://internal/db/db.go)
</cite>

## Table of Contents
1. [Common Startup Failure Causes](#common-startup-failure-causes)
2. [Configuration-Related Issues](#configuration-related-issues)
3. [Dependency and Runtime Errors](#dependency-and-runtime-errors)
4. [Database Initialization Problems](#database-initialization-problems)
5. [Platform-Specific Startup Issues](#platform-specific-startup-issues)
6. [Diagnostic Procedures](#diagnostic-procedures)
7. [Troubleshooting Examples](#troubleshooting-examples)
8. [Solutions and Recovery](#solutions-and-recovery)

## Common Startup Failure Causes

Crush startup failures can stem from multiple sources, including configuration problems, dependency issues, database errors, and platform-specific complications. The application follows a structured initialization sequence that begins in `main.go` and proceeds through configuration loading, environment setup, and database connection. Failures at any stage can prevent successful startup.

The primary entry point is in `main.go`, where the application initializes logging and profiling before delegating to the command system:

```go
func main() {
	defer log.RecoverPanic("main", func() {
		slog.Error("Application terminated due to unhandled panic")
	})

	if os.Getenv("CRUSH_PROFILE") != "" {
		go func() {
			slog.Info("Serving pprof at localhost:6060")
			if httpErr := http.ListenAndServe("localhost:6060", nil); httpErr != nil {
				slog.Error("Failed to pprof listen", "error", httpErr)
			}
		}()
	}

	cmd.Execute()
}
```

This initialization sequence is critical, as any panic during startup will be captured and logged, but may still prevent the application from becoming operational.

**Section sources**
- [main.go](file://main.go#L0-L30)

## Configuration-Related Issues

### Missing Configuration Files

Crush searches for configuration files in a specific priority order:
1. `.crush.json` (project-level hidden)
2. `crush.json` (project-level)
3. `$HOME/.config/crush/crush.json` (global, Unix)
4. `%USERPROFILE%\AppData\Local\crush\crush.json` (global, Windows)

When none of these files exist, Crush proceeds with default settings, but certain functionality may be limited. The configuration loading process is implemented in `internal/config/load.go`:

```go
func Load(workingDir, dataDir string, debug bool) (*Config, error) {
	configPaths := []string{
		globalConfig(),
		GlobalConfigData(),
		filepath.Join(workingDir, fmt.Sprintf("%s.json", appName)),
		filepath.Join(workingDir, fmt.Sprintf(".%s.json", appName)),
	}
	cfg, err := loadFromConfigPaths(configPaths)
	// ...
}
```

If configuration files are present but contain invalid JSON syntax, the `json.Unmarshal` operation will fail, resulting in a startup error. The error message typically appears as `invalid character 'x' looking for beginning of value` or similar JSON parsing errors.

### Environment Variable Conflicts

Environment variables prefixed with `CRUSH_` are automatically loaded and can override configuration settings. The `PushPopCrushEnv` function in `load.go` handles this variable injection:

```go
func PushPopCrushEnv() func() {
	found := []string{}
	for _, ev := range os.Environ() {
		if strings.HasPrefix(ev, "CRUSH_") {
			pair := strings.SplitN(ev, "=", 2)
			if len(pair) != 2 {
				continue
			}
			found = append(found, strings.TrimPrefix(pair[0], "CRUSH_"))
		}
	}
	// ... backup and restore logic
}
```

Conflicts can occur when environment variables contradict configuration file settings, particularly for API keys and provider settings.

**Section sources**
- [load.go](file://internal/config/load.go#L0-L64)
- [config.go](file://internal/config/config.go#L237-L267)

## Dependency and Runtime Errors

### Missing SQLite Driver

Crush uses SQLite for persistent storage, and the database connection is established in `internal/db/connect.go`. If the SQLite driver is missing or incompatible, startup will fail with an error like `failed to open database` or `driver not found`.

The database connection process includes automatic migration application:

```go
// Connect establishes a connection to the database and runs migrations
func Connect(ctx context.Context, dataDir string) (*sql.DB, error) {
	dbPath := filepath.Join(dataDir, "crush.db")
	db, err := sql.Open("sqlite", fmt.Sprintf("file:%s?_fk=true", dbPath))
	if err != nil {
		return nil, fmt.Errorf("failed to open database: %w", err)
	}
	// ... migration logic
}
```

### Incompatible Go Runtime

Crush may have specific Go runtime requirements. The application uses modern Go features including generics (evident from dependencies on `slices`, `maps`, and custom sync types). Running on unsupported Go versions can result in compilation or runtime errors.

**Section sources**
- [connect.go](file://internal/db/connect.go)
- [db.go](file://internal/db/db.go)

## Database Initialization Problems

### Migration Lock Issues

During startup, Crush applies database migrations from the `internal/db/migrations` directory. If a previous migration was interrupted, a lock file may prevent subsequent startups. The error typically manifests as `database is locked` or `migration failed`.

The migration system uses embedded SQL files that are applied in timestamp order:
- `20250424200609_initial.sql`
- `20250515105448_add_summary_message_id.sql` 
- `20250624000000_add_created_at_indexes.sql`
- `20250627000000_add_provider_to_messages.sql`

### Failed Database Initialization

Database initialization failures can occur due to:
- Insufficient file permissions in the data directory
- Disk space limitations
- Corrupted database files

The data directory is created during startup with restrictive permissions (`0o700`):

```go
func createDotCrushDir(dir string) error {
	if err := os.MkdirAll(dir, 0o700); err != nil {
		return fmt.Errorf("failed to create data directory: %q %w", dir, err)
	}
	// ... .gitignore creation
}
```

**Section sources**
- [connect.go](file://internal/db/connect.go)
- [root.go](file://internal/cmd/root.go#L150-L187)

## Platform-Specific Startup Issues

### Windows

On Windows, path resolution for configuration files uses `LOCALAPPDATA` and `USERPROFILE` environment variables:

```go
if runtime.GOOS == "windows" {
	localAppData := os.Getenv("LOCALAPPDATA")
	if localAppData == "" {
		localAppData = filepath.Join(os.Getenv("USERPROFILE"), "AppData", "Local")
	}
	return filepath.Join(localAppData, appName, fmt.Sprintf("%s.json", appName))
}
```

Issues can arise if these environment variables are not properly set.

### macOS and Linux

Unix-like systems use XDG Base Directory specifications when available, falling back to home directory paths:

```go
xdgConfigHome := os.Getenv("XDG_CONFIG_HOME")
if xdgConfigHome != "" {
	return filepath.Join(xdgConfigHome, appName, fmt.Sprintf("%s.json", appName))
}
return filepath.Join(os.Getenv("HOME"), ".config", appName, fmt.Sprintf("%s.json", appName))
```

Permission issues on Unix systems often stem from incorrect file ownership or restrictive umask settings.

**Section sources**
- [load.go](file://internal/config/load.go#L540-L587)
- [load.go](file://internal/config/load.go#L586-L609)

## Diagnostic Procedures

### Using Verbose Logging

The `crush run --verbose` flag enables detailed diagnostic output. This is implemented through the debug flag in `root.go`:

```go
rootCmd.PersistentFlags().BoolP("debug", "d", false, "Debug")
```

When debug mode is enabled, additional logging is configured:

```go
if debug {
	cfg.Options.Debug = true
}

// Setup logs
log.Setup(
	filepath.Join(cfg.Options.DataDirectory, "logs", fmt.Sprintf("%s.log", appName)),
	cfg.Options.Debug,
)
```

Logs are stored in `./.crush/logs/crush.log` relative to the project directory.

### Step-by-Step Debugging

1. **Verify configuration file locations** - Check all possible paths in priority order
2. **Validate JSON syntax** - Use `jsonlint` or similar tools to verify configuration integrity
3. **Check environment variables** - Ensure required API keys are set
4. **Inspect data directory permissions** - Verify write access to `.crush` directory
5. **Examine log files** - Review `crush.log` for specific error messages

**Section sources**
- [root.go](file://internal/cmd/root.go#L10-L20)
- [load.go](file://internal/config/load.go#L60-L64)

## Troubleshooting Examples

### Error: "config not found"

This warning appears when no configuration files are found in the search paths. Solution: Create a `crush.json` file with at least one provider configuration.

```json
{
  "providers": {
    "openai": {
      "api_key": "$OPENAI_API_KEY"
    }
  }
}
```

### Error: "failed to open database"

This indicates a problem with SQLite database access. Possible causes:
- Missing `.crush` directory
- Permission issues
- Corrupted database file

Solution: Ensure the data directory exists and is writable, or remove the corrupted database file to force recreation.

### Error: "no providers configured"

This occurs when the configuration contains no valid providers. Check that:
- Provider configuration syntax is correct
- Required environment variables are set
- Custom provider types are valid (`openai` or `anthropic`)

**Section sources**
- [load.go](file://internal/config/load.go#L60-L119)
- [config.go](file://internal/config/config.go)

## Solutions and Recovery

### Configuration Reinitialization

To reset configuration, remove or rename configuration files and restart Crush. The application will create a new data directory structure:

```bash
# Remove project-level configuration
rm crush.json .crush.json

# Remove global configuration (Unix)
rm ~/.config/crush/crush.json

# Remove data directory
rm -rf .crush/
```

### Manual Database Repair

For database corruption issues:

1. Close Crush if running
2. Navigate to the data directory (`.crush/` by default)
3. Backup the current database: `cp crush.db crush.db.bak`
4. Remove the database: `rm crush.db`
5. Restart Crush to trigger database recreation

### Environment Setup

Ensure required environment variables are set:

```bash
# Example for OpenAI
export OPENAI_API_KEY="your-key-here"

# Example for Anthropic  
export ANTHROPIC_API_KEY="your-key-here"

# Then start Crush
crush --debug
```

**Section sources**
- [root.go](file://internal/cmd/root.go#L150-L187)
- [load.go](file://internal/config/load.go)
# File System Watcher Integration

<cite>
**Referenced Files in This Document**   
- [internal/lsp/watcher/watcher.go](file://internal/lsp/watcher/watcher.go)
- [internal/lsp/watcher/ulimit_linux.go](file://internal/lsp/watcher/ulimit_linux.go)
- [internal/lsp/watcher/ulimit_darwin.go](file://internal/lsp/watcher/ulimit_darwin.go)
- [internal/lsp/watcher/ulimit_bsd.go](file://internal/lsp/watcher/ulimit_bsd.go)
- [internal/lsp/watcher/ulimit_windows.go](file://internal/lsp/watcher/ulimit_windows.go)
- [internal/lsp/watcher/ulimit_fallback.go](file://internal/lsp/watcher/ulimit_fallback.go)
- [internal/lsp/methods.go](file://internal/lsp/methods.go)
- [internal/lsp/handlers.go](file://internal/lsp/handlers.go)
- [internal/app/lsp.go](file://internal/app/lsp.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Watcher Architecture and Lifecycle](#watcher-architecture-and-lifecycle)
3. [Cross-Platform File Watching Implementation](#cross-platform-file-watching-implementation)
4. [Event Processing and Debouncing](#event-processing-and-debouncing)
5. [File Event to LSP Notification Mapping](#file-event-to-lsp-notification-mapping)
6. [Resource Management and Limits](#resource-management-and-limits)
7. [Error Handling and Fallback Strategies](#error-handling-and-fallback-strategies)

## Introduction
The file system watcher component provides real-time monitoring of project directories and notifies LSP clients of file changes. This integration enables language servers to maintain accurate project state by receiving immediate updates when files are created, modified, or deleted. The implementation uses platform-specific APIs through the ulimit files to efficiently monitor file system events across different operating systems.

**Section sources**
- [internal/lsp/watcher/watcher.go](file://internal/lsp/watcher/watcher.go#L22-L33)
- [internal/lsp/watcher/watcher.go](file://internal/lsp/watcher/watcher.go#L43-L51)

## Watcher Architecture and Lifecycle
The file system watcher is implemented as the `WorkspaceWatcher` struct, which manages the lifecycle of file monitoring for a specific workspace. Each LSP client instance has its own watcher that monitors the project directory and forwards relevant events to the language server.

```mermaid
classDiagram
class WorkspaceWatcher {
+*lsp.Client client
+string name
+string workspacePath
+time.Duration debounceTime
+*csync.Map[string, *time.Timer] debounceMap
+[]protocol.FileSystemWatcher registrations
+sync.RWMutex registrationMu
+WatchWorkspace(ctx context.Context, workspacePath string)
+AddRegistrations(ctx context.Context, id string, watchers []protocol.FileSystemWatcher)
+isPathWatched(path string) (bool, protocol.WatchKind)
+matchesPattern(path string, pattern protocol.GlobPattern) bool
+debounceHandleFileEvent(ctx context.Context, uri string, changeType protocol.FileChangeType)
+handleFileEvent(ctx context.Context, uri string, changeType protocol.FileChangeType)
+notifyFileEvent(ctx context.Context, uri string, changeType protocol.FileChangeType) error
}
class Client {
+*exec.Cmd Cmd
+io.WriteCloser stdin
+*bufio.Reader stdout
+io.ReadCloser stderr
+string name
+[]string fileTypes
+func(name string, count int) onDiagnosticsChanged
+atomic.Int32 nextID
+map[int32]chan *Message handlers
+sync.RWMutex handlersMu
+map[string]ServerRequestHandler serverRequestHandlers
+sync.RWMutex serverHandlersMu
+map[string]NotificationHandler notificationHandlers
+sync.RWMutex notificationMu
+map[protocol.DocumentURI][]protocol.Diagnostic diagnostics
+sync.RWMutex diagnosticsMu
+map[string]*OpenFileInfo openFiles
+sync.RWMutex openFilesMu
+atomic.Value serverState
}
WorkspaceWatcher --> Client : "uses"
```

**Diagram sources **
- [internal/lsp/watcher/watcher.go](file://internal/lsp/watcher/watcher.go#L22-L33)
- [internal/lsp/client.go](file://internal/lsp/client.go#L25-L65)

**Section sources**
- [internal/lsp/watcher/watcher.go](file://internal/lsp/watcher/watcher.go#L22-L33)
- [internal/lsp/watcher/watcher.go](file://internal/lsp/watcher/watcher.go#L43-L51)
- [internal/app/lsp.go](file://internal/app/lsp.go#L89-L98)

## Cross-Platform File Watching Implementation
The file system watcher leverages platform-specific APIs through a unified interface, with different implementations for various operating systems. The core functionality uses `fsnotify` for cross-platform file monitoring, while the ulimit functions handle platform-specific file descriptor limits.

```mermaid
graph TD
A[WorkspaceWatcher] --> B[fsnotify.NewWatcher]
B --> C{Platform}
C --> |Linux| D[inotify]
C --> |macOS| E[kqueue]
C --> |BSD| F[kqueue]
C --> |Windows| G[ReadDirectoryChangesW]
C --> |Other| H[Fallback]
A --> I[Ulimit Function]
I --> J{Platform}
J --> |Linux| K[syscall.RLIMIT_NOFILE]
J --> |macOS| L[syscall.RLIMIT_NOFILE]
J --> |BSD| M[syscall.RLIMIT_NOFILE]
J --> |Windows| N[GetProcessHandleCount]
J --> |Other| O[Default 2048]
```

**Diagram sources **
- [internal/lsp/watcher/ulimit_linux.go](file://internal/lsp/watcher/ulimit_linux.go#L6-L24)
- [internal/lsp/watcher/ulimit_darwin.go](file://internal/lsp/watcher/ulimit_darwin.go#L6-L23)
- [internal/lsp/watcher/ulimit_bsd.go](file://internal/lsp/watcher/ulimit_bsd.go#L6-L24)
- [internal/lsp/watcher/ulimit_windows.go](file://internal/lsp/watcher/ulimit_windows.go#L16-L37)
- [internal/lsp/watcher/ulimit_fallback.go](file://internal/lsp/watcher/ulimit_fallback.go#L4-L7)

**Section sources**
- [internal/lsp/watcher/ulimit_linux.go](file://internal/lsp/watcher/ulimit_linux.go#L6-L24)
- [internal/lsp/watcher/ulimit_darwin.go](file://internal/lsp/watcher/ulimit_darwin.go#L6-L23)
- [internal/lsp/watcher/ulimit_bsd.go](file://internal/lsp/watcher/ulimit_bsd.go#L6-L24)
- [internal/lsp/watcher/ulimit_windows.go](file://internal/lsp/watcher/ulimit_windows.go#L16-L37)
- [internal/lsp/watcher/ulimit_fallback.go](file://internal/lsp/watcher/ulimit_fallback.go#L4-L7)

## Event Processing and Debouncing
The watcher implements a sophisticated event processing pipeline that includes filtering, debouncing, and batching to optimize LSP notifications. File events are debounced to prevent excessive notifications during rapid file changes, such as those that occur during save operations or bulk edits.

```mermaid
flowchart TD
A[File System Event] --> B{Event Type}
B --> |Create| C[Add to Watcher if Directory]
B --> |Write| D[Debounce 300ms]
B --> |Remove| E[Immediate Processing]
B --> |Rename| F[Delete + Create]
D --> G{Already Debouncing?}
G --> |Yes| H[Cancel Previous Timer]
G --> |No| I[Start New Timer]
H --> I
I --> J[Execute handleFileEvent]
J --> K[Send LSP Notification]
E --> K
F --> K
style D fill:#f9f,stroke:#333
style J fill:#bbf,stroke:#333
```

**Diagram sources **
- [internal/lsp/watcher/watcher.go](file://internal/lsp/watcher/watcher.go#L647-L663)
- [internal/lsp/watcher/watcher.go](file://internal/lsp/watcher/watcher.go#L666-L689)

**Section sources**
- [internal/lsp/watcher/watcher.go](file://internal/lsp/watcher/watcher.go#L647-L663)
- [internal/lsp/watcher/watcher.go](file://internal/lsp/watcher/watcher.go#L666-L689)

## File Event to LSP Notification Mapping
The watcher translates file system events into appropriate LSP notifications based on the event type and server registration. The mapping follows the LSP specification for `didChangeWatchedFiles` notifications, with special handling for certain event types that trigger additional actions.

```mermaid
sequenceDiagram
participant FS as File System
participant Watcher as WorkspaceWatcher
participant Client as LSP Client
participant Server as Language Server
FS->>Watcher : File Created
Watcher->>Watcher : Check isPathWatched()
alt Should Watch
Watcher->>Watcher : debounceHandleFileEvent()
Watcher->>Client : OpenFile() if high-priority
Watcher->>Client : notifyFileEvent(Created)
Client->>Server : workspace/didChangeWatchedFiles
end
FS->>Watcher : File Modified
Watcher->>Watcher : Check isPathWatched()
alt Should Watch & File Open
Watcher->>Watcher : debounceHandleFileEvent()
Watcher->>Client : NotifyChange()
Client->>Server : textDocument/didChange
else Should Watch & File Closed
Watcher->>Client : notifyFileEvent(Changed)
Client->>Server : workspace/didChangeWatchedFiles
end
FS->>Watcher : File Deleted
Watcher->>Watcher : Check isPathWatched()
alt Should Watch
Watcher->>Client : ClearDiagnosticsForURI()
Watcher->>Client : handleFileEvent(Deleted)
Client->>Server : workspace/didChangeWatchedFiles
end
```

**Diagram sources **
- [internal/lsp/watcher/watcher.go](file://internal/lsp/watcher/watcher.go#L474-L496)
- [internal/lsp/watcher/watcher.go](file://internal/lsp/watcher/watcher.go#L601-L644)
- [internal/lsp/watcher/watcher.go](file://internal/lsp/watcher/watcher.go#L692-L711)
- [internal/lsp/methods.go](file://internal/lsp/methods.go#L541-L543)

**Section sources**
- [internal/lsp/watcher/watcher.go](file://internal/lsp/watcher/watcher.go#L474-L496)
- [internal/lsp/watcher/watcher.go](file://internal/lsp/watcher/watcher.go#L601-L644)
- [internal/lsp/watcher/watcher.go](file://internal/lsp/watcher/watcher.go#L692-L711)
- [internal/lsp/methods.go](file://internal/lsp/methods.go#L541-L543)

## Resource Management and Limits
The watcher implements several resource management strategies to prevent excessive system resource consumption. This includes file size limits, exclusion of common directories and file types, and limits on the number of files opened for certain language servers.

```mermaid
erDiagram
WATCHER ||--o{ REGISTRATION : has
WATCHER ||--o{ EXCLUSION : applies
WATCHER ||--o{ RESOURCE_LIMIT : enforces
REGISTRATION {
string id PK
protocol.GlobPattern globPattern
protocol.WatchKind kind
string basePath
}
EXCLUSION {
string name PK
boolean isDirectory
string patternType
}
RESOURCE_LIMIT {
string type PK
int64 value
string description
}
class WATCHER {
+maxFileSize: int64 = 5MB
+largeBinaryExtensions: map[string]bool
+excludedDirNames: map[string]bool
+excludedFileExtensions: map[string]bool
}
```

**Diagram sources **
- [internal/lsp/watcher/watcher.go](file://internal/lsp/watcher/watcher.go#L731-L800)
- [internal/lsp/watcher/watcher.go](file://internal/lsp/watcher/watcher.go#L847-L920)

**Section sources**
- [internal/lsp/watcher/watcher.go](file://internal/lsp/watcher/watcher.go#L731-L800)
- [internal/lsp/watcher/watcher.go](file://internal/lsp/watcher/watcher.go#L847-L920)

## Error Handling and Fallback Strategies
The watcher includes comprehensive error handling for various failure scenarios, including watch limit exceedances and platform-specific errors. The implementation provides fallback strategies to ensure continued operation even when certain features are unavailable.

```mermaid
stateDiagram-v2
[*] --> Initializing
Initializing --> Active : Success
Initializing --> Error : Failure
Active --> ProcessingEvents
ProcessingEvents --> Debouncing : Write Event
ProcessingEvents --> Notifying : Create/Delete Event
ProcessingEvents --> Error : Watch Error
Debouncing --> Active : Timer Expired
Notifying --> Active : Notification Sent
Error --> Recovering
Recovering --> Active : Success
Recovering --> Restarting : Permanent Failure
Restarting --> Initializing : Retry
note right of Error
Handles :
- Watch limit exceeded
- Permission denied
- Invalid paths
- Platform errors
end note
```

**Diagram sources **
- [internal/lsp/watcher/watcher.go](file://internal/lsp/watcher/watcher.go#L332-L471)
- [internal/lsp/handlers.go](file://internal/lsp/handlers.go#L65-L81)

**Section sources**
- [internal/lsp/watcher/watcher.go](file://internal/lsp/watcher/watcher.go#L332-L471)
- [internal/lsp/handlers.go](file://internal/lsp/handlers.go#L65-L81)
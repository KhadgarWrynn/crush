# File Operations

<cite>
**Referenced Files in This Document**   
- [internal/llm/tools/edit.go](file://internal/llm/tools/edit.go)
- [internal/llm/tools/write.go](file://internal/llm/tools/write.go)
- [internal/llm/tools/view.go](file://internal/llm/tools/view.go)
- [internal/llm/tools/multiedit.go](file://internal/llm/tools/multiedit.go)
- [internal/diff/diff.go](file://internal/diff/diff.go)
- [internal/history/file.go](file://internal/history/file.go)
- [internal/fsext/fileutil.go](file://internal/fsext/fileutil.go)
- [internal/permission/permission.go](file://internal/permission/permission.go)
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
This document provides a comprehensive analysis of Crush's secure file manipulation capabilities, focusing on the implementation of view, edit, write, and multiedit tools. The system emphasizes atomic operations, file versioning, and secure permission validation. File changes are tracked using an internal history system integrated with a database for session persistence. Diff generation is handled by the internal/diff package and displayed in TUI components. The documentation covers safe file path resolution using fsext utilities, permission validation, edge cases like concurrent modifications, large file handling, and encoding issues. Code examples demonstrate tool invocation from agent context and interaction with the permission system.

## Project Structure
The Crush repository is organized into a modular structure with clear separation of concerns. The internal directory contains core packages for file operations, including tools for editing, viewing, and writing files. The system integrates with LSP (Language Server Protocol) for real-time diagnostics, uses a database for persistent storage of file history, and implements a permission system for secure file access.

```mermaid
graph TD
subgraph "Core Tools"
ViewTool[View Tool]
EditTool[Edit Tool]
WriteTool[Write Tool]
MultiEditTool[MultiEdit Tool]
end
subgraph "Supporting Services"
DiffService[Diff Service]
HistoryService[History Service]
PermissionService[Permission Service]
Fsext[Fsext Utilities]
end
subgraph "Integration Points"
LSP[LSP Client]
Database[Database]
TUI[TUI Components]
end
ViewTool --> PermissionService
ViewTool --> Fsext
EditTool --> DiffService
EditTool --> HistoryService
EditTool --> PermissionService
WriteTool --> DiffService
WriteTool --> HistoryService
WriteTool --> PermissionService
MultiEditTool --> DiffService
MultiEditTool --> HistoryService
MultiEditTool --> PermissionService
HistoryService --> Database
EditTool --> LSP
WriteTool --> LSP
MultiEditTool --> LSP
ViewTool --> LSP
EditTool --> TUI
WriteTool --> TUI
ViewTool --> TUI
```

**Diagram sources**
- [internal/llm/tools/edit.go](file://internal/llm/tools/edit.go)
- [internal/llm/tools/write.go](file://internal/llm/tools/write.go)
- [internal/llm/tools/view.go](file://internal/llm/tools/view.go)
- [internal/llm/tools/multiedit.go](file://internal/llm/tools/multiedit.go)
- [internal/diff/diff.go](file://internal/diff/diff.go)
- [internal/history/file.go](file://internal/history/file.go)
- [internal/permission/permission.go](file://internal/permission/permission.go)
- [internal/fsext/fileutil.go](file://internal/fsext/fileutil.go)

**Section sources**
- [internal/llm/tools/edit.go](file://internal/llm/tools/edit.go)
- [internal/llm/tools/write.go](file://internal/llm/tools/write.go)
- [internal/llm/tools/view.go](file://internal/llm/tools/view.go)
- [internal/llm/tools/multiedit.go](file://internal/llm/tools/multiedit.go)

## Core Components
The file operations sub-system in Crush consists of four primary tools: View, Edit, Write, and MultiEdit. These tools provide secure, atomic file manipulation capabilities with comprehensive change tracking. Each tool follows a consistent pattern of permission validation, change tracking, and integration with the LSP system for real-time diagnostics.

The View tool allows reading file contents with line numbers and supports offset and limit parameters for large files. The Edit tool enables targeted text replacement with strict uniqueness requirements to prevent unintended changes. The Write tool provides complete file overwrites and is suitable for larger content modifications. The MultiEdit tool extends the Edit functionality by allowing multiple sequential edits to be applied atomically to a single file.

All tools integrate with the history service to maintain versioned copies of files and with the permission service to ensure secure access. The diff package generates unified diffs for all modifications, which are displayed in the TUI components to provide visual feedback on changes.

**Section sources**
- [internal/llm/tools/edit.go](file://internal/llm/tools/edit.go#L1-L538)
- [internal/llm/tools/write.go](file://internal/llm/tools/write.go#L1-L237)
- [internal/llm/tools/view.go](file://internal/llm/tools/view.go#L1-L375)
- [internal/llm/tools/multiedit.go](file://internal/llm/tools/multiedit.go#L1-L462)

## Architecture Overview
The file operations architecture in Crush follows a layered approach with clear separation between tool interfaces, business logic, and data persistence. The system ensures atomic operations, maintains comprehensive file versioning, and provides real-time feedback through LSP integration.

```mermaid
graph TD
Client[Agent/Client] --> ViewTool[View Tool]
Client --> EditTool[Edit Tool]
Client --> WriteTool[Write Tool]
Client --> MultiEditTool[MultiEdit Tool]
ViewTool --> PermissionService
EditTool --> PermissionService
WriteTool --> PermissionService
MultiEditTool --> PermissionService
PermissionService --> UserInterface[TUI Permission Dialogs]
ViewTool --> Fsext
EditTool --> Fsext
WriteTool --> Fsext
MultiEditTool --> Fsext
EditTool --> DiffService
WriteTool --> DiffService
MultiEditTool --> DiffService
EditTool --> HistoryService
WriteTool --> HistoryService
MultiEditTool --> HistoryService
HistoryService --> Database[(SQLite)]
ViewTool --> LSP
EditTool --> LSP
WriteTool --> LSP
MultiEditTool --> LSP
LSP --> LanguageServers[External LSP Servers]
EditTool --> TUI
WriteTool --> TUI
ViewTool --> TUI
MultiEditTool --> TUI
style Client fill:#f9f,stroke:#333
style Database fill:#ccf,stroke:#333
style LSP fill:#cfc,stroke:#333
style TUI fill:#fcc,stroke:#333
```

**Diagram sources**
- [internal/llm/tools/edit.go](file://internal/llm/tools/edit.go)
- [internal/llm/tools/write.go](file://internal/llm/tools/write.go)
- [internal/llm/tools/view.go](file://internal/llm/tools/view.go)
- [internal/llm/tools/multiedit.go](file://internal/llm/tools/multiedit.go)
- [internal/diff/diff.go](file://internal/diff/diff.go)
- [internal/history/file.go](file://internal/history/file.go)
- [internal/permission/permission.go](file://internal/permission/permission.go)
- [internal/fsext/fileutil.go](file://internal/fsext/fileutil.go)

## Detailed Component Analysis

### View Tool Analysis
The View tool provides secure file reading capabilities with several important features and constraints. It supports reading files with line numbers, handles large files through offset and limit parameters, and performs automatic permission checks for files outside the working directory.

```mermaid
sequenceDiagram
participant Agent
participant ViewTool
participant PermissionService
participant FileSystem
participant LSP
participant TUI
Agent->>ViewTool : Run(ViewParams)
ViewTool->>ViewTool : Validate parameters
alt File outside working directory
ViewTool->>PermissionService : Request read permission
PermissionService->>TUI : Show permission dialog
TUI->>PermissionService : User grants permission
PermissionService->>ViewTool : Permission granted
end
ViewTool->>FileSystem : Stat file
FileSystem-->>ViewTool : File info
ViewTool->>FileSystem : Read file content
FileSystem-->>ViewTool : Content
ViewTool->>ViewTool : Convert to UTF-8
ViewTool->>ViewTool : Add line numbers
ViewTool->>LSP : Notify file open
ViewTool->>TUI : Display file with diagnostics
ViewTool-->>Agent : Return content with metadata
```

**Diagram sources**
- [internal/llm/tools/view.go](file://internal/llm/tools/view.go#L1-L375)

**Section sources**
- [internal/llm/tools/view.go](file://internal/llm/tools/view.go#L1-L375)

### Edit Tool Analysis
The Edit tool implements targeted text replacement with strict safety requirements. It ensures changes are atomic and provides comprehensive change tracking through the history and diff systems.

```mermaid
sequenceDiagram
participant Agent
participant EditTool
participant PermissionService
participant HistoryService
participant DiffService
participant FileSystem
participant LSP
participant TUI
Agent->>EditTool : Run(EditParams)
EditTool->>EditTool : Validate parameters
EditTool->>FileSystem : Stat file
FileSystem-->>EditTool : File info
EditTool->>EditTool : Check last read time
EditTool->>FileSystem : Read current content
EditTool->>EditTool : Convert to Unix line endings
EditTool->>EditTool : Validate uniqueness of old_string
EditTool->>PermissionService : Request write permission
PermissionService-->>EditTool : Permission granted
EditTool->>DiffService : Generate diff
DiffService-->>EditTool : Unified diff
EditTool->>FileSystem : Write updated content
EditTool->>HistoryService : Create version
HistoryService-->>EditTool : Version created
EditTool->>LSP : Wait for diagnostics
LSP-->>EditTool : Diagnostics
EditTool->>TUI : Display result with diff
EditTool-->>Agent : Return response with metadata
```

**Diagram sources**
- [internal/llm/tools/edit.go](file://internal/llm/tools/edit.go#L1-L538)

**Section sources**
- [internal/llm/tools/edit.go](file://internal/llm/tools/edit.go#L1-L538)

### Write Tool Analysis
The Write tool provides complete file overwrites and is optimized for larger content modifications. It includes safety checks to prevent overwriting files that have been modified since last read.

```mermaid
sequenceDiagram
participant Agent
participant WriteTool
participant PermissionService
participant HistoryService
participant DiffService
participant FileSystem
participant LSP
participant TUI
Agent->>WriteTool : Run(WriteParams)
WriteTool->>WriteTool : Validate parameters
WriteTool->>FileSystem : Stat file
alt File exists
FileSystem-->>WriteTool : File info
WriteTool->>WriteTool : Check modification time
WriteTool->>FileSystem : Read current content
WriteTool->>WriteTool : Compare with new content
end
WriteTool->>WriteTool : Create parent directories
WriteTool->>PermissionService : Request write permission
PermissionService-->>WriteTool : Permission granted
WriteTool->>DiffService : Generate diff
DiffService-->>WriteTool : Unified diff
WriteTool->>FileSystem : Write content
WriteTool->>HistoryService : Create version
HistoryService-->>WriteTool : Version created
WriteTool->>LSP : Wait for diagnostics
LSP-->>WriteTool : Diagnostics
WriteTool->>TUI : Display result with diff
WriteTool-->>Agent : Return response with metadata
```

**Diagram sources**
- [internal/llm/tools/write.go](file://internal/llm/tools/write.go#L1-L237)

**Section sources**
- [internal/llm/tools/write.go](file://internal/llm/tools/write.go#L1-L237)

### MultiEdit Tool Analysis
The MultiEdit tool extends the Edit functionality by allowing multiple sequential edits to be applied atomically to a single file. This ensures that either all changes are applied or none are, maintaining file consistency.

```mermaid
flowchart TD
Start([Start MultiEdit]) --> ValidateParams["Validate Parameters<br/>- file_path required<br/>- at least one edit"]
ValidateParams --> ValidateEdits["Validate All Edits<br/>- old_string ≠ new_string<br/>- only first edit can create file"]
ValidateEdits --> CheckFileExistence["Check File Exists<br/>- Must exist unless creating"]
CheckFileExistence --> CheckReadTime["Check Last Read Time<br/>- Prevent concurrent modification"]
CheckReadTime --> ReadContent["Read Current Content"]
ReadContent --> ApplyEdits["Apply Edits Sequentially"]
ApplyEdits --> CheckChanges["Check if Content Changed"]
CheckChanges --> GenerateDiff["Generate Unified Diff"]
GenerateDiff --> RequestPermission["Request Write Permission"]
RequestPermission --> WriteFile["Write Updated Content"]
WriteFile --> UpdateHistory["Update File History"]
UpdateHistory --> NotifyLSP["Notify LSP for Diagnostics"]
NotifyLSP --> FormatResponse["Format Response with Metadata"]
FormatResponse --> End([Return Result])
style Start fill:#f9f,stroke:#333
style End fill:#f9f,stroke:#333
```

**Diagram sources**
- [internal/llm/tools/multiedit.go](file://internal/llm/tools/multiedit.go#L1-L462)

**Section sources**
- [internal/llm/tools/multiedit.go](file://internal/llm/tools/multiedit.go#L1-L462)

### Diff Service Analysis
The diff service provides unified diff generation for all file modifications, enabling visual tracking of changes in the TUI components.

```mermaid
classDiagram
class DiffService {
+GenerateDiff(beforeContent string, afterContent string, fileName string) string, int, int
}
class UnifiedDiff {
-header : string
-chunks : DiffChunk[]
+getAdditions() : int
+getRemovals() : int
}
class DiffChunk {
-header : string
-lines : DiffLine[]
}
class DiffLine {
-content : string
-type : LineType
}
enum LineType {
ADDED
REMOVED
UNCHANGED
}
DiffService --> UnifiedDiff : generates
UnifiedDiff --> DiffChunk : contains
DiffChunk --> DiffLine : contains
DiffLine --> LineType : has
```

**Diagram sources**
- [internal/diff/diff.go](file://internal/diff/diff.go#L1-L30)

**Section sources**
- [internal/diff/diff.go](file://internal/diff/diff.go#L1-L30)

### History Service Analysis
The history service maintains versioned copies of files in a database, enabling rollback and change tracking across sessions.

```mermaid
erDiagram
FILE_HISTORY {
string id PK
string session_id FK
string path
text content
int64 version
int64 created_at
int64 updated_at
}
SESSION {
string id PK
int64 created_at
int64 updated_at
}
FILE_HISTORY ||--o{ SESSION : belongs to
```

**Diagram sources**
- [internal/history/file.go](file://internal/history/file.go#L1-L211)

**Section sources**
- [internal/history/file.go](file://internal/history/file.go#L1-L211)

## Dependency Analysis
The file operations sub-system has a well-defined dependency structure that ensures separation of concerns while enabling comprehensive functionality.

```mermaid
graph TD
ViewTool[View Tool] --> PermissionService
ViewTool --> Fsext
ViewTool --> LSP
ViewTool --> TUI
EditTool[Edit Tool] --> PermissionService
EditTool --> Fsext
EditTool --> DiffService
EditTool --> HistoryService
EditTool --> LSP
EditTool --> TUI
WriteTool[Write Tool] --> PermissionService
WriteTool --> Fsext
WriteTool --> DiffService
WriteTool --> HistoryService
WriteTool --> LSP
WriteTool --> TUI
MultiEditTool[MultiEdit Tool] --> PermissionService
MultiEditTool --> Fsext
MultiEditTool --> DiffService
MultiEditTool --> HistoryService
MultiEditTool --> LSP
MultiEditTool --> TUI
HistoryService --> Database
style ViewTool fill:#f9f,stroke:#333
style EditTool fill:#f9f,stroke:#333
style WriteTool fill:#f9f,stroke:#333
style MultiEditTool fill:#f9f,stroke:#333
style PermissionService fill:#cfc,stroke:#333
style Fsext fill:#cfc,stroke:#333
style DiffService fill:#cfc,stroke:#333
style HistoryService fill:#cfc,stroke:#333
style LSP fill:#cfc,stroke:#333
style TUI fill:#cfc,stroke:#333
style Database fill:#ccf,stroke:#333
```

**Diagram sources**
- [internal/llm/tools/edit.go](file://internal/llm/tools/edit.go)
- [internal/llm/tools/write.go](file://internal/llm/tools/write.go)
- [internal/llm/tools/view.go](file://internal/llm/tools/view.go)
- [internal/llm/tools/multiedit.go](file://internal/llm/tools/multiedit.go)
- [internal/diff/diff.go](file://internal/diff/diff.go)
- [internal/history/file.go](file://internal/history/file.go)
- [internal/permission/permission.go](file://internal/permission/permission.go)
- [internal/fsext/fileutil.go](file://internal/fsext/fileutil.go)

**Section sources**
- [internal/llm/tools/edit.go](file://internal/llm/tools/edit.go)
- [internal/llm/tools/write.go](file://internal/llm/tools/write.go)
- [internal/llm/tools/view.go](file://internal/llm/tools/view.go)
- [internal/llm/tools/multiedit.go](file://internal/llm/tools/multiedit.go)
- [internal/diff/diff.go](file://internal/diff/diff.go)
- [internal/history/file.go](file://internal/history/file.go)
- [internal/permission/permission.go](file://internal/permission/permission.go)
- [internal/fsext/fileutil.go](file://internal/fsext/fileutil.go)

## Performance Considerations
The file operations system includes several performance optimizations:

1. **Large File Handling**: The View tool limits reads to 250KB and 2000 lines by default, with support for offset-based reading of specific sections.

2. **Efficient Directory Traversal**: The fsext package uses fastwalk for efficient directory traversal, with support for .gitignore and .crushignore files.

3. **Batch Operations**: The MultiEdit tool reduces I/O operations by applying multiple changes in a single write operation.

4. **Caching**: The permission system caches approved permissions to avoid repeated prompts for the same operations.

5. **Atomic Transactions**: The history service uses database transactions to ensure atomicity of version creation.

6. **Line-by-Line Processing**: The View tool uses bufio.Scanner for memory-efficient processing of large files.

7. **Pre-allocation**: The readTextFile function pre-allocates slices with expected capacity to reduce memory allocations.

## Troubleshooting Guide
This section addresses common issues and edge cases in the file operations system:

**Section sources**
- [internal/llm/tools/edit.go](file://internal/llm/tools/edit.go#L1-L538)
- [internal/llm/tools/write.go](file://internal/llm/tools/write.go#L1-L237)
- [internal/llm/tools/view.go](file://internal/llm/tools/view.go#L1-L375)
- [internal/llm/tools/multiedit.go](file://internal/llm/tools/multiedit.go#L1-L462)
- [internal/fsext/fileutil.go](file://internal/fsext/fileutil.go#L1-L252)

### Concurrent Modification
When a file is modified externally after being read but before being written, the system prevents overwrites:

```go
modTime := fileInfo.ModTime()
lastRead := getLastReadTime(filePath)
if modTime.After(lastRead) {
    return NewTextErrorResponse(
        fmt.Sprintf("file %s has been modified since it was last read (mod time: %s, last read: %s)",
            filePath, modTime.Format(time.RFC3339), lastRead.Format(time.RFC3339),
        )), nil
}
```

### Large File Handling
The View tool handles large files by limiting the amount of data read:

```go
const MaxReadSize = 250 * 1024
const DefaultReadLimit = 2000
const MaxLineLength = 2000

if fileInfo.Size() > MaxReadSize {
    return NewTextErrorResponse(fmt.Sprintf("File is too large (%d bytes). Maximum size is %d bytes",
        fileInfo.Size(), MaxReadSize)), nil
}
```

### Encoding Issues
The system validates UTF-8 encoding and handles different line endings:

```go
func ToUnixLineEndings(content string) (string, bool) {
    if strings.Contains(content, "\r\n") {
        return strings.ReplaceAll(content, "\r\n", "\n"), true
    }
    return content, false
}

func ToWindowsLineEndings(content string) (string, bool) {
    if !strings.Contains(content, "\r\n") {
        return strings.ReplaceAll(content, "\n", "\r\n"), true
    }
    return content, false
}
```

### Permission Management
The permission system handles both temporary and persistent permissions:

```go
func (s *permissionService) GrantPersistent(permission PermissionRequest) {
    s.notificationBroker.Publish(pubsub.CreatedEvent, PermissionNotification{
        ToolCallID: permission.ToolCallID,
        Granted:    true,
    })
    respCh, ok := s.pendingRequests.Get(permission.ID)
    if ok {
        respCh <- true
    }
    s.sessionPermissionsMu.Lock()
    s.sessionPermissions = append(s.sessionPermissions, permission)
    s.sessionPermissionsMu.Unlock()
}
```

## Conclusion
Crush's file operations sub-system provides a comprehensive, secure, and user-friendly interface for file manipulation. The system emphasizes safety through atomic operations, comprehensive permission validation, and protection against concurrent modifications. The integration of file versioning, diff generation, and LSP diagnostics provides a rich development experience with complete change tracking.

Key strengths of the system include:
- Strict validation of edit operations to prevent unintended changes
- Comprehensive history tracking with database persistence
- Real-time feedback through LSP integration
- Efficient handling of large files and directories
- Cross-platform compatibility with proper line ending handling
- Clear separation of concerns between tools, services, and utilities

The architecture enables both fine-grained text replacements and complete file overwrites, with the MultiEdit tool providing a powerful option for atomic multi-change operations. The system's design prioritizes safety and consistency while providing the flexibility needed for complex development workflows.
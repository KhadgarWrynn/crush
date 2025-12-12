# Web Access Tools

<cite>
**Referenced Files in This Document**   
- [fetch.go](file://internal/llm/tools/fetch.go)
- [download.go](file://internal/llm/tools/download.go)
- [tools.go](file://internal/llm/tools/tools.go)
- [permission.go](file://internal/permission/permission.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [HTTP Client Configuration](#http-client-configuration)
3. [Fetch Tool Implementation](#fetch-tool-implementation)
4. [Download Tool Implementation](#download-tool-implementation)
5. [Security and Permission Management](#security-and-permission-management)
6. [Content Processing and Format Conversion](#content-processing-and-format-conversion)
7. [Error Handling and Validation](#error-handling-and-validation)
8. [Usage Examples](#usage-examples)
9. [Configuration and Best Practices](#configuration-and-best-practices)

## Introduction
The web access tools in this system provide secure mechanisms for retrieving remote resources through HTTP/HTTPS protocols. These tools enable users to fetch web content and download files with built-in safeguards for security, performance, and reliability. The implementation focuses on secure retrieval of remote resources with configurable timeout and size limits, supporting various use cases such as retrieving code snippets, documentation, or assets from URLs.

The system includes two primary tools: the Fetch tool for retrieving content from URLs and returning it in specified formats, and the Download tool for saving binary data to local files. Both tools incorporate comprehensive security measures including permission checks, content validation, and automatic virus scanning integration through the system's permission service.

**Section sources**
- [fetch.go](file://internal/llm/tools/fetch.go#L1-L264)
- [download.go](file://internal/llm/tools/download.go#L1-L224)

## HTTP Client Configuration
The web access tools utilize specialized HTTP client configurations optimized for different use cases. The Fetch tool employs a client with a 30-second timeout, while the Download tool uses a more generous 5-minute timeout to accommodate larger file transfers. Both clients share common transport settings that optimize connection management.

The HTTP client configuration includes settings for maximum idle connections (100 total, 10 per host) and an idle connection timeout of 90 seconds. This configuration balances performance with resource efficiency, allowing for connection reuse while preventing stale connections from consuming resources indefinitely. The User-Agent header is set to "crush/1.0" for all requests, providing identification to remote servers.

These configurations are implemented through the NewFetchTool and NewDownloadTool factory functions, which initialize the respective tools with their specific client settings. The transport layer handles HTTP redirects automatically, ensuring seamless access to resources that may be relocated.

```mermaid
classDiagram
class fetchTool {
+client *http.Client
+permissions permission.Service
+workingDir string
+Run(ctx context.Context, call ToolCall) (ToolResponse, error)
}
class downloadTool {
+client *http.Client
+permissions permission.Service
+workingDir string
+Run(ctx context.Context, call ToolCall) (ToolResponse, error)
}
class http.Client {
+Timeout time.Duration
+Transport *http.Transport
}
class http.Transport {
+MaxIdleConns int
+MaxIdleConnsPerHost int
+IdleConnTimeout time.Duration
}
fetchTool --> http.Client : "uses"
downloadTool --> http.Client : "uses"
http.Client --> http.Transport : "configures"
```

**Diagram sources**
- [fetch.go](file://internal/llm/tools/fetch.go#L68-L81)
- [download.go](file://internal/llm/tools/download.go#L67-L80)

## Fetch Tool Implementation
The Fetch tool enables retrieval of content from URLs with support for three output formats: text, markdown, and HTML. It implements a comprehensive parameter validation system that checks for required URL and format parameters, validates protocol schemes (HTTP/HTTPS only), and enforces a maximum response size of 5MB through io.LimitReader.

The tool processes requests through a structured workflow that begins with parameter validation, followed by permission checks, and then HTTP request execution. When retrieving HTML content, the tool can convert it to other formats using specialized functions: extractTextFromHTML for plain text extraction and convertHTMLToMarkdown for markdown conversion. For HTML format requests, the tool extracts only the body content from the document.

The Fetch tool supports optional timeout parameters with a maximum limit of 120 seconds. Timeouts are implemented using Go's context package, ensuring that requests are properly canceled when they exceed the specified duration. The tool also validates that response content is valid UTF-8 before returning it to prevent encoding issues.

```mermaid
sequenceDiagram
participant User as "User"
participant FetchTool as "Fetch Tool"
participant HTTPClient as "HTTP Client"
participant RemoteServer as "Remote Server"
User->>FetchTool : Request URL with format
FetchTool->>FetchTool : Validate parameters
FetchTool->>FetchTool : Check permissions
FetchTool->>FetchTool : Apply timeout context
FetchTool->>HTTPClient : Create GET request
HTTPClient->>RemoteServer : Send HTTP request
RemoteServer-->>HTTPClient : Return response
HTTPClient-->>FetchTool : Deliver response
FetchTool->>FetchTool : Process content by format
FetchTool-->>User : Return formatted content
```

**Diagram sources**
- [fetch.go](file://internal/llm/tools/fetch.go#L110-L239)

## Download Tool Implementation
The Download tool specializes in retrieving binary data from URLs and saving it to local files with a maximum file size limit of 100MB. It extends the basic fetch functionality by adding file system operations, including automatic creation of parent directories and direct streaming of content to disk.

The tool converts relative file paths to absolute paths using the working directory context, ensuring files are saved in the appropriate location. Before downloading, it checks the Content-Length header when available to reject files that exceed the size limit without initiating the download. The download process uses io.Copy with a limited reader to prevent excessive memory usage and ensure the size constraint is enforced.

File writing operations include safeguards against overwriting existing files, though the current implementation will overwrite files without warning. The tool creates the output file with default permissions (0o755) and streams data directly from the HTTP response to minimize memory footprint. Upon successful download, the tool returns metadata including the number of bytes written and the detected Content-Type.

```mermaid
flowchart TD
Start([Start Download]) --> ValidateInput["Validate URL and file path"]
ValidateInput --> InputValid{"Input Valid?"}
InputValid --> |No| ReturnError["Return validation error"]
InputValid --> |Yes| CheckPermission["Check permissions"]
CheckPermission --> PermissionGranted{"Permission granted?"}
PermissionGranted --> |No| ReturnError
PermissionGranted --> |Yes| HandleTimeout["Apply timeout context"]
HandleTimeout --> CreateRequest["Create HTTP request"]
CreateRequest --> SendRequest["Send request to server"]
SendRequest --> CheckSize["Check Content-Length"]
CheckSize --> SizeValid{"Size within limit?"}
SizeValid --> |No| ReturnError
SizeValid --> |Yes| CreateDirs["Create parent directories"]
CreateDirs --> CreateFile["Create output file"]
CreateFile --> StreamData["Stream data to file"]
StreamData --> CheckLimit["Check size limit during copy"]
CheckLimit --> LimitExceeded{"Size limit exceeded?"}
LimitExceeded --> |Yes| Cleanup["Remove incomplete file"]
LimitExceeded --> |No| GenerateResponse["Generate success response"]
Cleanup --> ReturnError
GenerateResponse --> End([Return success])
```

**Diagram sources**
- [download.go](file://internal/llm/tools/download.go#L108-L222)

## Security and Permission Management
Both web access tools integrate with the system's comprehensive permission service to enforce security policies. Before executing any network request, the tools request permission through the permission.Request method, providing detailed information about the operation including the target URL, action type, and session context.

The permission system implements multiple layers of authorization: session-based auto-approval, tool-specific allowlists, and interactive user approval for sensitive operations. The CreatePermissionRequest structure captures essential details for authorization decisions, including session ID, tool call ID, tool name, action type, description, parameters, and file path.

Security restrictions include protocol enforcement (HTTP/HTTPS only), domain limitations through the permission system, and content type validation. The tools automatically set appropriate headers and validate responses to prevent certain types of attacks. The permission service also supports automatic virus scanning integration by allowing external scanners to subscribe to file operations.

```mermaid
classDiagram
class CreatePermissionRequest {
+SessionID string
+ToolCallID string
+ToolName string
+Description string
+Action string
+Params any
+Path string
}
class PermissionRequest {
+ID string
+SessionID string
+ToolCallID string
+ToolName string
+Description string
+Action string
+Params any
+Path string
}
class PermissionService {
+Request(opts CreatePermissionRequest) bool
+GrantPersistent(permission PermissionRequest)
+Grant(permission PermissionRequest)
+Deny(permission PermissionRequest)
+AutoApproveSession(sessionID string)
}
class fetchTool {
+permissions permission.Service
}
class downloadTool {
+permissions permission.Service
}
fetchTool --> PermissionService : "uses"
downloadTool --> PermissionService : "uses"
PermissionService --> CreatePermissionRequest : "accepts"
PermissionService --> PermissionRequest : "manages"
```

**Diagram sources**
- [permission.go](file://internal/permission/permission.go#L18-L54)
- [fetch.go](file://internal/llm/tools/fetch.go#L31-L31)
- [download.go](file://internal/llm/tools/download.go#L31-L31)

## Content Processing and Format Conversion
The Fetch tool implements sophisticated content processing capabilities that transform retrieved data based on the requested format. For HTML content, the tool uses the goquery library to parse documents and extract specific elements, while the html-to-markdown library handles format conversion to preserve semantic structure.

When requesting text format, HTML content is processed to extract plain text from the body element, with whitespace normalized to improve readability. Markdown format requests convert HTML to markdown syntax while preserving structural elements, with the result wrapped in code blocks for consistent presentation. HTML format requests extract only the body content and wrap it in a minimal HTML document structure.

The content processing pipeline includes UTF-8 validation to ensure text integrity and prevent encoding-related issues. Response content is also subject to a secondary size limit (MaxReadSize) that truncates excessively long content, appending a notice to indicate truncation. This prevents overwhelming the system with extremely large text responses even within the 5MB download limit.

**Section sources**
- [fetch.go](file://internal/llm/tools/fetch.go#L194-L237)

## Error Handling and Validation
The web access tools implement comprehensive error handling and validation at multiple levels. Input validation occurs at the beginning of the Run method, checking for required parameters, valid URL protocols, and acceptable format values. Invalid inputs result in descriptive error responses that help users correct their requests.

Network errors are wrapped with contextual information to aid debugging, while HTTP status codes are translated into user-friendly error messages. The tools handle various failure scenarios including connection timeouts, server errors, and network interruptions. For download operations, the system includes cleanup procedures that remove partially downloaded files when size limits are exceeded.

Content validation includes UTF-8 compliance checks and size limit enforcement through io.LimitReader. The tools also validate that HTML parsing operations succeed before attempting to extract content. All error conditions are communicated through the ToolResponse structure with the IsError flag set to true, ensuring consistent error reporting across the system.

**Section sources**
- [fetch.go](file://internal/llm/tools/fetch.go#L112-L119)
- [download.go](file://internal/llm/tools/download.go#L110-L121)

## Usage Examples
The web access tools support various use cases for retrieving remote resources. For code snippet retrieval, users can fetch content from GitHub gists or documentation sites in text or markdown format. Documentation can be retrieved from project websites or API reference pages, with markdown format preserving formatting for better readability.

Asset downloads include images, PDFs, and other binary files saved to the local file system. The tools can retrieve API responses in JSON format (as text) for integration with other processing tools. Examples include fetching README files from repositories, downloading configuration templates, or retrieving documentation for offline reference.

The tools are particularly useful for retrieving content from trusted domains as defined in the system's permission configuration. Users can specify timeouts for potentially slow resources and rely on the built-in size limits to prevent excessive bandwidth usage or storage consumption.

**Section sources**
- [fetch.go](file://internal/llm/tools/fetch.go#L38-L66)
- [download.go](file://internal/llm/tools/download.go#L37-L65)

## Configuration and Best Practices
Optimal use of the web access tools requires understanding their configuration options and limitations. The default timeout values are suitable for most scenarios, but users should adjust timeouts based on expected response times for specific resources. For large file downloads, the 100MB limit should be considered when planning retrieval operations.

Best practices include using relative paths for downloads when possible, specifying appropriate formats for the intended use case, and handling potential errors gracefully. Users should be aware that the tools cannot handle authentication or cookies, limiting their use to publicly accessible resources.

Security considerations include verifying that target domains are approved in the permission system and ensuring that downloaded content is scanned for malware when dealing with untrusted sources. The system's automatic permission requests provide an additional layer of security by requiring explicit approval for file system operations.

**Section sources**
- [fetch.go](file://internal/llm/tools/fetch.go#L50-L66)
- [download.go](file://internal/llm/tools/download.go#L49-L65)
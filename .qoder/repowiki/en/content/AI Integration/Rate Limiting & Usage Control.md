# Rate Limiting & Usage Control

<cite>
**Referenced Files in This Document**   
- [openai.go](file://internal/llm/provider/openai.go)
- [gemini.go](file://internal/llm/provider/gemini.go)
- [anthropic.go](file://internal/llm/provider/anthropic.go)
- [provider.go](file://internal/llm/provider/provider.go)
- [agent.go](file://internal/llm/agent/agent.go)
- [session.go](file://internal/session/session.go)
- [sessions.sql.go](file://internal/db/sessions.sql.go)
- [config.go](file://internal/config/config.go)
- [permission.go](file://internal/permission/permission.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Rate Limit Detection and Handling](#rate-limit-detection-and-handling)
3. [Client-Side Throttling and Retry Logic](#client-side-throttling-and-retry-logic)
4. [Usage Tracking and Cost Estimation](#usage-tracking-and-cost-estimation)
5. [Rate Limit State Persistence](#rate-limit-state-persistence)
6. [Custom Rate Limit Policies](#custom-rate-limit-policies)
7. [Fair Usage and Priority Queuing](#fair-usage-and-priority-queuing)
8. [User Notifications and Monitoring](#user-notifications-and-monitoring)
9. [Budget Caps and Usage Reports](#budget-caps-and-usage-reports)
10. [External Quota Integration](#external-quota-integration)

## Introduction
Crush implements comprehensive rate limiting and usage control mechanisms to manage interactions with AI providers efficiently. The system detects rate limits from provider responses, handles them gracefully through retry logic, and tracks usage at both session and global levels. This documentation details the architecture and implementation of these mechanisms, including client-side throttling, burst allowance configurations, token counting, cost estimation, and state persistence across sessions.

## Rate Limit Detection and Handling
Crush detects rate limits by analyzing provider API responses and implementing provider-specific error handling. Each provider client examines response status codes and error messages to identify rate limiting conditions.

For OpenAI, the system checks for HTTP 429 (Too Many Requests) and 500 (Internal Server Error) status codes, along with "rate limit exceeded" messages in the response body. The `shouldRetry` method in the OpenAI client parses the Retry-After header to determine the appropriate backoff duration.

```mermaid
flowchart TD
A["API Request"] --> B{"Error Occurred?"}
B --> |No| C["Success"]
B --> |Yes| D["Check Error Type"]
D --> E{"Rate Limit Error?"}
E --> |Yes| F["Parse Retry-After Header"]
F --> G["Calculate Backoff Duration"]
G --> H["Schedule Retry"]
E --> |No| I["Return Error"]
H --> J["Execute Retry"]
J --> B
```

**Diagram sources**
- [openai.go](file://internal/llm/provider/openai.go#L488-L534)

**Section sources**
- [openai.go](file://internal/llm/provider/openai.go#L488-L534)
- [gemini.go](file://internal/llm/provider/gemini.go#L415-L428)
- [anthropic.go](file://internal/llm/provider/anthropic.go#L482-L516)

## Client-Side Throttling and Retry Logic
Crush implements exponential backoff with jitter for retrying rate-limited requests. The retry mechanism follows a progressive delay pattern, doubling the wait time between attempts while adding random jitter to prevent thundering herd problems.

The system uses a maximum of 8 retry attempts before failing permanently. For each attempt, the backoff duration is calculated as 2000ms × 2^(n-1) where n is the attempt number, with an additional 20% jitter added to distribute retries.

```mermaid
sequenceDiagram
participant Client
participant Provider
participant RetryManager
Client->>Provider : API Request
Provider-->>Client : 429 Rate Limited
Client->>RetryManager : Handle Error
RetryManager->>RetryManager : Calculate Backoff (2^attempt * base)
RetryManager->>RetryManager : Add Jitter (20% of backoff)
RetryManager->>Client : Schedule Retry in [backoff+jitter]ms
Client->>Provider : Retry Request
```

**Diagram sources**
- [openai.go](file://internal/llm/provider/openai.go#L524-L533)

**Section sources**
- [openai.go](file://internal/llm/provider/openai.go#L524-L533)
- [gemini.go](file://internal/llm/provider/gemini.go#L415-L428)
- [anthropic.go](file://internal/llm/provider/anthropic.go#L482-L516)

## Usage Tracking and Cost Estimation
Crush tracks token usage and costs at both session and global levels. The system maintains counters for input tokens, output tokens, cache creation tokens, and cache read tokens, which are used to calculate costs based on provider pricing models.

Session-level usage is stored in the database and updated after each API call. The `TrackUsage` method in the agent service calculates the cost based on the model's cost per million tokens and updates the session's cost, prompt tokens, and completion tokens accordingly.

```mermaid
classDiagram
class Session {
+string ID
+int64 PromptTokens
+int64 CompletionTokens
+float64 Cost
+string SummaryMessageID
}
class TokenUsage {
+int64 InputTokens
+int64 OutputTokens
+int64 CacheCreationTokens
+int64 CacheReadTokens
}
class Model {
+string ID
+float64 CostPer1MIn
+float64 CostPer1MOut
+float64 CostPer1MInCached
+float64 CostPer1MOutCached
}
Session --> TokenUsage : "tracks"
TokenUsage --> Model : "cost calculation"
```

**Diagram sources**
- [agent.go](file://internal/llm/agent/agent.go#L708-L727)
- [sessions.sql.go](file://internal/db/sessions.sql.go#L109-L194)

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L708-L727)
- [session.go](file://internal/session/session.go#L103-L121)
- [sessions.sql.go](file://internal/db/sessions.sql.go#L109-L194)

## Rate Limit State Persistence
Rate limit states are persisted across sessions and shared between instances through the application's configuration and database storage. The system maintains session-level permissions and usage data in the database, allowing consistent behavior across restarts.

The permission service stores granted permissions in memory during a session, and these are automatically reapplied for identical requests within the same session. This reduces the need for repeated permission prompts and maintains continuity in user experience.

```mermaid
erDiagram
SESSION ||--o{ MESSAGE : contains
SESSION {
string id PK
string title
int64 prompt_tokens
int64 completion_tokens
float64 cost
string summary_message_id FK
}
MESSAGE {
string id PK
string session_id FK
string role
string parts
string model
string provider
int64 created_at
int64 updated_at
}
```

**Diagram sources**
- [session.go](file://internal/session/session.go#L103-L156)
- [sessions.sql.go](file://internal/db/sessions.sql.go#L109-L194)

**Section sources**
- [session.go](file://internal/session/session.go#L103-L156)
- [sessions.sql.go](file://internal/db/sessions.sql.go#L109-L194)
- [permission.go](file://internal/permission/permission.go#L75-L92)

## Custom Rate Limit Policies
Users can configure custom rate limit policies per provider through the application's configuration system. The config structure allows specifying provider-specific settings including API keys, base URLs, extra headers, and rate limit overrides.

The configuration system supports environment variable resolution, allowing sensitive information like API keys to be stored securely outside the configuration file. Providers can be enabled or disabled, and their models can be customized with specific rate limit parameters.

```mermaid
flowchart TD
A["Load Configuration"] --> B["Resolve Environment Variables"]
B --> C["Merge Provider Configurations"]
C --> D["Apply Default Models"]
D --> E["Validate Provider Connections"]
E --> F["Store Configuration"]
F --> G["Use in API Clients"]
```

**Diagram sources**
- [config.go](file://internal/config/config.go#L141-L207)

**Section sources**
- [config.go](file://internal/config/config.go#L141-L207)
- [provider.go](file://internal/llm/provider/provider.go#L141-L207)

## Fair Usage and Priority Queuing
Crush implements fair usage policies through its permission system and request queuing mechanism. The system prioritizes critical operations by managing a queue of pending requests and processing them in order of importance.

The permission service acts as a gatekeeper, requiring user approval for certain operations while allowing others to proceed automatically based on configuration. This ensures that resource-intensive operations are properly authorized while maintaining smooth operation for routine tasks.

```mermaid
flowchart LR
A["Incoming Request"] --> B{"Requires Permission?"}
B --> |Yes| C["Show Permission Prompt"]
C --> D["Wait for User Response"]
D --> E{"Approved?"}
E --> |Yes| F["Add to Execution Queue"]
E --> |No| G["Reject Request"]
B --> |No| F
F --> H["Process in Priority Order"]
H --> I["Execute Operation"]
```

**Diagram sources**
- [permission.go](file://internal/permission/permission.go#L125-L203)

**Section sources**
- [permission.go](file://internal/permission/permission.go#L125-L203)
- [queue.go](file://internal/tui/components/chat/queue.go#L1-L28)

## User Notifications and Monitoring
The system provides real-time feedback during throttling events through the TUI interface. When requests are queued due to rate limiting, a visual indicator shows the number of pending requests, keeping users informed about system status.

The agent service publishes events that are consumed by the UI components, allowing for dynamic updates to the interface. This includes progress indicators for long-running operations and notifications when requests are being retried due to rate limits.

```mermaid
sequenceDiagram
participant Agent
participant EventBroker
participant UIComponent
Agent->>EventBroker : Publish Throttling Event
EventBroker->>UIComponent : Deliver Event
UIComponent->>UIComponent : Update Queue Display
UIComponent->>User : Show Visual Indicator
```

**Diagram sources**
- [agent.go](file://internal/llm/agent/agent.go#L746-L752)
- [queue.go](file://internal/tui/components/chat/queue.go#L1-L28)

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L746-L752)
- [queue.go](file://internal/tui/components/chat/queue.go#L1-L28)
- [messages.go](file://internal/tui/components/chat/messages/messages.go#L255-L300)

## Budget Caps and Usage Reports
Crush supports budget caps and generates usage reports by tracking costs at the session level. The system calculates costs based on token usage and provider pricing, allowing users to monitor their spending and set limits.

Usage reports can be generated by querying the database for session data, aggregating token counts and costs across multiple sessions. This data can be used to create detailed reports showing usage patterns over time.

```mermaid
flowchart TD
A["Track Token Usage"] --> B["Calculate Cost"]
B --> C["Update Session Totals"]
C --> D["Persist to Database"]
D --> E["Generate Usage Reports"]
E --> F["Display in UI"]
F --> G["Alert on Budget Exceeded"]
```

**Diagram sources**
- [agent.go](file://internal/llm/agent/agent.go#L708-L727)
- [session.go](file://internal/session/session.go#L103-L121)

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L708-L727)
- [session.go](file://internal/session/session.go#L103-L121)

## External Quota Integration
The system can integrate with external quota management systems through its flexible configuration and event publishing architecture. The permission service and provider clients expose events that can be monitored by external systems for quota enforcement.

Custom MCP (Model Context Protocol) servers can be configured to handle specific quota management tasks, and the system supports HTTP, SSE, and stdio connections for integration with external services.

```mermaid
flowchart LR
A["Crush Application"] --> B["Event Broker"]
B --> C["External Quota System"]
C --> D["Quota Decision"]
D --> B
B --> A
A --> E["Provider API"]
E --> F["Rate Limit Response"]
F --> A
```

**Diagram sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L226-L275)
- [config.go](file://internal/config/config.go#L106-L117)

**Section sources**
- [mcp-tools.go](file://internal/llm/agent/mcp-tools.go#L226-L275)
- [config.go](file://internal/config/config.go#L106-L117)
# Model Selection & Management

<cite>
**Referenced Files in This Document**   
- [crush.json](file://crush.json)
- [config.go](file://internal/config/config.go)
- [provider.go](file://internal/config/provider.go)
- [resolve.go](file://internal/config/resolve.go)
- [provider.go](file://internal/llm/provider/provider.go)
- [models.go](file://internal/tui/components/dialogs/models/models.go)
- [load.go](file://internal/config/load.go)
- [README.md](file://README.md)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Configuration via crush.json and Environment Variables](#configuration-via-crushjson-and-environment-variables)
3. [Model Fallback Strategy](#model-fallback-strategy)
4. [Model Capabilities and Selection Criteria](#model-capabilities-and-selection-criteria)
5. [Cost-Aware Model Routing](#cost-aware-model-routing)
6. [Provider-Specific Model Mapping](#provider-specific-model-mapping)
7. [Dynamic Model Switching](#dynamic-model-switching)
8. [Model Versioning and Deprecation](#model-versioning-and-deprecation)
9. [Benchmarking and Custom Routes](#benchmarking-and-custom-routes)
10. [Conclusion](#conclusion)

## Introduction
Crush implements a sophisticated model selection and management system that enables users to configure, prioritize, and dynamically switch between various AI models based on task requirements, cost considerations, and capability needs. The system supports multiple providers including OpenAI, Anthropic, Gemini, Azure, Bedrock, and VertexAI, with flexible configuration options through both configuration files and environment variables. This document details the comprehensive model management framework, covering configuration mechanisms, fallback strategies, capability-based selection, cost optimization, and runtime model switching capabilities.

## Configuration via crush.json and Environment Variables
Model preferences in Crush are primarily configured through the `crush.json` configuration file, which allows users to specify preferred models for different task types (large and small). The configuration supports environment variable references through the `$VARIABLE_NAME` syntax, enabling secure API key management and dynamic configuration. Users can define model preferences with provider-specific identifiers, maximum token limits, and other model-specific parameters. The system resolves environment variables at runtime, allowing for flexible deployment across different environments without modifying configuration files.

```mermaid
flowchart TD
A["User Configuration"] --> B["crush.json"]
B --> C["Environment Variables"]
C --> D["Resolved Configuration"]
D --> E["Model Selection Logic"]
E --> F["Active Provider"]
```

**Diagram sources**
- [crush.json](file://crush.json)
- [config.go](file://internal/config/config.go#L242-L243)

**Section sources**
- [crush.json](file://crush.json)
- [config.go](file://internal/config/config.go#L51-L67)
- [resolve.go](file://internal/config/resolve.go#L37-L152)

## Model Fallback Strategy
When preferred models are unavailable, Crush implements a comprehensive fallback strategy to ensure uninterrupted service. The system first attempts to use the configured preferred model, and if that fails (due to unavailability, authentication issues, or other errors), it falls back to default models provided by the same provider. If the provider itself is unavailable, the system can switch to alternative providers based on configuration. This fallback mechanism is implemented through the `configureSelectedModels` method, which validates model availability and reverts to defaults when necessary. The system also maintains a cache of known providers to facilitate quick failover decisions.

**Section sources**
- [config.go](file://internal/config/config.go#L445-L508)
- [load.go](file://internal/config/load.go#L445-L508)

## Model Capabilities and Selection Criteria
Model selection in Crush considers various capabilities including context window size, vision support, tool calling, and reasoning capabilities. These attributes are defined in the provider configuration and influence model selection for specific tasks. For example, models with larger context windows are preferred for complex tasks requiring extensive context, while models with vision capabilities are selected for image-related tasks. The system evaluates these capabilities through the `catwalk.Model` structure, which includes properties like `ContextWindow`, `SupportsImages`, and `CanReason`. This capability-based selection ensures that the most appropriate model is chosen for each specific task type.

```mermaid
classDiagram
class SelectedModel {
+string Model
+string Provider
+string ReasoningEffort
+int64 MaxTokens
+bool Think
}
class ProviderConfig {
+string ID
+string Name
+string BaseURL
+catwalk.Type Type
+string APIKey
+bool Disable
+string SystemPromptPrefix
+map[string]string ExtraHeaders
+map[string]any ExtraBody
+map[string]string ExtraParams
+[]catwalk.Model Models
}
class catwalk_Model {
+string ID
+string Name
+float64 CostPer1MIn
+float64 CostPer1MOut
+float64 CostPer1MInCached
+float64 CostPer1MOutCached
+int64 ContextWindow
+int64 DefaultMaxTokens
+bool CanReason
+bool HasReasoningEffort
+string DefaultReasoningEffort
+bool SupportsImages
}
SelectedModel --> ProviderConfig : "references"
ProviderConfig --> catwalk_Model : "contains"
```

**Diagram sources**
- [config.go](file://internal/config/config.go#L51-L96)
- [README.md](file://README.md#L320-L388)

**Section sources**
- [config.go](file://internal/config/config.go#L51-L96)
- [README.md](file://README.md#L320-L388)

## Cost-Aware Model Routing
Crush implements cost-aware model routing by considering token pricing when selecting models for execution. Each model configuration includes cost metrics such as `CostPer1MIn`, `CostPer1MOut`, `CostPer1MInCached`, and `CostPer1MOutCached`, which are used to calculate the estimated cost of model usage. The system can optimize for cost efficiency by selecting less expensive models for simple tasks while reserving higher-cost, more capable models for complex operations. This cost-aware routing is particularly important for applications with budget constraints or those processing large volumes of requests. The cost tracking is integrated with session management, allowing users to monitor and control their AI usage expenses.

**Section sources**
- [agent.go](file://internal/llm/agent/agent.go#L708-L727)
- [README.md](file://README.md#L342-L345)

## Provider-Specific Model Mapping
The system maps provider-specific model names to generic identifiers through the configuration system, allowing for consistent model references across different providers. This mapping is implemented through the `Providers` field in the configuration, which contains provider-specific configurations with their respective model lists. Each provider can define its own set of available models with provider-specific identifiers, while the application refers to them through generic large/small model types. This abstraction layer enables users to switch between providers without changing their application logic, as long as the replacement provider supports equivalent model capabilities.

```mermaid
flowchart LR
A["Generic Model Type"] --> B["Large/Small"]
B --> C["Provider-Specific Model"]
C --> D["OpenAI: gpt-4o"]
C --> E["Anthropic: claude-3-opus"]
C --> F["Gemini: gemini-1.5-pro"]
D --> G["API Request"]
E --> G
F --> G
```

**Diagram sources**
- [config.go](file://internal/config/config.go#L243-L246)
- [provider.go](file://internal/llm/provider/provider.go#L142-L207)

**Section sources**
- [config.go](file://internal/config/config.go#L243-L246)
- [provider.go](file://internal/llm/provider/provider.go#L142-L207)

## Dynamic Model Switching
Crush supports dynamic model switching during runtime based on task requirements through its agent system and provider interface. The `NewProvider` function accepts options that specify the model type (large or small), allowing for programmatic model selection at runtime. The TUI interface provides a model selection dialog that enables users to switch models interactively, with changes taking effect immediately for subsequent operations. This dynamic switching capability is particularly useful for adapting to changing task requirements within a single session, such as switching from a small model for simple queries to a large model for complex reasoning tasks.

```mermaid
sequenceDiagram
participant User
participant TUI
participant Config
participant Provider
User->>TUI : Select Model
TUI->>Config : UpdatePreferredModel()
Config->>Config : SetConfigField()
Config->>Provider : NewProvider()
Provider->>Provider : Initialize Client
Provider-->>Config : Return Provider Instance
Config-->>TUI : Confirm Model Change
TUI-->>User : Model Changed Notification
```

**Diagram sources**
- [models.go](file://internal/tui/components/dialogs/models/models.go#L195-L210)
- [config.go](file://internal/config/config.go#L346-L351)

**Section sources**
- [models.go](file://internal/tui/components/dialogs/models/models.go#L195-L210)
- [config.go](file://internal/config/config.go#L346-L351)
- [tui.go](file://internal/tui/tui.go#L195-L210)

## Model Versioning and Deprecation
The model management system addresses model versioning and graceful degradation through its configuration and fallback mechanisms. When models are retired or deprecated, the system automatically falls back to available alternatives based on the configuration hierarchy. The provider configuration supports defining multiple models, allowing for smooth transitions between model versions. The system also maintains a cache of provider information with a 24-hour expiration, ensuring that changes to available models are detected and handled appropriately. This approach enables graceful degradation when models are retired, minimizing disruption to users while maintaining service availability.

**Section sources**
- [provider.go](file://internal/config/provider.go#L128-L133)
- [config.go](file://internal/config/config.go#L445-L508)

## Benchmarking and Custom Routes
While the current implementation does not include explicit benchmarking tools, the configuration system supports custom model routes through provider configuration. Users can define custom providers with OpenAI-compatible or Anthropic-compatible APIs, enabling integration with specialized or private models. The system's modular architecture allows for potential extension with benchmarking capabilities, where performance metrics could be collected and used to inform model selection. Custom routes can be configured with specific base URLs, headers, and authentication schemes, providing flexibility for integrating with various AI services and private deployments.

**Section sources**
- [README.md](file://README.md#L320-L388)
- [config.go](file://internal/config/config.go#L74-L89)

## Conclusion
Crush's model selection and management system provides a comprehensive framework for configuring, selecting, and managing AI models across multiple providers. The system balances flexibility with reliability through its configuration-driven approach, fallback strategies, and dynamic switching capabilities. By considering model capabilities, cost factors, and task requirements, the system ensures optimal model selection for various use cases. The integration of environment variables, provider-specific configurations, and runtime model switching creates a robust foundation for AI-powered applications with diverse requirements and constraints.
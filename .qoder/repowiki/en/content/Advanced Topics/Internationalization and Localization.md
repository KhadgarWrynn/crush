# Internationalization and Localization

<cite>
**Referenced Files in This Document**   
- [chat.go](file://internal/tui/components/chat/chat.go)
- [tui.go](file://internal/tui/tui.go)
- [messages.go](file://internal/tui/components/chat/messages/messages.go)
- [quit.go](file://internal/tui/components/dialogs/quit/quit.go)
- [util.go](file://internal/tui/util/util.go)
- [permissions.go](file://internal/tui/components/dialogs/permissions/permissions.go)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [UI Text Handling in TUI Components](#ui-text-handling-in-tui-components)
3. [Hardcoded Strings and Localization Challenges](#hardcoded-strings-and-localization-challenges)
4. [Strategies for Externalizing User-Facing Text](#strategies-for-externalizing-user-facing-text)
5. [Right-to-Left and Unicode Text Rendering](#right-to-left-and-unicode-text-rendering)
6. [Localization of System Messages](#localization-of-system-messages)
7. [Language Preference Configuration](#language-preference-configuration)
8. [AI-Generated Content Across Languages](#ai-generated-content-across-languages)
9. [Testing Localized Versions](#testing-localized-versions)
10. [Locale-Specific Formatting](#locale-specific-formatting)

## Introduction
The Crush application currently implements a terminal-based user interface (TUI) using the Bubble Tea framework, with user-facing text primarily hardcoded within the UI components. This document analyzes the current internationalization and localization considerations in Crush, focusing on the TUI components in `internal/tui/components/chat/chat.go` and `tui.go`. The analysis identifies areas where hardcoded strings present localization challenges and provides recommendations for implementing a comprehensive internationalization strategy that supports multiple languages in the terminal interface. The document covers text rendering, error message localization, language configuration, and challenges with AI-generated multilingual content.

## UI Text Handling in TUI Components
The Crush TUI components handle user interface text through direct string literals within the codebase, primarily in the chat and dialog components. The main chat interface in `internal/tui/components/chat/chat.go` manages message display and user interaction, while `internal/tui/tui.go` orchestrates the overall application state and navigation. These components use hardcoded strings for various UI elements, including dialog prompts, status messages, and interactive elements.

The message rendering system in `internal/tui/components/chat/messages/messages.go` processes both user and assistant messages, with specific handling for different message types and states. The component includes hardcoded text for special cases such as canceled operations ("*Canceled*"), error indicators ("ERROR"), and thinking states ("Thinking"). These strings are directly embedded in the rendering logic and are not separated from the code, making them difficult to localize.

Dialog components such as the quit dialog in `internal/tui/components/dialogs/quit/quit.go` contain user-facing text for confirmation prompts and button labels. The quit dialog displays the question "Do you want to quit?" with "Yes" and "No" buttons, all implemented as hardcoded strings within the `View()` method. Similarly, permission dialogs in `internal/tui/components/dialogs/permissions/permissions.go` use hardcoded text for button labels including "Allow", "Allow for Session", and "Deny", which are critical user interface elements that would need translation for different languages.

**Section sources**
- [chat.go](file://internal/tui/components/chat/chat.go#L1-L783)
- [tui.go](file://internal/tui/tui.go#L1-L624)
- [messages.go](file://internal/tui/components/chat/messages/messages.go#L1-L428)

## Hardcoded Strings and Localization Challenges
The Crush application exhibits significant localization challenges due to the extensive use of hardcoded strings throughout the TUI components. These hardcoded strings are present in various contexts, including user interface elements, error messages, and system notifications, creating barriers to supporting multiple languages.

In the chat component (`internal/tui/components/chat/chat.go`), hardcoded strings appear in error handling and informational messages. For example, the `CopySelectedText` method contains the hardcoded message "No text selected" when no text is available for copying, and "Selected text copied to clipboard" when text is successfully copied. These strings are embedded directly in the code and would require modification of the source code to translate into other languages.

The quit dialog in `internal/tui/components/dialogs/quit/quit.go` contains the hardcoded question "Do you want to quit?" which serves as a confirmation prompt. This string is rendered directly in the `View()` method and is not externalized, making it difficult to provide localized versions for different language speakers. Similarly, the permission dialog in `internal/tui/components/dialogs/permissions/permissions.go` uses hardcoded button labels such as "Allow", "Allow for Session", and "Deny", which are critical interactive elements that users must understand to make appropriate decisions.

Status and informational messages throughout the application are also hardcoded. The utility functions in `internal/tui/util/util.go` include `ReportInfo`, `ReportWarn`, and `ReportError` functions that generate status messages with hardcoded text. For instance, when a model change occurs, the system displays "large model changed to {model}" or "small model changed to {model}", with the terms "large" and "small" hardcoded in English.

These hardcoded strings present several localization challenges:
- They require code modifications to support new languages
- They make it difficult to maintain consistency across translations
- They prevent dynamic language switching without application restart
- They complicate the translation process by embedding text within code logic
- They increase the risk of translation errors when developers modify the source text

**Section sources**
- [quit.go](file://internal/tui/components/dialogs/quit/quit.go#L38-L120)
- [util.go](file://internal/tui/util/util.go#L1-L69)
- [permissions.go](file://internal/tui/components/dialogs/permissions/permissions.go#L1-L800)

## Strategies for Externalizing User-Facing Text
To address the localization challenges posed by hardcoded strings, Crush should implement a comprehensive strategy for externalizing all user-facing text. This approach would enable support for multiple languages without requiring code modifications for each translation.

The primary strategy involves creating a message catalog system that separates user-facing text from the application code. This system would use JSON or YAML files to store translations for different languages, with each file containing key-value pairs where the key represents the message identifier and the value contains the translated text. For example, a message catalog for English might include entries like `"quit_confirmation": "Do you want to quit?"` and `"copy_success": "Selected text copied to clipboard"`.

A message resolution service should be implemented to retrieve the appropriate translation based on the user's language preference. This service would load the appropriate message catalog file and provide a simple API for components to retrieve translated strings. The service could be integrated into the existing dependency injection system in `internal/tui/tui.go`, making it available to all UI components.

For dynamic content that includes variables, such as the model change message "large model changed to {model}", the message catalog should support parameterized strings using a standard format like ICU MessageFormat. This would allow translations to properly handle grammatical structures in different languages while maintaining the dynamic content. The message resolution service would then accept parameters and format the message appropriately for the target language.

The implementation should follow these steps:
1. Identify all hardcoded strings in the codebase
2. Create a message catalog with unique identifiers for each string
3. Replace hardcoded strings with calls to the message resolution service
4. Implement language detection and selection
5. Create a mechanism for loading translation files
6. Provide fallback behavior for missing translations

This approach would allow Crush to support multiple languages by simply adding new translation files without modifying the application code, making the localization process more maintainable and scalable.

**Section sources**
- [tui.go](file://internal/tui/tui.go#L97-L364)
- [chat.go](file://internal/tui/components/chat/chat.go#L749-L773)
- [util.go](file://internal/tui/util/util.go#L40-L45)

## Right-to-Left and Unicode Text Rendering
The Crush application must address right-to-left (RTL) text rendering and Unicode character handling to support languages such as Arabic, Hebrew, and various Asian scripts. The current implementation using the Bubble Tea framework and lipgloss styling library provides a foundation for handling diverse text rendering requirements, but specific considerations are needed for RTL and complex Unicode scenarios.

The application already demonstrates awareness of Unicode character handling through the use of the `github.com/charmbracelet/x/ansi` package, which includes functionality for truncating text while preserving Unicode characters. The `ansi.Truncate` function is used in several components to safely truncate text to a specified width, which is essential for preventing display issues with multi-byte characters. This functionality helps ensure that Unicode characters are not split incorrectly when text is truncated for display.

For RTL text rendering, the application would need to implement direction-aware layout calculations. The lipgloss library supports various alignment options, but explicit RTL support would require modifications to the layout system in `internal/tui/components/core/layout/`. Components would need to detect text direction and adjust alignment, padding, and other layout properties accordingly. For example, in RTL languages, the message border for user messages might need to appear on the right side instead of the left.

Unicode handling challenges include:
- Proper rendering of combining characters and diacritical marks
- Support for complex text layout in scripts like Arabic and Indic languages
- Correct handling of bidirectional text (mixing LTR and RTL content)
- Font fallback mechanisms for characters not supported by the primary font
- Input method editor (IME) support for languages requiring character composition

The application should also consider terminal compatibility, as not all terminal emulators support advanced Unicode features equally. A robust implementation would include fallback mechanisms for environments with limited Unicode support, potentially using ASCII approximations or simplified representations when necessary.

**Section sources**
- [messages.go](file://internal/tui/components/chat/messages/messages.go#L194-L196)
- [permissions.go](file://internal/tui/components/dialogs/permissions/permissions.go#L616-L628)
- [ansi.go](file://internal/ansiext/ansi.go#L1-L25)

## Localization of System Messages
System messages in Crush, including error messages, prompts, and notifications, are currently implemented as hardcoded strings that present significant localization challenges. These messages are generated by various components throughout the application and serve as critical communication channels between the system and the user.

Error messages are primarily generated through the utility functions in `internal/tui/util/util.go`, which include `ReportError`, `ReportWarn`, and `ReportInfo`. These functions create status messages with hardcoded English text, such as "Agent is busy, please wait..." when attempting to perform an action while the AI agent is processing. The `ReportError` function specifically formats error messages by appending "Error reported" to the error content, creating a compound message that would be difficult to translate naturally in other languages.

Prompt messages appear in various dialog components, with the quit dialog in `internal/tui/components/dialogs/quit/quit.go` containing the confirmation prompt "Do you want to quit?". This prompt is rendered with "Yes" and "No" buttons, all implemented as hardcoded strings. Similarly, the permission dialog in `internal/tui/components/dialogs/permissions/permissions.go` uses hardcoded prompts for various tool permissions, including "Tool" and "Path" labels in the dialog header.

Notifications and status updates are generated throughout the application, often containing dynamic content. For example, when a model is changed, the system displays "large model changed to {model}" or "small model changed to {model}", combining hardcoded text with dynamic values. These messages follow English grammatical structure, which may not translate directly to other languages with different word order or grammatical rules.

To properly localize these system messages, the application should:
1. Externalize all message text to translation files
2. Implement parameterized messages that support different grammatical structures
3. Provide context for translators to understand the message usage
4. Support pluralization rules that vary between languages
5. Implement message formatting that accommodates different text directions
6. Ensure error messages provide sufficient information for troubleshooting in any language

**Section sources**
- [util.go](file://internal/tui/util/util.go#L24-L30)
- [quit.go](file://internal/tui/components/dialogs/quit/quit.go#L68-L107)
- [permissions.go](file://internal/tui/components/dialogs/permissions/permissions.go#L273-L406)

## Language Preference Configuration
Language preferences in Crush should be configurable through both environment variables and configuration files to provide flexibility for different deployment scenarios. The application already demonstrates a sophisticated configuration system in `internal/config/` that can be extended to support language settings.

Environment variables provide a convenient way to set the language preference, especially in containerized or automated environments. The application could support environment variables such as `CRUSH_LANGUAGE` or `LANG` to specify the desired language. These variables would be read during application initialization in `internal/tui/tui.go` and used to determine the appropriate message catalog to load. The configuration system in `internal/config/load.go` already handles environment variables through the `PushPopCrushEnv` function, providing a foundation for adding language-specific environment variables.

Configuration files offer a more persistent way to store language preferences. The existing configuration system in `internal/config/config.go` uses JSON format and could be extended to include a `language` field in the configuration structure. This would allow users to set their preferred language in the `crush.json` configuration file, with the setting persisting across application restarts. The configuration could also support a language fallback chain, allowing users to specify multiple preferred languages in order of preference.

The language detection process should follow a hierarchy of sources:
1. Command-line arguments (highest priority)
2. Environment variables
3. Configuration file settings
4. System locale (lowest priority)

This hierarchy ensures that users can override language settings at different levels of specificity. The application should also provide commands or interface elements to change the language preference dynamically, with appropriate warnings about potential interface changes.

When implementing language configuration, the application should:
- Support standard language codes (e.g., en, fr, es, de, ja, zh)
- Allow specification of regional variants (e.g., en-US, en-GB)
- Provide a way to list available languages
- Implement graceful fallback to a default language when requested language is unavailable
- Cache loaded message catalogs to improve performance

**Section sources**
- [config.go](file://internal/config/config.go#L148-L209)
- [load.go](file://internal/config/load.go#L61-L120)
- [tui.go](file://internal/tui/tui.go#L602-L623)

## AI-Generated Content Across Languages
The integration of AI-generated content in Crush presents unique challenges for maintaining context across language boundaries. The application's architecture, which connects to various LLM providers through the `internal/llm/provider/` system, must handle multilingual content generation while preserving conversational context and user intent.

When users interact with the AI agent in different languages, the system must maintain coherence in the conversation history. The message storage system in `internal/db/models.go` and the session management in `internal/session/session.go` currently store messages with language-agnostic structures, but they lack explicit language metadata that would help maintain context. Adding language identification to message objects would enable the system to better handle multilingual conversations and provide appropriate responses.

Challenges with AI-generated multilingual content include:
- Maintaining consistent terminology and style across language switches
- Preserving context when the user switches languages mid-conversation
- Handling code and technical terms that may not have direct translations
- Managing mixed-language input where users combine multiple languages
- Ensuring that AI responses match the language of the user's query

The application should implement language detection for user input to automatically identify the language being used. This detection could leverage the AI model's capabilities or use dedicated language identification libraries. Once the language is identified, the system could include language hints in the prompts sent to the AI model, helping to ensure appropriate language selection in responses.

For technical content such as code examples, the system should recognize that certain elements should remain in their original form regardless of the conversation language. This requires sophisticated content analysis to distinguish between natural language text and code, configuration, or other technical content that should not be translated.

**Section sources**
- [provider.go](file://internal/llm/provider/provider.go)
- [agent.go](file://internal/llm/agent/agent.go)
- [message.go](file://internal/message/message.go)

## Testing Localized Versions
Testing localized versions of Crush requires a comprehensive strategy that addresses both functional correctness and linguistic accuracy. The testing approach should verify that all user-facing text is properly localized, that the application handles different languages correctly, and that the user experience remains consistent across language variants.

Automated testing should include:
- Verification that all hardcoded strings have been externalized
- Validation of message catalog completeness and consistency
- Testing of dynamic message formatting with various parameter combinations
- Verification of proper text truncation and overflow handling
- Testing of right-to-left text rendering and bidirectional text support
- Validation of locale-specific formatting for dates, numbers, and file paths

The application should implement a test mode that allows developers to easily switch between languages for manual testing. This could be activated through a command-line flag or environment variable, enabling quick verification of the user interface in different languages. The test mode could also include visual indicators for untranslated strings, helping to identify localization gaps.

Localization-specific test cases should include:
- Long text strings to test layout and truncation
- Text with special characters and diacritical marks
- Right-to-left languages to verify proper rendering
- Mixed-language content to test context switching
- Locale-specific formatting to verify correct implementation
- Error messages in different languages to ensure clarity

The testing framework should also include linguistic validation, potentially through integration with translation management platforms or human review processes. This ensures that translations are not only technically correct but also natural and appropriate for the target audience.

**Section sources**
- [tui.go](file://internal/tui/tui.go#L78-L94)
- [chat.go](file://internal/tui/components/chat/chat.go#L98-L100)
- [messages.go](file://internal/tui/components/chat/messages/messages.go#L87-L92)

## Locale-Specific Formatting
Locale-specific formatting for dates, numbers, and file paths is essential for providing a culturally appropriate user experience in Crush. The application must handle these formatting requirements to ensure that information is presented in a way that is familiar and understandable to users in different regions.

Date and time formatting should follow the conventions of the user's locale, including:
- Appropriate date order (e.g., MM/DD/YYYY vs DD/MM/YYYY vs YYYY/MM/DD)
- Localized month and day names
- 12-hour vs 24-hour time formats
- First day of the week
- Calendar systems (Gregorian vs others)

Number formatting requires attention to:
- Decimal and thousands separators (e.g., 1,000.00 vs 1.000,00)
- Currency symbols and placement
- Negative number representation
- Digit grouping patterns
- Scientific notation conventions

File path handling must consider:
- Directory separator characters (/ vs \)
- Character encoding for file names
- Case sensitivity conventions
- Reserved characters in file names
- Maximum path length limitations

The application should leverage standard libraries for locale-specific formatting rather than implementing custom solutions. For Go applications, the `golang.org/x/text` package provides comprehensive support for locale-aware formatting of dates, numbers, and other cultural conventions. The formatting functions should be integrated into the message rendering pipeline, ensuring that dynamic content is properly formatted according to the user's locale.

When implementing locale-specific formatting, the application should:
- Detect the user's locale from system settings or configuration
- Provide fallback formatting for unsupported locales
- Allow users to override automatic locale detection
- Ensure consistency in formatting across the entire interface
- Test formatting with edge cases and extreme values
- Handle situations where the terminal or environment has limited Unicode support

**Section sources**
- [styles.go](file://internal/tui/styles/theme.go)
- [util.go](file://internal/tui/util/util.go#L64-L69)
- [config.go](file://internal/config/config.go)
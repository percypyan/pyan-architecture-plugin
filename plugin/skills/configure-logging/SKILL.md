---
name: configure-logging
description: Set up PyanArchitecture LoggingManager or standalone PyanLogging, add a log category, attach metadata or capture logs in tests.
---

# Configure logging

Find the process bootstrap owner before adding a logger. Keep a single owner for swift-log.

## PyanArchitecture

Define string-backed category and metadata enums and keep a shared manager at the composition root.

```swift
enum AppCategory: String, LogCategory { case catalog }
enum AppKey: String, MetadataKey { case requestID }

let logging = LoggingManager<AppCategory, AppKey>()
let logger = logging.logger(for: .catalog)
```

The first `logger(for:)` automatically installs the default OSLog handler if needed. For a custom handler call `logging.bootstrap` before requesting any logger and pass the supplied metadata provider to the handler. Avoid a second global bootstrap. Inject the categorized logger into the service. Update shared values through `logging.metadataContainer.update(.requestID, value: requestID)` only for process-wide context. Keep concurrent request identifiers on their individual log records.

## Standalone PyanLogging

If the host already bootstraps swift-log, reuse it through `LoggerFactory<AppCategory>(label: "com.example.library").logger(for: .catalog)` or categorize an existing logger with `.categorized(AppCategory.catalog)`. For dynamic shared metadata pass a `MetadataContainer<AppKey>` instance's `provider` to the factory.

## Verify

For behavior that depends on log output use `MockLogHandler.Storage()` and `LoggingManager<AppCategory, AppKey>(withMockStorage: storage)` from PyanArchitectureTestSupport. Standalone tests link PyanLoggingTestSupport and inject `MockLogHandler(label: label, storage: storage)` through the logger factory. Inspect `storage.records` without changing global logging state.

---
name: configure-logging
description: "Add logs, categories or metadata, configure swift-log bootstrap or capture logs in tests with PyanArchitecture LoggingManager or PyanLogging."
---

# Configure logging

Find the process bootstrap owner and reuse the app's logging setup. If swift-log was bootstrapped outside LoggingManager, use the existing logger or LoggerFactory. Creating a LoggingManager and requesting a logger can attempt a second global bootstrap.

- For an existing manager add the category to its `LogCategory` enum, obtain `logging.logger(for: .catalog)` and inject it into the service.
- For a new manager or standalone PyanLogging [choose a bootstrap owner and metadata provider](references/setup.md).
- Keep request IDs on individual log records. Reserve shared metadata for process-wide values.

## Verify

For behavior that depends on log output use `MockLogHandler.Storage()` and `LoggingManager<AppCategory, AppKey>(withMockStorage: storage)` from PyanArchitectureTestSupport. Standalone tests link PyanLoggingTestSupport and inject `MockLogHandler(label: label, storage: storage)` through the logger factory. Inspect `storage.records` without changing global logging state.

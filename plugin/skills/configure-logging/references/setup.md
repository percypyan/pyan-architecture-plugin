# Configure the logging backend

## PyanArchitecture

Define string-backed category and metadata enums and keep a shared manager at the composition root.

```swift
enum AppCategory: String, LogCategory { case catalog }
enum AppKey: String, MetadataKey { case appVersion }

let logging = LoggingManager<AppCategory, AppKey>()
let logger = logging.logger(for: .catalog)
```

The first `logger(for:)` automatically installs the default OSLog handler if needed. For a custom handler call `logging.bootstrap` before requesting any logger and pass the supplied metadata provider to the handler. Avoid a second global bootstrap. Inject the categorized logger into the service. Update shared values through `logging.metadataContainer.update(.appVersion, value: appVersion)` only for process-wide context.

## Standalone PyanLogging

If the host already bootstraps swift-log, reuse it through `LoggerFactory<AppCategory>(label: "com.example.library").logger(for: .catalog)` or categorize an existing logger with `.categorized(AppCategory.catalog)`. For dynamic shared metadata pass a `MetadataContainer<AppKey>` instance's `provider` to the factory.

# Create an app without templates

In an empty directory confirm the app name, bundle identifier, platforms, deployment targets and project format when unspecified. Generate the project directly with the agreed tooling. A SwiftPM library alone cannot launch the app.

For native Xcode create an application target, its scheme, generated Info.plist, Swift 6 settings and matching deployment targets. Include the app sources exactly once, accounting for synchronized groups. Use the project's signing settings. Add a hosted unit test target for app code and a UI test target when that flow is requested.

Start with `App/<Name>App.swift`, `App/Dependencies.swift` and `App/Modules/<Feature>/`. Put `makeContainer()` in Dependencies.swift with its own PyanArchitecture import. This entry point uses the [library example](../../create-module/references/library.md).

```swift
import SwiftUI
import PyanArchitecture

@MainActor
func makeContainer() -> Container {
    Container().register(Catalog.self) { _ in ProductionCatalog() }
}

@main
struct LibraryApp: App {
    private let container = makeContainer()

    var body: some Scene {
        WindowGroup {
            LibraryBuilder(container: container)
        }
    }
}
```

Keep the container stable across body updates. [Configure logging](../../configure-logging/SKILL.md) before the first logger if needed. [Register services](../../inject-services/SKILL.md) before constructing consumers. When [using flags](../../manage-feature-flags/SKILL.md), gate dependent screens on manager readiness.

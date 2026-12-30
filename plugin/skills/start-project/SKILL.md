---
name: start-project
description: Initialize a new SwiftUI project with PyanArchitecture or integrate PyanArchitecture into an existing app. Use for target setup, file layout, dependencies and the first runnable feature.
---

# Start a Pyan app

## Establish the app target

Inspect the destination for an existing workspace, generator, package manifest or app entry point. Keep its source of truth. In an empty directory confirm the app name, bundle identifier, platforms, deployment targets and project format when unspecified. Generate the project directly with the agreed tooling. A SwiftPM library alone cannot launch the app.

For native Xcode create an application target, its scheme, generated Info.plist, Swift 6 settings and matching deployment targets. Include the app sources exactly once, accounting for synchronized groups. Use the project's signing settings. Add a hosted unit test target for app code and a UI test target when that flow is requested. Preserve an existing `@main`.

## Connect the package

In Xcode add the remote package with an up-to-next-minor rule from 0.6.0 and link PyanArchitecture to the app.

Check the consuming target and resolved versions. For a new SwiftPM client the baseline is Swift tools 6.2, iOS 18 or macOS 15. Add this dependency and link `.product(name: "PyanArchitecture", package: "pyan-architecture")` to the app.

```swift
.package(url: "https://github.com/percypyan/pyan-architecture.git", .upToNextMinor(from: "0.6.0"))
```

`import SwiftUI` and `import PyanArchitecture` in the feature. Version 0.6 re-exports PyanInject, PyanRouter, PyanLogging, PyanFeatureSwitcher and PyanMocking. Add test products only to their consumers. For other versions check the resolved sources before applying these recipes.

## Deliver the first screen

Start with `App/<Name>App.swift`, `App/Dependencies.swift` and `App/Modules/<Feature>/`. [Create the root module](../create-module/SKILL.md) with one real screen. This entry point matches the [library example](../create-module/references/library.md).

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

Keep the container stable across body updates. [Configure logging](../configure-logging/SKILL.md) before the first logger if needed. [Register services](../inject-services/SKILL.md) before constructing consumers. When [using flags](../manage-feature-flags/SKILL.md), gate dependent screens on manager readiness.

Resolve packages, build the selected scheme for its actual destination, inspect warnings and launch to the first screen. [Run related tests](../test-feature/SKILL.md). Check Release compilation when including debug-only mocks or previews. Report the created paths, launch scheme and any unverified step.

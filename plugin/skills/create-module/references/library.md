# Open Settings from the library

Use the [app entry point](../../start-project/SKILL.md) to mount this builder. The declarations below share one file for readability.

```swift
import SwiftUI
import PyanArchitecture

protocol Catalog {
    var title: String { get }
}

struct ProductionCatalog: Catalog {
    let title = "Library"
}

enum LibraryRoute: BuildableScreen {
    case shelf
    case settings

    var segue: Segue {
        switch self {
        case .shelf: .push
        case .settings: .sheet
        }
    }
}

@MainActor
struct LibraryBuilder: ModuleBuilder {
    let container: Container

    var root: some View { root(for: .shelf) }

    func build(screen: LibraryRoute, with router: any AssociatedRouter) -> any View {
        switch screen {
        case .shelf:
            ShelfScreen(presenter: .init(router: router, catalog: <~container))
        case .settings:
            SettingsBuilder(container: container, onDismiss: { router.dismissScreen() })
        }
    }
}

@MainActor
@Observable
@Presenter
final class ShelfPresenter {
    let router: any LibraryBuilder.AssociatedRouter
    let catalog: any Catalog

    init(router: any LibraryBuilder.AssociatedRouter, catalog: any Catalog) {
        self.router = router
        self.catalog = catalog
    }

    var title: String { catalog.title }

    func openSettings() {
        router.navigate(to: .settings)
    }
}

struct ShelfScreen: Screen {
    @State var presenter: ShelfPresenter

    var screenBody: some View {
        Button("Settings", action: presenter.openSettings)
            .navigationTitle(presenter.title)
    }
}

enum SettingsRoute: BuildableScreen {
    case general
}

@MainActor
struct SettingsBuilder: ModuleBuilder {
    let container: Container
    let onDismiss: () -> Void

    var root: some View { root(for: .general) }

    func build(screen: SettingsRoute, with router: any AssociatedRouter) -> any View {
        switch screen {
        case .general:
            GeneralScreen(presenter: .init(router: router, onDismiss: onDismiss))
        }
    }
}

@MainActor
@Observable
@Presenter
final class GeneralPresenter {
    let router: any SettingsBuilder.AssociatedRouter
    let onDismiss: () -> Void

    init(router: any SettingsBuilder.AssociatedRouter, onDismiss: @escaping () -> Void) {
        self.router = router
        self.onDismiss = onDismiss
    }
}

struct GeneralScreen: Screen {
    @State var presenter: GeneralPresenter

    var screenBody: some View {
        Button("Done", action: presenter.onDismiss)
    }
}
```

Changing the parent key's segue to `.push` keeps the child's API intact. The exit callback still targets the parent router.

# Test presenter behavior

Link `PyanArchitectureTestSupport` in the unit test target. It re-exports PyanRouterTestSupport and PyanLoggingTestSupport. Replace LibraryDemo with the target's module name. Exercise an action with a fresh mock router. This test uses the [library example](../../create-module/references/library.md) with a deterministic catalog.

```swift
import Testing
@testable import LibraryDemo
import PyanArchitectureTestSupport

@Test @MainActor func opensSettingsFromShelf() {
    let router = ShelfPresenter.MockRouter()
    let presenter = ShelfPresenter(router: router, catalog: FixedCatalog())
    presenter.openSettings()
    #expect(router.hasNavigated(to: .settings))
}

private struct FixedCatalog: Catalog {
    let title = "Books"
}
```

Assert the destination and payload, `hasPresented(modal:)` for overlays or a count when duplicates are the bug.

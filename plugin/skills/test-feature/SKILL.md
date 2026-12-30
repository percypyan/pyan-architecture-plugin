---
name: test-feature
description: Test a PyanArchitecture presenter, verify PyanRouter interactions, wait for callbacks with PyanTesting or configure UI test doubles with PyanMocking.
---

# Test a Pyan feature

## Presenter behavior

Link `PyanArchitectureTestSupport` in the unit test target. It re-exports PyanRouterTestSupport and PyanLoggingTestSupport. Import Testing and the module under test. Exercise an action with a fresh mock router. This test uses the [library example](../create-module/references/library.md) with a deterministic catalog.

```swift
import Testing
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

For standalone PyanRouter link PyanRouterTestSupport and use `MockRouter<MyBuilder>()`. Assert the destination including its payload, `hasPresented(modal:)` for overlays or a count when duplicates are the bug. For logging behavior see [capture logs](../configure-logging/SKILL.md).

## Callbacks

Link PyanTesting from pyan-testing to tests when needed. Prefer awaiting a direct result. If the callback outlives the registration closure, use `await confirmationWithTimeout(timeout: .milliseconds(100)) { confirm in … }` and call `confirm()` from the callback. Use `expectedCount: 0` only for a bounded absence check. It waits the entire interval.

## Launch a controlled app

1. Share a `#if DEBUG` string enum conforming to `UITestsMockIdentifier` between app and UI tests. The app gets PyanMocking through PyanArchitecture or links it directly. Keep PyanTesting on the test side.
2. In the debug app implement the service and `UITestsMock` with a matching static `id`. Build the mock in `fromEnvironment()` with `environmentConfig()`. For an async throwing method read `asyncThrowableMethod(identifier: "fetch")`, interpret the scoped values and return `try await fetchResult.simulate()` from the service.
3. Before any consumer resolves the service, call `MockCatalog.register(as: Catalog.self, in: container)` under DEBUG with a conforming UI mock. This helper installs a singleton only when the environment key exists. Allow overrides in the isolated test container if replacing an existing singleton.
4. In the UI test import PyanTesting and configure `app.configure(MockID.catalog).set("fetch.isFailing", value: true)` before `app.launch()`. Scope keys to the method read by the mock. Without XCUIApplication pass `MockEnvironment.variables` to the launched process.

Run the affected tests and verify that an ordinary launch keeps production services.

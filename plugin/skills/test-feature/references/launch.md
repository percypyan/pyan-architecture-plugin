# Launch a controlled app

1. Share a debug-only `enum MockID: String, UITestsMockIdentifier { case catalog }` between app and UI tests. Import PyanMocking in that shared file and make the product available to both targets. PyanTesting does not re-export it. Link PyanTesting only to tests.
2. In the debug app implement the service and `UITestsMock` with a matching static `id`. Build the mock in `fromEnvironment()` with `environmentConfig()`. For an async throwing method read `asyncThrowableMethod(identifier: "fetch")`, interpret the scoped values and return `try await fetchResult.simulate()` from the service.
3. Before any consumer resolves the service, call `UITestCatalog.register(as: Catalog.self, in: container)` under DEBUG with a conforming UI mock. This helper installs a singleton only when the environment key exists. Allow overrides in the isolated test container if replacing an existing singleton.
4. In the UI test import PyanTesting and configure `app.configure(MockID.catalog).set("fetch.isFailing", value: true)` before `app.launch()`. Scope keys to the method read by the mock. Without XCUIApplication create `var environment = MockEnvironment()`, call `environment.set("fetch.isFailing", value: true, for: MockID.catalog)` and pass `environment.variables` to the launched process.

Run the affected tests and verify that an ordinary launch keeps production services.

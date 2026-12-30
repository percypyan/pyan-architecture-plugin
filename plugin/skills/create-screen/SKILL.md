---
name: create-screen
description: "Add a SwiftUI screen or detail view in an app using PyanArchitecture, ModuleBuilder or @Presenter. Also use for presenter actions, lifecycle fixes and #MonitorChange observation."
---

# Create a Pyan screen

Find the owning builder and a neighboring screen. For an embedded view without routing or presenter lifecycle, use a plain SwiftUI View. For changes to an existing presenter, keep its route and files. If reacting to observable changes or fixing missed updates after re-entry, [check monitoring and lifecycle](references/monitoring.md).

## New destination

1. For the root screen, reuse its route if already defined. Otherwise add a case to the module's `BuildableScreen` enum. Carry the input needed to identify the destination, such as `case book(id: String)`. Update exhaustive switches, including `segue` if present.
2. Create `Screens/Book/BookPresenter.swift` and `Screens/Book/BookScreen.swift` in the same target. Import SwiftUI and PyanArchitecture in each. Use an `@MainActor @Observable @Presenter` final class with `let router: any LibraryBuilder.AssociatedRouter`. Initialize it with the router, route inputs and typed services. Put state changes, lifecycle work and navigation actions there.
3. Conform the view to `Screen`. Store `@State var presenter: BookPresenter` and implement `var screenBody: some View`. Bind controls to presenter actions. The default body delivers appearance and disappearance callbacks and clears monitoring.
4. In `build(screen:with:)` return `BookScreen(presenter: .init(router: router, id: id, catalog: <~container))` for the new case, matching the initializer. [Register dependencies](../inject-services/SKILL.md) before resolution. For a non-root destination wire `router.navigate(to: .book(id: id))` from the originating presenter.

For a complete example see [ShelfScreen and ShelfPresenter](../create-module/references/library.md).

Build the target, [preview meaningful states](../preview-feature/SKILL.md) and [test observable presenter behavior](../test-feature/SKILL.md).

---
name: create-screen
description: Add a screen and presenter to an existing PyanArchitecture module or fix Presenter lifecycle and #MonitorChange observation.
---

# Create a Pyan screen

Locate the owning builder and a neighboring screen. For an embedded reusable view with no route or presenter lifecycle, keep a plain SwiftUI View. For a destination follow the existing module's naming. [See the complete Shelf example](../create-module/references/library.md).

1. Add a case to the module's `BuildableScreen` enum. Carry the input needed to identify the destination, such as `case book(id: String)`. Update exhaustive switches, including `segue` if present.
2. Create `Screens/Book/BookPresenter.swift` and `Screens/Book/BookScreen.swift` in the same target. Import SwiftUI and PyanArchitecture in each. Use an `@MainActor @Observable @Presenter` final class with `let router: any LibraryBuilder.AssociatedRouter`. Initialize it with the router, route inputs and typed services. Put state changes, lifecycle work and navigation actions there.
3. Conform the view to `Screen`. Store `@State var presenter: BookPresenter` and implement `var screenBody: some View`. Bind controls to presenter actions. The default body delivers appearance and disappearance callbacks and clears monitoring.
4. In `build(screen:with:)` return `BookScreen(presenter: .init(router: router, id: id, catalog: <~container))` for the new case, matching the initializer. [Register dependencies](../inject-services/SKILL.md) before resolution. Wire `router.navigate(to: .book(id: id))` from the originating presenter.

## Observe state

For an observable service property, register inside `onAppear()`.

```swift
func onAppear() {
    #MonitorChange(of: service.title, initial: true) { _, title in
        self.title = title
    }
}
```

`initial: true` supplies the current value immediately with a nil previous value. Omit it for subsequent changes only. Registration deduplicates by call site. Registration in `init` misses reappearance. Manual Presenter conformance silently loses monitoring storage. Check disappearance and re-entry when observation changes.

Build the target, [preview meaningful states](../preview-feature/SKILL.md) and [test observable presenter behavior](../test-feature/SKILL.md).

---
name: preview-feature
description: Build or fix SwiftUI previews for a PyanArchitecture screen, modal or module with Previewer, mock dependencies or feature overrides.
---

# Preview a feature

Create `<Feature>Previewer.swift` beside the builder when setup is shared. Guard debug-only support and every preview that references it with `#if DEBUG` because Release builds compile previews too.

For the [library example](../create-module/references/library.md), put this in the app target.

```swift
import SwiftUI
import PyanArchitecture

#if DEBUG
struct MockCatalog: Catalog {
    let title: String
}

typealias LibraryPreviewer = Previewer<LibraryBuilder>

extension LibraryPreviewer {
    init() {
        let container = Container(overridableDependencies: true)
            .register(Catalog.self) { _ in MockCatalog(title: "Preview") }
        self.init(container: container, builder: LibraryBuilder(container: container))
    }
}

#Preview {
    LibraryPreviewer()
        .register(type: Catalog.self, MockCatalog(title: "Reading list"))
        .preview(screen: .shelf)
}
#endif
```

Use a fresh container per preview and give that same instance to both builder and previewer. Override singletons with `.registerSingleton`. For flags chain `.constant(FeatureType.self, enabled: true)` before rendering. Supply `featureManager:` to the initializer when the preview needs a base manager. Previewer registers the resulting manager and handles readiness.

Use `.previewModule()` to exercise navigation or `.preview(modal: .delete, over: .shelf)` for an existing overlay. Check the rendered state uses the mock and build Debug and Release.

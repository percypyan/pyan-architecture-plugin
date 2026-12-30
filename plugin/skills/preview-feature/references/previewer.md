# Create a shared previewer

Create `<Feature>Previewer.swift` beside the builder when setup is shared. Guard debug-only support and every preview that references it with `#if DEBUG` because Release builds compile previews too.

For the [library example](../../create-module/references/library.md), put this in the app target.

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

---
name: create-module
description: Create or connect a feature module in a PyanArchitecture app. Use for ModuleBuilder boundaries, root screens, tabs and parent-child composition.
---

# Create a Pyan module

Identify the entry route, root inputs, completion events and services shared with the parent. Add files to the feature target.

Keep the app's existing layout. For a fresh project start with one feature directory per module. A module can live in the app target. Split out a package only when the project needs that boundary.

```text
App/
  LibraryApp.swift
  Dependencies.swift
  Modules/
    Library/
      LibraryBuilder.swift
      LibraryPreviewer.swift
      Screens/
        LibraryRoute.swift
        Shelf/
          ShelfPresenter.swift
          ShelfScreen.swift
      Modals/
        LibraryModal.swift
        DeleteBook/DeleteBookModal.swift
      Services/
        Catalog/
          Catalog.swift
          ProductionCatalog.swift
          MockCatalog.swift
    Settings/
      SettingsBuilder.swift
      Screens/...
```

Create only the branches the feature uses. Move services shared across features to their common owner.

## Wire a feature

Use [the two-module example](references/library.md) for a working parent, child, injected service and dismissal callback.

1. Give each destination a `BuildableScreen` case with its input values. Map every case in `build(screen:with:)`. For overlays add `BuildableModal` and `build(modal:)`. A sheet is a screen segue.
2. Make the `ModuleBuilder` own the container and return `root(for: .shelf)` from `root`. For tabs return `ModuleTabs(builder: self, tabs: [...])` with one `ModuleTab(screen:title:systemImage:)` per distinct key. The key identifies its tab.
3. [Create each screen and presenter](../create-screen/SKILL.md). [Inject services](../inject-services/SKILL.md) in the builder. For the app root mount the builder in `WindowGroup`.

## Connect a child

Return the child builder from the parent's destination case. Pass shared dependencies and an output closure such as `onDismiss: { router.dismissScreen() }`. Forward the closure to the child's presenter. The child uses its own router for internal navigation. The parent owns the exit. Check entry, navigation inside the child and return to the original parent screen.

When crossing targets expose the child builder and initializer to the parent target. [Choose the transition](../wire-navigation/SKILL.md) on the parent key. Build, run affected tests and [preview the module](../preview-feature/SKILL.md) with isolated services when previews are needed.

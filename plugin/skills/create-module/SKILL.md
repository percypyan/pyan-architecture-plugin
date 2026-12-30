---
name: create-module
description: "Create a feature module, attach a child flow or add tabs in an app using PyanArchitecture ModuleBuilder. Use create-screen for a destination within an existing module."
---

# Create a Pyan module

Find a sibling builder and identify the new feature's root inputs, completion events and shared services. If the task only connects an existing child, skip to **Connect a child**.

## Define the module

1. Follow the existing layout. For the first module use [the file layout](references/layout.md). A feature directory can live in the app target.
2. Create `<Feature>Builder.swift` with an `@MainActor` struct conforming to `ModuleBuilder`. Store `let container: Container`. Define a `BuildableScreen` enum in `Screens/<Feature>Route.swift` and return `root(for: .shelf)` from `root` using the initial key. For tabs use `ModuleTabs(builder: self, tabs: [...])` with distinct screen keys and a valid initial index.
3. [Create the root screen and presenter](../create-screen/SKILL.md) and map every key in `build(screen:with:)`. [Inject services](../inject-services/SKILL.md) here when needed. For the app root mount the builder in `WindowGroup`.

## Connect a child

Add the child's entry case to the parent route enum. Return the child builder from that case with shared dependencies and an output closure such as `onDismiss: { router.dismissScreen() }`. Pass the closure to the child's presenter. The child uses its own router internally. Expose the builder and initializer to the parent when crossing targets.

For a concrete implementation see [the library and settings builders](references/library.md). For stack ownership and dismissal [choose the transition](../wire-navigation/SKILL.md) on the parent key. Build and verify entry, navigation within the child and return to the parent.

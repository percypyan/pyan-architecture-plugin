---
name: wire-navigation
description: "Open or dismiss a destination, sheet, cover or modal in a PyanRouter or PyanArchitecture app. Use for nested stacks and chained transitions."
---

# Wire navigation

Find the builder that owns the transition. A standalone `RouteBuilder` from PyanRouter and a PyanArchitecture `ModuleBuilder` share routing APIs. Use the supplied `any AssociatedRouter` in `build(screen:with:)`. Mount the builder as a View.

- For a destination add a `BuildableScreen` case with Hashable, Sendable inputs. Implement the switch in `build(screen:with:)` and call `router.navigate(to: .detail(id: id))`. The default segue pushes. Override `var segue: Segue` for `.sheet` or `.fullScreenCover` where supported. Full-screen cover is unavailable on macOS.
- For a custom overlay add a `BuildableModal` case, implement `Modal.content`, return `any Modal` from `build(modal:)` and pair `router.present(.confirmation)` with `router.dismissModal()`.
- To close what the router itself presented, call `dismissScreen()` on it. To close an enclosing presentation use `dismissSheet()` or `dismissFullScreenCover()` on supported platforms.

For a child builder or a transition that must continue after dismissal, [check stack ownership and navigation plans](references/transitions.md).

[Test the presenter's destination and payload](../test-feature/SKILL.md). Exercise back and dismissal from the actual stack for nested or chained transitions.

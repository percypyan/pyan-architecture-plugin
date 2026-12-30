---
name: wire-navigation
description: Implement pushes, sheets, overlays, dismissals or chained navigation with PyanRouter or a PyanArchitecture builder.
---

# Wire navigation

Find the builder that owns the transition. A standalone `RouteBuilder` from PyanRouter and a PyanArchitecture `ModuleBuilder` share routing APIs. Use the supplied `any AssociatedRouter` in `build(screen:with:)`. Mount the builder as a View. Its root owns the stack.

- For a destination add a `BuildableScreen` case with Hashable, Sendable inputs. Implement the switch in `build(screen:with:)` and call `router.navigate(to: .detail(id: id))`. The default segue pushes. Override `var segue: Segue` for `.sheet` or `.fullScreenCover` where supported. Full-screen cover is unavailable on macOS.
- For a custom overlay add a `BuildableModal` case, return an `any Modal` from `build(modal:)` and pair `router.present(.confirmation)` with `router.dismissModal()`.
- For one screen use `dismissScreen()`. To close an enclosing presentation use `dismissSheet()` or `dismissFullScreenCover()` on supported platforms.

## Child boundaries

[Connect the child builder](../create-module/SKILL.md) at the parent's destination. A pushed child joins the parent stack. Within it `dismissAll()` returns to the child root and `dismissScreen()` at that root removes the child. Calling the parent router's `dismissScreen()` removes the child and its pushes. A presented child gets a separate stack.

## Multiple steps

With PyanRouter 0.9.1 use `router.navigationPlan().dismissAll().navigate(to: .detail(id: id)).commit()` when the next route must use the surviving router. Put all dismissals first. A sheet or modal ends the plan. A cover allows navigation inside it.

[Test the presenter's destination and payload](../test-feature/SKILL.md). Exercise back and dismissal from the actual stack for nested or chained transitions.

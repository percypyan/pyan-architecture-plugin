# Nested and chained navigation

## Child boundaries

[Connect the child builder](../../create-module/SKILL.md) at the parent's destination. A pushed child joins the parent stack. Within it `dismissAll()` returns to the child root and `dismissScreen()` at that root removes the child. Calling the parent router's `dismissScreen()` removes the child and its pushes. A presented child gets a separate stack. At its root use the parent's exit callback to close the presentation. Dismissing a nonexistent screen triggers a debug assertion.

## Multiple steps

With PyanRouter 0.9.1 use `router.navigationPlan().dismissAll().navigate(to: .detail(id: id)).commit()` when the next route must use the surviving router. Put all dismissals first. A sheet or modal ends the plan. A cover allows navigation inside it.

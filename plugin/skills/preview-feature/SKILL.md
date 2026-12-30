---
name: preview-feature
description: "Add or fix a SwiftUI #Preview for a screen, modal or module in a PyanArchitecture project, including mock data and feature overrides."
---

# Preview a feature

Reuse the module's previewer. If missing, [create a Previewer with an isolated container](references/previewer.md). Guard previews that depend on debug-only symbols with `#if DEBUG` because Release builds compile previews too.

Use a fresh container per preview and give that same instance to both builder and previewer. Override singletons with `.registerSingleton`. For flags chain `.constant(FeatureType.self, enabled: true)` before rendering. Supply `featureManager:` to the initializer when the preview needs a base manager. Previewer registers the resulting manager and handles readiness.

Finish with `.preview(screen: .shelf)` for a single screen, `.previewModule()` to exercise navigation or `.preview(modal: .delete, over: .shelf)` for an existing overlay. Check the rendered state uses the mock and build Debug and Release.

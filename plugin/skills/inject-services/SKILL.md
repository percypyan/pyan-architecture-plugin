---
name: inject-services
description: "Add or replace a service, share state across modules or fix dependency resolution in a PyanInject Container or PyanArchitecture builder."
---

# Inject services

Find the production composition root, consumer and preview or test setup. Use `import PyanInject` standalone or `import PyanArchitecture` in the app.

1. For a module-local catalog put the protocol and production implementation in `Services/Catalog/` next to the builder. Place a shared contract where both consumers can import it. Keep mocks in the test target or guard preview doubles with `#if DEBUG`.
2. On the main actor register the exact type the consumer resolves. Use `container.register(Catalog.self) { resolver in ProductionCatalog(client: <~resolver) }` for a fresh value each time. Use `registerSingleton` for shared state or identity. Register the client too. Keep factories light and free of resolution cycles.
3. Pass `catalog: <~container` to the presenter in the builder. For ambiguous inference use `container.resolve(Catalog.self)`. For a background caller, await resolution and ensure the result is Sendable.
4. Share the container when the child needs identical registrations. For child-only services that need isolation, create a separate container. There is no parent lookup. Forward the shared type explicitly with `Container().register(Catalog.self) { _ in parent.resolve(Catalog.self) }`. Identity still depends on the parent's lifetime.

For [preview](../preview-feature/SKILL.md) or test overrides use a fresh `Container(overridableDependencies: true)` and match the original registration kind. A singleton wins over a factory unless resolution specifies `allowSingleton: false`. Replacing a registration with overrides disabled traps. Apply replacements before constructing consumers because registrations do not invalidate SwiftUI views.

Build the consumer and exercise the real resolution path. Check shared state survives the intended module boundary and preview overrides stay isolated.

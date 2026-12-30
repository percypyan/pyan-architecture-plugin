---
name: manage-feature-flags
description: Add, configure, test or retire a feature flag or multivariant rollout with PyanFeatureSwitcher or PyanArchitecture.
---

# Manage feature flags

Locate the existing FeatureManager, switcher chain and startup task. Use `import PyanFeatureSwitcher` standalone or `import PyanArchitecture` in the app. Agree on the fallback state and rollout before wiring production.

## Register and consume

Define the feature beside its owner or in the project's shared flags directory. For a boolean flag this is a complete setup inside an async function with the type declared at file scope.

```swift
enum ReadingList: Feature {}

@MainActor
func readingListManager() async -> FeatureManager {
    let switcher = ConstantSwitcher().constant(ReadingList.self, enabled: true)
    let manager = FeatureManager(switcher: switcher).register(ReadingList.self)
    await manager.bootstrap()
    return manager
}
```

Extend the existing manager when present. Register every feature before calling `await manager.bootstrap()` exactly once per manager. Share that instance as a singleton and wait for `isReady` before evaluating `manager.isEnabled(ReadingList.self)`. Pass the manager to the consuming presenter.

For variants nest `enum State: String, FeatureState` inside the feature. Set an explicit static `default` when the fallback differs from the first case. Switch exhaustively on `manager.state(of: OnboardingFlow.self)`.

## Select the source

- Use `ConstantSwitcher` for fixed values. In `overrides.multiplex(base)` the receiver takes precedence.
- Use `FileSwitcher` for file configuration. Check loader, parser, filters and failure policy. Set an explicit error handler when recovery must be observable.
- Use `RandomSwitcher` for weighted rollout. A persisted bucket maps through shares in case order. Reordering cases changes assignments. Use persistent storage across launches and fresh `InMemorySwitcherStore` instances for isolated tests.

Exercise both boolean paths or each variant with fixed states. [Override previews](../preview-feature/SKILL.md) before rendering. To retire a flag, keep the selected behavior and remove consumers, registrations, switcher entries, preview overrides and obsolete test cases together.

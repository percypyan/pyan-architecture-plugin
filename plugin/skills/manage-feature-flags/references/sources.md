# Choose a state and switcher

For variants nest `enum State: String, FeatureState` inside the feature. Set an explicit static `default` when the fallback differs from the first case. Switch exhaustively on `manager.state(of: OnboardingFlow.self)`.

## Select the source

- Use `ConstantSwitcher` for fixed values. In `overrides.multiplex(base)` the receiver takes precedence.
- Use `FileSwitcher` for file configuration. Check loader, parser, filters and failure policy. Set an explicit error handler when recovery must be observable.
- Use `RandomSwitcher` for weighted rollout. A persisted bucket maps through shares in case order. Reordering cases changes assignments. Use persistent storage across launches and fresh `InMemorySwitcherStore` instances for isolated tests.

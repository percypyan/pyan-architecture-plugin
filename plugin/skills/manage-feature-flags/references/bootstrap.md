# Bootstrap a manager once

Use this fixed value for a deterministic example. Choose the production value from the rollout requirements. Register the returned manager as a singleton in the app container.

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

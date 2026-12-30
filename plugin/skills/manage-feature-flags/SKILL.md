---
name: manage-feature-flags
description: "Add, override, test or retire feature flags and experiment variants in projects using PyanFeatureSwitcher or PyanArchitecture."
---

# Manage feature flags

Locate the FeatureManager, switcher chain and startup task. Import PyanFeatureSwitcher standalone or PyanArchitecture in the app.

1. For a boolean flag define `enum ReadingList: Feature {}` beside its owner. Establish the fallback and configure the intended source. For variants, file configuration, precedence or weighted rollout [choose the state and switcher](references/sources.md).
2. Add `.register(ReadingList.self)` to the existing manager before its single `await manager.bootstrap()` call. If no manager exists, [set one up at startup](references/bootstrap.md).
3. Inject that same manager into the presenter. Wait for `isReady` before evaluating `manager.isEnabled(ReadingList.self)`. Early access and missing registration are programmer errors.
4. Exercise each path with fixed states. For [previews](../preview-feature/SKILL.md) apply overrides before rendering.

When retiring a flag, keep the selected behavior and remove consumers, registrations, switcher entries, preview overrides and obsolete tests together.

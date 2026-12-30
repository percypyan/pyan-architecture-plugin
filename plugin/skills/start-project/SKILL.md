---
name: start-project
description: "Start a SwiftUI app with PyanArchitecture or adopt it in an existing project. Set up targets, package dependencies and the first runnable feature."
---

# Start a Pyan app

Inspect the existing workspace, generator, targets, package pins and app entry point. Preserve the project's source of truth and existing `@main`.

1. If there is no app target, [create it from an empty directory](references/new-app.md). For an existing app, choose the first feature to integrate and preserve the rest of the navigation.
2. Check the target's dependencies. If PyanArchitecture is missing, add `https://github.com/percypyan/pyan-architecture.git` and link the `PyanArchitecture` product to the consuming target. For a new integration use up-to-next-minor from 0.6.0 (Swift tools 6.2, iOS 18 or macOS 15). Check compatibility before changing deployment targets or existing pins.
3. Import SwiftUI and PyanArchitecture. Version 0.6 re-exports PyanInject, PyanRouter, PyanLogging, PyanFeatureSwitcher and PyanMocking. Link test support only to test targets.
4. [Create the initial module](../create-module/SKILL.md) with one real screen. Store one stable container at the composition root. Mount the builder in `WindowGroup` for a new app or at the chosen integration point for an existing app.

Resolve packages, build the selected scheme for its actual destination, inspect warnings and launch to the first screen. [Run related tests](../test-feature/SKILL.md). Check Release compilation when including debug-only mocks or previews. Report the created paths, launch scheme and any unverified step.

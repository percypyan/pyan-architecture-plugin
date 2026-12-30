---
name: test-feature
description: "Test presenter actions and navigation in PyanArchitecture or PyanRouter, verify async callbacks with PyanTesting or configure UI test launches with PyanMocking."
---

# Test a Pyan feature

Choose the check that exercises the requested behavior.

- For presenter state or navigation [use a fresh mock router](references/presenter.md). For standalone PyanRouter link PyanRouterTestSupport and use `MockRouter<MyBuilder>()`.
- For log output [capture records without changing global logging](../configure-logging/SKILL.md).
- For UI or process tests [configure launch doubles](references/launch.md) before starting the app.
- For callbacks prefer awaiting a direct result. When a callback outlives the registration closure, link and import PyanTesting in the test target. Use `await confirmationWithTimeout(timeout: .milliseconds(100)) { confirm in … }` and call `confirm()` from the callback. Use `expectedCount: 0` only for a bounded absence check. It waits the entire interval.

Run the affected tests and inspect build warnings.

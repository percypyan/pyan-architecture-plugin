# Pyan skills

Install from this checkout's root. Both clients use the same local marketplace and skills. Keep the checkout available for updates.

## Codex

```sh
codex plugin marketplace add "$PWD"
codex plugin add pyan@pyan-architecture
```

Codex enables the plugin on installation. To keep it available only in selected projects, update the existing table in `$CODEX_HOME/config.toml` (by default `~/.codex/config.toml`) after installation.

```toml
[plugins."pyan@pyan-architecture"]
enabled = false
```

In each trusted project that opts in, set the following in `.codex/config.toml` at the repository root. Reuse an existing table if present.

```toml
[plugins."pyan@pyan-architecture"]
enabled = true
```

## Claude Code

```sh
claude plugin marketplace add "$PWD"
claude plugin install pyan@pyan-architecture
```

Open a new session in the consuming app. Try “Start a PyanArchitecture app called Library with a shelf screen” or “Add Settings as a child module presented from the shelf”. No project or file templates are required.

| Operation | Skill |
| --- | --- |
| Set up the app target and composition root | [start-project](../plugin/skills/start-project/SKILL.md) |
| Attach a feature to a parent or tab | [create-module](../plugin/skills/create-module/SKILL.md) |
| Add a screen and its presenter | [create-screen](../plugin/skills/create-screen/SKILL.md) |
| Register services and choose lifetimes | [inject-services](../plugin/skills/inject-services/SKILL.md) |
| Push, present or dismiss a destination | [wire-navigation](../plugin/skills/wire-navigation/SKILL.md) |
| Preview a feature with isolated data | [preview-feature](../plugin/skills/preview-feature/SKILL.md) |
| Roll out a flag or variant | [manage-feature-flags](../plugin/skills/manage-feature-flags/SKILL.md) |
| Configure logging and capture records | [configure-logging](../plugin/skills/configure-logging/SKILL.md) |
| Test presenters and supply launch doubles | [test-feature](../plugin/skills/test-feature/SKILL.md) |

## Compatibility

The examples use PyanArchitecture 0.6.0, PyanRouter 0.9.1, PyanInject 0.4.0, PyanFeatureSwitcher 0.4.2, PyanLogging 0.5.2 and pyan-testing 0.3.1. Check the client's resolved versions when adapting them. Keep new skills scoped to user operations and put shared examples behind relative links.

# personal-assistant-plugin

OpenHands plugin: مساعد شخصي يخطط ويفوض ولا ينفذ كود.

## Layout (satisfies all three detection paths)

| Path | Purpose |
|---|---|
| `.plugin/marketplace.json` | repo acts as a marketplace |
| `.plugin/plugin.json` | repo root is itself a plugin |
| `skills/planning/SKILL.md` | repo acts as a skills bundle |

## Use

- Skills and Plugins → add repository `maicklwael/personal-assistant-plugin`
- Or: `github:maicklwael/personal-assistant-plugin`
- Trigger: ask for a خطة, or run `/personal-assistant:plan`

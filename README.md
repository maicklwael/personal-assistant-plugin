# personal-assistant-plugin

OpenHands plugin: مساعد شخصي يخطط ويفوض ولا ينفذ كود.

## Layout — يلبي كل طرق الاكتشاف الثلاث

| Path | Purpose |
|---|---|
| `.plugin/marketplace.json` | المستودع كتالوج (marketplace) |
| `.plugin/plugin.json` | جذر المستودع نفسه plugin |
| `skills/planning/SKILL.md` | المستودع كحزمة مهارات |
| `plugins/personal-assistant/` | نسخة plugin كاملة يشير إليها الكتالوج |

## الاستخدام

- Skills and Plugins → add repository → `maicklwael/personal-assistant-plugin`
- أو: `github:maicklwael/personal-assistant-plugin`
- التفعيل: اطلب "خطة" أو اكتب `/personal-assistant:plan`

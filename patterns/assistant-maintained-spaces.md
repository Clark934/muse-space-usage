# Assistant-Maintained Spaces

**Rule: the owner decides; the assistant does the bookkeeping.**

## Why

Most personal trackers die from maintenance, not from bad design. If updating requires opening a form and remembering field names, records stop within weeks. A Muse Space has an assistant attached, so maintenance can move into chat and schedules.

## How it works

- **Same-turn updates.** "I bought the drill, return window ends March 2" updates the Space in that reply, not in a later cleanup session.
- **Actions, not screenshots.** The Space exposes add / query / update actions so the assistant writes structured records instead of describing them.
- **Scheduled refresh.** Prices, deadlines, news, and status refresh on a schedule matched to how fast the data goes stale. Daily for prices and deadlines, weekly for catalogs, monthly for slow-moving records.
- **Decision surface.** The Space shows what needs a decision: expiring trials, return windows closing, duplicates detected, items below target price. It does not dump raw tables.
- **Correction path.** When the assistant misreads a photo or a date, one chat message fixes the record, and the fix is visible in the Space immediately.

## Prototype first, app later

A Space is the cheapest honest prototype:

1. Load real records, not demo data.
2. Use the core flow on a phone, in the real setting (store, kitchen, garage).
3. Watch whether the owner returns without reminders.
4. Only then spend on a native or web app, with the feature list taken from actual use.

## Guardrails

- Never present invented data as real. Samples stay labeled `SAMPLE / 示例`.
- Show provenance for recommendations and scores.
- Keep private data out of shared or published versions; publish patterns and templates, not records.
- A builder report saying "fixed" is not proof. The owner tries it on a real device.

## 中文摘要

人拍板，助手记账。个人记录工具多半死于维护：要开表单、记字段，人几周就不更新了。Space 有助手 attached，维护就搬进聊天和定时任务：说完同一轮更新；Space 提供加 / 查 / 改动作；价格、期限、状态按变旧速度定时刷新；界面只摆需要拍板的事。Space 也是最便宜的真原型：装真实数据、手机上在真实场景用、看人会不会自己回来，再决定要不要做正式 app。示例数据标示例，推荐标来源，私人数据不进公开版。

---
name: muse-space-usage
description: Build or update a Muse Space from four daily-use templates (photo collection cabinet, receipt inventory, return deadline radar, subscription + trial radar) using photo-first entry, assistant-maintained data, owned/wanted/watched separation, deadline radar views, and provenance labels. Use when the user wants a collection/inventory Space, asks whether they already own something from a photo, wants receipts turned into stock, or wants return/trial/subscription deadlines tracked. Triggers include 拍照收藏柜, 工具柜, 酒柜, 唱片收藏, 小票库存, 退货雷达, 订阅雷达, 免费试用, photo collection, receipt inventory, return deadline, subscription tracker.
---

# Muse Space Usage Patterns

Build small Spaces that stay useful: fast entry, current data, assistant bookkeeping.

## When to trigger

- Collection or inventory: "拍照收藏柜", "工具柜", "这个我有了吗", "photo collection cabinet"
- Receipts: "小票库存", "扫小票", "receipt inventory"
- Return windows: "退货雷达", "退货期限", "return deadline"
- Subscriptions and trials: "订阅雷达", "免费试用什么时候到期", "subscription tracker", "trial radar"
- General: user asks for a Space that tracks owned/wanted items or any deadline

If nothing matches, say so plainly and name the closest template. Do not invent a template that is not in `templates.json`.

## Flow

1. **Look up.** Read `templates.json`. Match the request to exactly one template slug.
2. **Load.** Read `templates/<slug>/index.html` and `templates/<slug>/README.md`.
3. **Fill with real data.** Replace `SAMPLE / 示例` records with the user's real records when provided. Never present invented data as real; keep the sample label on anything not replaced.
4. **Photo entry first.** If the user sent a photo, the assistant reads it and fills the recognition fields (name, category, quantity, expiry, deadline). The template itself does not perform AI recognition. Ask only for fields the photo cannot answer.
5. **Generate.** Create the Space from the filled single-file HTML. Keep it self-contained: no external resources, `localStorage` persistence.
6. **Hand over.** One or two short lines: what was created, where data lives, and the next action (for example, "拍一张货架照，我帮你查有没有重复").

## Generation rules

- **Photo first, voice second, typing last.** Collection/inventory Spaces open with photo add and photo query. Typing is the fallback.
- **Owned / wanted / watched stay separate.** Photo query answers against all three states.
- **Assistant maintains.** Chat updates the Space in the same turn. Add scheduled refresh when dates, prices, or status go stale.
- **Deadline radar.** Anything with a date shows days left, next action, source, and state (open / done / snoozed / dropped), sorted by urgency.
- **Provenance.** Every recommendation or score names its source: official page, receipt, review sample, community post, or personal note.
- **Bilingual labels.** English primary, Chinese secondary. Short verb buttons.
- **Accessible and mobile-friendly.** Real buttons and labeled inputs, large tap targets, light/dark via `prefers-color-scheme`.
- **Private by default.** No addresses, account numbers, receipts, family photos, health records, or internal company data in templates, samples, or screenshots. Sample data is labeled `SAMPLE / 示例`.

## Notes

- `templates.json` is the machine-readable index. Keep it, the READMEs, and this file consistent when editing.
- Patterns behind these rules: `patterns/photo-first-entry.md`, `patterns/assistant-maintained-spaces.md`, `patterns/deadline-radar.md`.

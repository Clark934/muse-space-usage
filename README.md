# Muse Space Usage Patterns

**中文说明见 [README.zh-CN.md](README.zh-CN.md).**

Patterns and small templates for Muse Spaces that stay useful after the first demo.

This repository is not a large template gallery. It records a narrower lesson from daily use: a Space works when entry is fast, data stays current, and the assistant does the bookkeeping. Four working templates are included. Each is one self-contained HTML file with `localStorage` persistence and clearly labeled sample data.

## Core patterns

### 1. Photo first, voice second, typing last

For collection, inventory, and lookup Spaces, the first screen should accept a photo.

- **Photo add:** the assistant recognizes the item and prefills the record.
- **Photo query:** photograph an item or shelf and ask whether it is owned, wanted, duplicated, or worth buying.
- **Voice add:** useful when hands are busy.
- **Typing:** fallback, not the main path.

Good fits: tool cabinet, wine cellar, record collection, fridge inventory, grocery receipts. See [patterns/photo-first-entry.md](patterns/photo-first-entry.md).

### 2. Validate with real data before building an app

A Space is a cheap prototype. It earns a native or web app only after real records are loaded, the core flow works on a phone, the owner returns without being reminded, and the missing feature is clear from use rather than imagined.

### 3. The assistant maintains the Space

The best Spaces are not forms the owner must remember to update.

- Chat updates the Space in the same turn.
- Scheduled refreshes update prices, dates, news, or status.
- The Space exposes actions so the assistant can add, query, and correct records.
- The owner reviews decisions; the assistant does bookkeeping.

See [patterns/assistant-maintained-spaces.md](patterns/assistant-maintained-spaces.md).

### 4. Separate owned, wanted, and watched

Collection Spaces fail when everything is one list.

- **Owned:** already at home.
- **Wanted:** buy next.
- **Watched:** price, stock, return deadline, expiry, or renewal date.

A photo query should answer against all three states.

### 5. Deadlines need a radar, not a note

Return windows, trial expirations, subscription renewals, warranty dates, and filing dates belong in one radar view: days left, next action, source, and done / snoozed / dropped state. See [patterns/deadline-radar.md](patterns/deadline-radar.md).

### 6. Show provenance

Recommendations should say where they came from: official page, receipt, review sample, community post, or personal note. A score without a source is decoration.

## Templates

| Template | Main entry | What it does |
|---|---|---|
| [Photo Collection Cabinet](templates/photo-collection-cabinet/) | Photo add + photo query | Answers "do I already own this?" at the shelf; owned / wanted / watched |
| [Receipt Inventory](templates/receipt-inventory/) | Receipt photo | Turns receipts into stock, expiry, and spending records |
| [Return Deadline Radar](templates/return-deadline-radar/) | Order screenshot / email | Return windows sorted by days left |
| [Subscription + Trial Radar](templates/subscription-trial-radar/) | Screenshot / manual add | Renewals, free trials, cancel dates, yearly cost |

Machine-readable index: [templates.json](templates.json). Skill definition: [SKILL.md](SKILL.md).

## How to use a template

1. Open `templates/<slug>/index.html` in a browser, or ask Muse to create a Space from it.
2. Replace the `SAMPLE / 示例` records with real data. Delete samples you do not need.
3. Data stays in the browser or Space `localStorage`. Nothing is uploaded by these templates.

Photo fields store a small preview as a data URL only when the image is small enough. The templates do **not** perform AI recognition by themselves; in a Muse Space, the assistant reads the photo and fills the recognition fields.

## What not to publish

- Private addresses, account numbers, receipts, family photos, or health records.
- Internal company numbers or code.
- Scraped competitor images, text, ratings, or catalogs.
- Invented data that looks real. Label samples as samples.

## Repository layout

```text
README.md / README.zh-CN.md
SKILL.md                 trigger + flow + generation rules
templates.json           machine-readable template index
patterns/                three usage patterns
templates/<slug>/        index.html + README.md per template
LICENSE                  MIT
```

## License

MIT. See [LICENSE](LICENSE).

---

## 中文摘要

这不是又一个模板大全，而是日常使用里留下的几条规矩：拍照优先、说话其次、打字最后；先用真实数据验证，再决定要不要做成 app；Space 由助手维护，不靠人记得填表；已拥有、想要、盯梢分开；期限做成雷达，不写成备忘；推荐标来源。

四个模板都是单文件 HTML，数据存在浏览器 `localStorage`，示例数据标了 `SAMPLE / 示例`。完整中文版见 [README.zh-CN.md](README.zh-CN.md)。

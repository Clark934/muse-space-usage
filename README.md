# Muse Space Usage Patterns

**English** · [中文](README.zh-CN.md)

![Muse Space usage patterns](assets/hero.webp)

Patterns and small templates for Muse Spaces that stay useful after the first demo.

This is not a template gallery. It records what survived daily use: entry is fast, data stays current, and the assistant does the bookkeeping. Four working templates are included, each one self-contained HTML file with `localStorage` persistence and clearly labeled sample data, plus eight more usages that proved out in late December 2026.

<p align="center">
  <img src="assets/example-en.webp" width="340" alt="Example Space dashboard in English (illustration)">
</p>

<p align="center"><em>Illustration with generic sample data — not a screenshot of real records.</em></p>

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

## More usages (late December 2026)

Eight usages added after the first templates, each written up as problem / shape / rules in [patterns/more-usages.md](patterns/more-usages.md):

| Usage | One line |
|---|---|
| Outing guide | Research checklist turned into a shareable lunch guide: parking, ordering, route cards. Generalized as [Clark934/outing-guide](https://github.com/Clark934/outing-guide) |
| Content experiment tracker | Hypothesis loop for a content site: publish, measure, pre-registered thresholds, weekly review; never auto-publish |
| Free-perks center | Free APIs, credits, and trials graded by real value, deadlines watched, verify-first; the agent never claims or pays |
| Social-post archive | Every fed post saved with category, summary, credibility label, verdict, and action status |
| Team HQ | One dashboard for a multi-agent setup: status cards, daily digest, handoff desk |
| Recipe box | Import from video, link, photo, or a countertop ingredient shot; ingredients link to the shopping list |
| Slow-moving trackers | Priority-date chart, fridge inventory, wine shelf advice — refreshed on each domain's real cadence |
| Self-monitoring | Usage/billing dashboard from percentages only, plus an AI-degradation risk monitor |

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
2. Replace the labeled sample records with real data. Delete samples you do not need.
3. Data stays in the browser or Space `localStorage`. Nothing is uploaded by these templates.

Photo fields store a small preview as a data URL only when the image is small enough. The templates do **not** perform AI recognition by themselves; in a Muse Space, the assistant reads the photo and fills the recognition fields.

## What not to publish

- Private addresses, account numbers, receipts, family photos, or health records.
- Internal company numbers or code.
- Scraped competitor images, text, ratings, or catalogs.
- Invented data that looks real. Label samples as samples.

## Repository layout

```text
README.md / README.zh-CN.md   English primary, Chinese secondary
SKILL.md                      trigger + flow + generation rules
templates.json                machine-readable template index
assets/                       hero + example illustrations
patterns/                     usage patterns (EN + zh-CN)
templates/<slug>/             index.html + README.md per template
LICENSE                       MIT
```

## License

MIT. See [LICENSE](LICENSE).

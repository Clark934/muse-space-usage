# Photo-First Entry

**Rule: photo first, voice second, typing last.**

## Why

Collection, inventory, and lookup tasks happen standing in front of a shelf, fridge, toolbox, or receipt. Typing a full record there is slow enough that people stop updating the Space, and stale data kills it. A photo is one tap and carries name, model, quantity, and condition in one shot.

## The two photo actions

### Photo add

1. User photographs the item or receipt.
2. The assistant reads the photo and prefills name, category, model, quantity, expiry, or deadline.
3. The user confirms or corrects. Ask only for fields the photo cannot answer.
4. The record is saved with the photo (small preview) and its source labeled.

### Photo query

1. User photographs an item or a whole shelf in a store.
2. The assistant matches it against three states: **owned**, **wanted**, **watched**.
3. The answer is a decision, not a list: "You already own this", "This is on your wanted list", "Watched: target price is lower", or "Not recorded".

## Voice second

Voice add covers hands-busy moments: cooking, carrying boxes, driving home. The assistant parses item, quantity, and state from speech and confirms in one line.

## Typing last

Forms remain for correction and bulk edits. If typing is the only way in, the Space will go stale.

## Design checklist

- First screen has two large actions: **Add by photo** and **Check by photo**.
- Recognition fields are filled by the assistant; the template itself does not claim AI recognition.
- Store only a small photo preview (data URL) when the image is small; otherwise keep the record without the image rather than bloating local storage.
- Every record keeps provenance: photo, receipt, official page, or manual note.
- Owned / wanted / watched are separate filters, never one mixed list.

## 中文摘要

拍照优先、说话其次、打字最后。收藏和库存类 Space 用在货架、冰箱、工具箱、小票前面，打字太慢，人就不更新了，数据一旧 Space 就死了。两个动作：拍照添加（助手识别预填，人只确认）和拍照查询（对已拥有 / 想要 / 盯梢三种状态直接给结论）。说话管手忙的时候，表单只做修正。识别由助手完成，模板本身不宣称有 AI 识别；照片只存小预览；每条记录标来源。

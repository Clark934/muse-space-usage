# Muse Space 用法与模板

[English](README.md) · **中文**

![Muse Space 用法](assets/hero.webp)

让 Muse Space 过了第一次演示还能一直有用的用法，和四个能直接用的小模板。

这不是模板大全。记的是日常使用里活下来的东西：入口要快，数据要新，记账的活让助手干。四个模板都是单文件 HTML，数据存在浏览器 `localStorage`，示例数据有明确标注；另外加了 2026 年 12 月下旬跑通的八种新用法。

<p align="center">
  <img src="assets/example-zh.webp" width="340" alt="中文版 Space 看板示例（示意图）">
</p>

<p align="center"><em>示意图，图中为通用示例数据，不是真实记录截图。</em></p>

## 核心用法

### 1. 拍照优先，说话其次，打字最后

收藏、库存、查询类 Space，第一屏就该能拍照。

- **拍照添加**：助手识别物品，预填记录。
- **拍照查询**：拍一件东西或一层货架，问是不是已经有了、想不想要、会不会重复买。
- **说话添加**：手忙时用。
- **打字**：兜底，不是主路。

适合：工具柜、酒柜、唱片收藏、冰箱库存、买菜小票。见 [patterns/photo-first-entry.md](patterns/photo-first-entry.md)。

### 2. 先用真实数据验证，再做 app

Space 是便宜的原型。真实记录装进去了、手机上核心流程跑通了、人不用提醒会自己回来用、缺什么功能是从使用里看出来的，这时才值得做成正式 app。

### 3. Space 由助手维护

好用的 Space 不是让人记得填的表。

- 聊天里说完，同一轮就更新 Space。
- 定时刷新价格、日期、新闻、状态。
- Space 提供动作，助手能加、查、改记录。
- 人只拍板，助手记账。

见 [patterns/assistant-maintained-spaces.md](patterns/assistant-maintained-spaces.md)。

### 4. 已拥有、想要、盯梢分开

收藏类 Space 最怕全挤在一个列表里。

- **已拥有**：家里已经有了。
- **想要**：下次买。
- **盯梢**：盯价格、库存、退货期限、到期日、续费日。

拍照查询要同时对这三种状态给答案。

### 5. 期限做成雷达，不写成备忘

退货窗口、试用到期、订阅续费、保修日期、申报期限，放进一个雷达视图：还剩几天、下一步做什么、来源是什么、状态是完成 / 推迟 / 放弃。见 [patterns/deadline-radar.md](patterns/deadline-radar.md)。

### 6. 标来源

推荐要说清来源：官网、小票、评价样本、社区帖子，还是个人笔记。没来源的分数只是装饰。

## 更多用法（2026 年 12 月下旬）

头四个模板之后加的八种用法，每种按问题 / 形态 / 规矩写在 [patterns/more-usages.zh-CN.md](patterns/more-usages.zh-CN.md)：

| 用法 | 一句话 |
|---|---|
| 出行指南 | 研究清单做成能分享的聚餐指南：停车、点单、路线卡。已抽成 [Clark934/outing-guide](https://github.com/Clark934/outing-guide) |
| 内容实验账本 | 内容站的假设循环：发布、测量、预先写好的过线标准、每周复盘；绝不自动发布 |
| 免费福利中心 | 免费 API、额度、试用按实际价值分级，盯期限，先核实；助手不替人领取或付款 |
| 社交帖收藏库 | 每篇投喂的帖子存分类、摘要、可信度、判断和处理状态 |
| 团队总部 | 多 agent 一个看板：状态卡、每日摘要、交接台 |
| 菜谱盒 | 视频、链接、照片、食材合照都能导入；食材连购物清单 |
| 慢变量追踪 | 排期表、冰箱库存、酒柜货架参谋——按各领域真实节奏刷新 |
| 自我监测 | 只用百分比的用量账单看板，加 AI 降智风险监测 |

## 模板

| 模板 | 主入口 | 做什么 |
|---|---|---|
| [拍照收藏柜](templates/photo-collection-cabinet/) | 拍照添加 + 拍照查询 | 在货架前回答「这个我有了吗」；已拥有 / 想要 / 盯梢 |
| [小票库存](templates/receipt-inventory/) | 小票照片 | 把小票变成库存、到期日和花费记录 |
| [退货期限雷达](templates/return-deadline-radar/) | 订单截图 / 邮件 | 退货窗口按剩余天数排 |
| [订阅与试用雷达](templates/subscription-trial-radar/) | 截图 / 手动添加 | 续费、免费试用、取消日期、年花费 |

机器可读索引：[templates.json](templates.json)。技能定义：[SKILL.md](SKILL.md)。

## 怎么用

1. 浏览器打开 `templates/<slug>/index.html`，或让 Muse 按它建 Space。
2. 把标注的示例记录换成真实数据，不需要的删掉。
3. 数据只存在浏览器或 Space 的 `localStorage`，模板不上传任何东西。

照片字段只在图片够小时存一张小预览。模板本身**不做** AI 识别；在 Muse Space 里，由助手看照片填识别字段。

## 不要公开的东西

- 家庭住址、账号、小票、家人照片、健康记录。
- 公司内部数字或代码。
- 扒来的竞品图片、文案、评分、目录。
- 编出来却像真的数据。示例就标示例。

## 仓库结构

```text
README.md / README.zh-CN.md   英文为主，中文为辅
SKILL.md                      触发 + 流程 + 生成规矩
templates.json                机器可读模板索引
assets/                       头图 + 示例示意图
patterns/                     用法模式（英文 + 中文）
templates/<slug>/             每模板 index.html + README.md
LICENSE                       MIT
```

## 许可证

MIT，见 [LICENSE](LICENSE)。

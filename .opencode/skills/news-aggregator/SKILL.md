---
name: news-aggregator
description: 严格按照 Horizon Summary 风格生成科技/AI新闻日报，纯 Markdown 格式输出——今日概览引用块开头、ol列表目录带emoji评分（评分加粗+背景色）、目录使用 Obsidian 内部链接 [[文件名#标题]] 实现跳转、正文无需锚点、段落式摘要、背景/标签简化、折叠参考链接。用于今日新闻、科技早报、AI日报、多源聚合等场景。
---

# 🗞️ News Aggregator（Horizon Summary 风格）
> 高信息密度｜固定结构｜可跳转目录｜纯 Markdown 输出

## 输出方式
- 生成完成后，将完整 Markdown 内容输出到终端
- 用户可自行复制保存到本地文件

## 触发场景
- 今天的新闻、今日热点
- 科技早报、AI日报、财经早报
- 帮我跑一份早报
- 生成 Horizon 日报
- 多源聚合新闻

## 新闻数量要求（必须严格执行）
- 每日新闻条数必须在 **20-30 条** 之间
- 不能低于 20 条，也不能超过 30 条
- 如果当日重大新闻较多，优先保证覆盖度，可接近 30 条上限
- 如果当日新闻较少，仍需凑齐至少 20 条，可从科技、AI、硬件、互联网、自动驾驶、机器人、量子计算、开源、投融资、政策法规等细分领域补充

## 信息源
Hacker News、GitHub Trending、36Kr、腾讯科技、华尔街见闻、Telegram科技频道、Reddit、机器之心、量子位、极客公园、TechCrunch、The Verge、Ars Technica、VentureBeat、InfoQ、开源中国、虎嗅、钛媒体

## 强制输出结构（必须严格执行）

### 1. 今日情报概览（Header）
```markdown
### 📊 今日情报概览 (Index)
> 今日核心简述：一句话总结今日主题
1. 🔥 [[#小米MiMo-V2.5系列发布]] <span style="font-weight: bold; background-color: #f0f0f0; padding: 2px 4px; border-radius: 4px;">9.0</span>
2. ⭐ [[#另一标题]] <span style="font-weight: bold; background-color: #f0f0f0; padding: 2px 4px; border-radius: 4px;">8.0</span>
3. 📌 [[#又一标题]] <span style="font-weight: bold; background-color: #f0f0f0; padding: 2px 4px; border-radius: 4px;">7.5</span>

### 小米MiMo-V2.5系列发布
🔗 [阅读原文](https://news.qq.com/rain/a/20260423A034P400) <span style="font-weight: bold; background-color: #f0f0f0; padding: 2px 4px; border-radius: 4px;">9.0</span>

正文摘要段落——流畅叙述，包含"现状/价值/关键细节"三个信息维度

**来源** · 来源 · Apr XX, HH:MM

**背景说明**：背景说明段落

**社区讨论**：社区讨论段落，概括Hacker News、Reddit或Twitter等平台对该话题的主要态度、热门评论或幽默玩梗（如有来源则简述，若无明显社区反响可简略带过或省略）

> **参考链接**
> - [标题](URL)

**标签：** #Tag1 #Tag2 #Tag3

---
```

### ⚠️ Obsidian 跳转规则（必须严格执行）
- **核心原理**：Obsidian 按 heading 行的原始文字生成锚点，任何 Markdown 链接 `[text](url)`、HTML `<span>`、`{#...}` 都会污染锚点。heading 行必须只有 `### 纯标题文字`（不带 emoji，不带链接，不带 HTML）
- **目录链接格式**：`N. emoji [[#纯标题文字]] <span>评分</span>`
  - emoji 在链接外做评分等级标识，链接内只写纯标题文字
  - ✅ 正确：`1. 🔥 [[#小米MiMo-V2.5系列发布]] <span>9.0</span>` → 渲染为 `1. 🔥 小米MiMo-V2.5系列发布 9.0`
  - ❌ 错误：`1. 🔥 [[#🔥 小米MiMo-V2.5系列发布]]` → 渲染为 `1. 🔥 🔥 小米MiMo-V2.5系列发布`（emoji 重复）
- **正文标题格式**：
  - heading 行：`### 纯标题文字`（不带 emoji、不带链接、不带 HTML，确保锚点干净）
  - 下一行：`🔗 [阅读原文](首条参考链接URL) <span>评分</span>`
  - ✅ 正确：
    ```
    ### 小米MiMo-V2.5系列发布
    🔗 [阅读原文](https://url) <span>9.0</span>
    ```
  - ❌ 错误：`### 🔥 小米MiMo-V2.5系列发布`（emoji 污染锚点）
  - ❌ 错误：`### [小米MiMo-V2.5系列发布](URL)`（链接语法污染锚点）
  - ❌ 错误：`### 小米MiMo-V2.5系列发布 <span>9.0</span>`（HTML 污染锚点）
- **禁止在 heading 行使用**：emoji、`[text](url)` Markdown 链接、`<span>` HTML 标签、`{#...}` 锚点语法

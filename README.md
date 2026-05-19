# 🗞️ opencode-news-aggregator

Horizon Summary 风格科技/AI新闻日报生成器 —— 适用于 Claude Code / opencode / Copilot CLI 等 AI 编程助手的 skill 插件。

## 效果预览

### 目录索引

![目录索引](assets/screenshots/index.png)

### 正文详情

![正文详情](assets/screenshots/article.png)

## 功能

- 每日 20-30 条科技/AI 新闻聚合，高信息密度
- 固定结构：今日概览 → 目录（带评分） → 正文（段落摘要）
- Obsidian 内部链接支持，可实现目录跳转
- 多源覆盖：Hacker News, GitHub Trending, 36Kr, 腾讯科技, 华尔街见闻 等 20+ 来源

## 前置要求

- 一个支持 web search 能力的 AI 编程助手（Claude Code / opencode / Copilot CLI 等均可）
- 如需 Obsidian 内部链接跳转生效，将输出内容粘贴到 Obsidian 中使用

## 安装

### Claude Code

将 `.opencode/skills/news-aggregator/SKILL.md` 复制到你的项目 `.opencode/skills/` 目录或全局技能目录。

### opencode

```bash
# 克隆到全局技能目录
git clone https://github.com/YOUR_USERNAME/opencode-news-aggregator.git
cp -r opencode-news-aggregator/.opencode/skills/news-aggregator ~/.config/opencode/skills/
```

或复制到项目下的 `.opencode/skills/` 目录。

### Copilot CLI / 其他

参考对应平台的 skill 安装文档，将 SKILL.md 放置到技能加载路径即可。

## 使用

在 AI 助手中输入以下任意触发短语：

- "今天的新闻"
- "生成一份 AI 日报"
- "跑一份科技早报"
- "Horizon 日报"
- "帮我跑一份早报"

Skill 会自动抓取并生成 Markdown 格式的新闻日报，直接输出到终端。

## 自定义

编辑 `SKILL.md` 中的 `信息源` 部分来调整新闻来源范围。

## 致谢

输出格式设计受 [Horizon](https://github.com/Thysrael/Horizon) 启发，一个优秀的 AI 驱动的开源新闻聚合系统。

## 许可证

MIT

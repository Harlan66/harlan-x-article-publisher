<div align="center">

# harlan-x-article-publisher

**把 Markdown 文章整理到 X Articles 草稿编辑器，并保留富文本格式。**

[English](README.en.md) | **简体中文**

[![GitHub stars](https://img.shields.io/github/stars/Harlan66/harlan-x-article-publisher?style=for-the-badge&logo=github)](https://github.com/Harlan66/harlan-x-article-publisher/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/Harlan66/harlan-x-article-publisher?style=for-the-badge&logo=github)](https://github.com/Harlan66/harlan-x-article-publisher/forks)
[![GitHub issues](https://img.shields.io/github/issues/Harlan66/harlan-x-article-publisher?style=for-the-badge&logo=github)](https://github.com/Harlan66/harlan-x-article-publisher/issues)
[![Last commit](https://img.shields.io/github/last-commit/Harlan66/harlan-x-article-publisher?style=for-the-badge)](https://github.com/Harlan66/harlan-x-article-publisher/commits/main)
[![License](https://img.shields.io/github/license/Harlan66/harlan-x-article-publisher?style=for-the-badge)](LICENSE)

[快速开始](#快速开始) · [适合什么时候用](#适合什么时候用) · [使用前准备](#使用前准备) · [你会得到什么](#你会得到什么) · [Star 支持](#star-支持)

</div>

![harlan-x-article-publisher 中文配图](assets/x-article-publisher-card-zh.png)

`harlan-x-article-publisher` 是一个用于 X Articles 草稿编辑器的发布准备 Skill。它会帮助 AI Agent 解析 Markdown，保留标题、列表、加粗、链接等富文本格式，并处理封面图、正文图片、表格和分割线。

这个 Skill 关注的是整理和保存草稿，不负责自动公开发布。最终发布动作应该由使用者自己确认。

## 快速开始

如果你的工具支持 `skills add`，可以直接安装：

```bash
npx skills add Harlan66/harlan-x-article-publisher
```

也可以手动安装：

```bash
git clone https://github.com/Harlan66/harlan-x-article-publisher.git
cp -R harlan-x-article-publisher ~/.codex/skills/harlan-x-article-publisher
```

安装后，提供 Markdown 文件路径或文章内容：

```text
请使用 harlan-x-article-publisher，把这篇 Markdown 文章整理到 X Articles 草稿里。
```

## 适合什么时候用

- 需要把 Markdown 文章发布到 X Articles 草稿。
- 文章包含标题、封面图、正文图片或分割线。
- 需要把表格或 Mermaid 图转成图片后插入。
- 需要保留标题、列表、加粗、链接等富文本格式。

## 使用前准备

- 你需要能访问 X Articles 编辑器。
- 你需要已登录可使用 X Articles 的账号。
- 本地需要 Python。
- 如果文章里有表格或图表，可能需要额外图片处理依赖。

## 你会得到什么

- 从 Markdown 提取出的文章标题、封面图和正文图片。
- 可粘贴到 X Articles 的富文本内容。
- 表格或图表转图片的辅助流程。
- 保存为草稿前的检查步骤。

## 使用示例

```text
请解析这篇 Markdown，保留富文本格式，并整理到 X Articles 草稿编辑器。
```

```text
请把文章里的表格转成图片，再插入到正确位置。
```

## 安全边界

这个 Skill 只负责整理并保存草稿，不应自动点击公开发布。最终发布动作应由使用者自己确认。

## 仓库内容

```text
harlan-x-article-publisher/
├── README.md
├── README.en.md
├── SKILL.md
├── agents/
├── scripts/
└── assets/
```

- `SKILL.md`：发布流程和编辑器操作规则。
- `scripts/parse_markdown.py`：解析 Markdown。
- `scripts/copy_to_clipboard.py`：复制富文本或图片到剪贴板。
- `scripts/table_to_image.py`：把表格转为图片。
- `agents/openai.yaml`：展示信息。
- `assets/`：README 配图。

## 和 harlan-skills 的关系

这个仓库是独立 Skill 仓库。更多 Harlan Skills 可以从索引仓库查看：

[Harlan66/harlan-skills](https://github.com/Harlan66/harlan-skills)

## Star 支持

如果这个 Skill 帮你更顺畅地整理 X Articles 草稿，欢迎给这个仓库点一个 Star。

## 许可证

MIT License。

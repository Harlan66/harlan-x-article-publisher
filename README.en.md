<div align="center">

# harlan-x-article-publisher

**Prepare Markdown articles for the X Articles draft editor while preserving rich text formatting.**

**English** | [简体中文](README.md)

[![GitHub stars](https://img.shields.io/github/stars/Harlan66/harlan-x-article-publisher?style=for-the-badge&logo=github)](https://github.com/Harlan66/harlan-x-article-publisher/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/Harlan66/harlan-x-article-publisher?style=for-the-badge&logo=github)](https://github.com/Harlan66/harlan-x-article-publisher/forks)
[![GitHub issues](https://img.shields.io/github/issues/Harlan66/harlan-x-article-publisher?style=for-the-badge&logo=github)](https://github.com/Harlan66/harlan-x-article-publisher/issues)
[![Last commit](https://img.shields.io/github/last-commit/Harlan66/harlan-x-article-publisher?style=for-the-badge)](https://github.com/Harlan66/harlan-x-article-publisher/commits/main)
[![License](https://img.shields.io/github/license/Harlan66/harlan-x-article-publisher?style=for-the-badge)](LICENSE)

[Quickstart](#quickstart) · [When to Use](#when-to-use) · [Before You Use It](#before-you-use-it) · [What You Get](#what-you-get) · [Star](#star)

</div>

![harlan-x-article-publisher illustration](assets/x-article-publisher-card-en.png)

`harlan-x-article-publisher` is a Skill for preparing Markdown articles for the X Articles draft editor. It helps an AI agent parse Markdown, preserve rich text formatting, and handle cover images, inline images, tables, and dividers.

This Skill focuses on preparing and saving drafts. It should not automatically publish publicly. The final publish action should be confirmed by the user.

## Quickstart

If your tool supports `skills add`, install it directly:

```bash
npx skills add Harlan66/harlan-x-article-publisher
```

You can also install it manually:

```bash
git clone https://github.com/Harlan66/harlan-x-article-publisher.git
cp -R harlan-x-article-publisher ~/.codex/skills/harlan-x-article-publisher
```

After installation, provide a Markdown file path or article content:

```text
Use harlan-x-article-publisher to prepare this Markdown article in the X Articles draft editor.
```

## When to Use

- You need to prepare a Markdown article for an X Articles draft.
- The article includes a title, cover image, inline images, or dividers.
- Tables or Mermaid diagrams need to be converted to images before insertion.
- Rich text formatting such as headings, lists, bold text, and links should be preserved.

## Before You Use It

- You need access to the X Articles editor.
- You need to be logged into an account that can use X Articles.
- Python is required locally.
- Articles with tables or charts may need additional image-processing dependencies.

## What You Get

- Extracted title, cover image, and inline image information from Markdown.
- Rich text content ready for X Articles.
- Helper flow for converting tables or diagrams into images.
- Draft-saving checks before publication.

## Example Prompts

```text
Parse this Markdown article, preserve rich text formatting, and prepare it in the X Articles draft editor.
```

```text
Convert the tables in this article into images and insert them in the right positions.
```

## Safety Boundary

This Skill prepares and saves drafts only. It should not automatically click public publish. The user should confirm the final publish action.

## Repository Contents

```text
harlan-x-article-publisher/
├── README.md
├── README.en.md
├── SKILL.md
├── agents/
├── scripts/
└── assets/
```

- `SKILL.md`: publishing flow and editor operation rules.
- `scripts/parse_markdown.py`: parses Markdown.
- `scripts/copy_to_clipboard.py`: copies rich text or images to the clipboard.
- `scripts/table_to_image.py`: converts tables to images.
- `agents/openai.yaml`: display metadata.
- `assets/`: README illustrations.

## Relationship to harlan-skills

This is a standalone Skill repository. More Harlan Skills are indexed here:

[Harlan66/harlan-skills](https://github.com/Harlan66/harlan-skills)

## Star

If this Skill helps you prepare X Articles drafts more smoothly, please consider giving the repository a Star.

## License

MIT License.

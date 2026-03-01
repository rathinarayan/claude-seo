# claude-seo

A Claude Code skill that operates as a full SEO strategy OS. Use it for keyword research, content strategy, Google rankings, search intent analysis, content briefs, and Google Ads keyword lists.

## What it does

Invoke this skill whenever SEO work is required for a client. It covers:

- **Keyword research** — seed keywords, long-tail expansion, search intent classification
- **Content strategy** — topical authority mapping, content gap analysis, pillar and cluster structure
- **Content briefs** — structured briefs with target keywords, headings, word count, intent guidance
- **Google Ads** — match types, negative keyword lists, keyword grouping
- **SEO reporting** — structured report templates for client-facing deliverables

## Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/rathinarayan/claude-seo.git
   ```

2. Copy the skill folder into your Claude Code skills directory:
   ```bash
   cp -r claude-seo/skill ~/.claude/skills/seo
   ```

3. Restart Claude Code. The skill loads automatically.

## How to invoke

Type `/seo` in any Claude Code session, or mention SEO, keyword research, Google rankings, or content strategy:

> "Build a keyword list for a Melbourne-based plumbing business."

> "Create a content brief for the keyword 'voice AI for small business'."

> "What negative keywords should we exclude for this Google Ads campaign?"

## Folder structure

```
skill/
  SKILL.md
  CHANGELOG.md
  references/
    keyword-research-framework.md   ← Keyword research methodology
    content-seo-framework.md        ← Content strategy and topical authority
    seo-client-brief-template.md    ← Client brief template
    seo-reporting-template.md       ← Reporting structure for client deliverables
```

## Requirements

- Claude Code (latest)

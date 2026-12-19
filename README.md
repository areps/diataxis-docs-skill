# diataxis-docs — a Claude skill for the Diátaxis documentation framework

A [Claude Agent Skill](https://docs.claude.com) that teaches Claude to write, classify, review and restructure technical documentation using [Diátaxis](https://diataxis.fr) — the four-type framework of **tutorials, how-to guides, reference and explanation**.

## What it does

- **Classify** any doc or snippet with the Diátaxis compass (action/cognition × acquisition/application) and flag passages that belong elsewhere.
- **Audit** a doc set: mismatched types, tutorial/how-to collapse, reference that doesn't mirror the product, weak titles, missing needs — output as small, shippable fixes.
- **Write** new tutorials, how-to guides, reference and explanation pages with per-type principles, language patterns and templates.
- **Restructure** docs iteratively, the Diátaxis way (no empty four-section scaffolding).

## Layout

```
diataxis-docs/
├── SKILL.md                     # core method, compass, procedures, self-checks
└── references/
    ├── tutorials.md
    ├── how-to-guides.md
    ├── reference.md
    ├── explanation.md
    └── theory-map-quality.md    # foundations, map, key distinctions, quality
```

## Install

- **Claude.ai / desktop:** zip the `diataxis-docs/` folder and upload it under Settings → Capabilities → Skills (where your plan/org allows).
- **Claude Code:** copy `diataxis-docs/` into `~/.claude/skills/` (personal) or `.claude/skills/` (project).

## Attribution and license

Diátaxis is the work of **Daniele Procida** — https://diataxis.fr (source: https://github.com/evildmp/diataxis-documentation-framework), licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

This skill is an adaptation: the framework's content was restated and reorganised into instructions, procedures and templates for Claude. It is not affiliated with or endorsed by the Diátaxis author. As required by ShareAlike, this repository is released under **CC BY-SA 4.0** (see `LICENSE`).

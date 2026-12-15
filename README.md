# house-ui

A Claude Code skill with the UI rules for **The House**, a pet grooming and boarding site built with ASP.NET MVC Razor views and one hand-written stylesheet.

| File | What it holds |
|---|---|
| `SKILL.md` | Design tokens (colours, notification colours, type, shape, spacing by relatedness), page skeleton, core rules, AI design defaults to avoid, review format, checklist |
| `references/components.md` | Behaviour attributes, component states, recipes, forms, images, numbers, copy |
| `references/hci.md` | Nielsen's heuristics, Fitts / Hick / Miller / proximity, accessibility (WCAG 2.2 AA), responsive layout, motion |
| `references/self-check.md` | Secondary AI self-check built from Vercel web-design-guidelines, ui-ux-pro-max and Addy Osmani's frontend-ui-engineering; the house rules win on conflicts |

## Install

Copy this folder into a project's `.claude/skills/house-ui/` (or `~/.claude/skills/house-ui/` for all projects). Claude Code loads it when you work on the site's UI, or when you ask for it with `/house-ui`.

```powershell
git clone https://github.com/qiaoying0115/House-UI.git .claude/skills/house-ui
```

The rules name files in the project (`Demo/wwwroot/css/app.css`, `Demo/Views/...`), so the skill is written for that codebase; the HCI and self-check references work for any web UI.

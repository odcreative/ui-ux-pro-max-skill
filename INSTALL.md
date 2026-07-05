# Install on another machine (Claude Code)

This repo is a Claude Code **plugin marketplace** containing the `ui-ux-pro-max`
skill (customized: adds `reference`, `hero-header`, and `footer` reference-library
domains with client screenshots under `src/ui-ux-pro-max/data/`).

## Quick install

```bash
# 1. Clone anywhere
git clone https://github.com/odcreative/ui-ux-pro-max-skill.git
cd ui-ux-pro-max-skill

# 2. Register it as a local marketplace in Claude Code
#    (inside a Claude Code session)
/plugin marketplace add ./            # or: /plugin marketplace add /abs/path/to/ui-ux-pro-max-skill
/plugin install ui-ux-pro-max@ui-ux-pro-max-skill
```

Then use it: `/ui-ux-pro-max` or just ask Claude to design/build/review UI.

## What's inside

| Path | Purpose |
|------|---------|
| `.claude-plugin/marketplace.json`, `plugin.json` | Plugin/marketplace manifests |
| `.claude/skills/ui-ux-pro-max/SKILL.md` | Main skill definition |
| `.claude/skills/*` | Extra bundled skills (design, brand, slides, etc.) |
| `src/ui-ux-pro-max/data/` | CSV knowledge bases + reference screenshot libraries |
| `src/ui-ux-pro-max/scripts/` | Search/sync helpers |
| `cli/` | `uipro-cli` — optional installer for other editors (Cursor, Windsurf, ...) |

## Custom domains (added on top of upstream)

- `reference` — 60+ curated production sites (desktop + mobile screenshots + tokens)
- `hero-header` — hero+header captures + `SLIDER-FEATURES.md`
- `footer` — footer captures + `FOOTER-FEATURES.md`

Search them via the skill's data scripts, e.g. `--domain reference`,
`--domain hero-header`, `--domain footer`.

## Update from this repo later

```bash
git pull
/plugin marketplace update ui-ux-pro-max-skill
```

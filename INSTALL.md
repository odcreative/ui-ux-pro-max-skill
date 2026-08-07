# Install on another machine (Claude Code)

This repo is a Claude Code **plugin marketplace** containing the `ui-ux-pro-max`
skill, customized on top of upstream with four extra search domains
(`reference`, `hero-header`, `footer`, `local-fonts`) and their screenshot
libraries under `src/ui-ux-pro-max/data/`.

## Quick install

```bash
# 1. Clone anywhere
git clone https://github.com/odcreative/ui-ux-pro-max-skill.git
cd ui-ux-pro-max-skill
```

```bash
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
| `src/ui-ux-pro-max/scripts/` | Search helpers (`search.py`, `core.py`, `design_system.py`) |
| `src/ui-ux-pro-max/templates/` | Per-platform install templates (18 editors) |
| `cli/` | `uipro-cli` — optional installer for other editors (Cursor, Windsurf, ...) |

`cli/assets/{data,scripts,templates}` is a byte-for-byte mirror of
`src/ui-ux-pro-max/{data,scripts,templates}`, so the CLI install path ships the
same library as the Claude Code plugin path.

## Custom domains (added on top of upstream)

| Domain | Contents | Search example |
|--------|----------|----------------|
| `reference` | 55 curated production sites, full-page desktop + mobile JPG each (110 shots) + extracted tokens | `--domain reference "industrial manufacturer corporate hero"` |
| `hero-header` | 24 hero+header captures (48 shots) + `SLIDER-FEATURES.md` | `--domain hero-header "transparent header fullscreen swiper hero"` |
| `footer` | 24 footer captures (48 shots) + `FOOTER-FEATURES.md` | `--domain footer "newsletter footer columns back to top"` |
| `local-fonts` | 102 non-Google typefaces (macOS system, foundry, free/self-host) | `--domain local-fonts "luxury high-contrast serif editorial"` |

```bash
python3 src/ui-ux-pro-max/scripts/search.py "<query>" --domain reference -n 3
```

Each `reference` / `hero-header` / `footer` hit prints a `Screenshot:` path —
**Read** that JPG before designing, so the model sees the real example.

## Data inventory (CSV rows)

| File | Rows | File | Rows |
|------|------|------|------|
| `design.csv` | 1774 | `google-fonts.csv` | 1923 |
| `draft.csv` | 1777 | `local-fonts.csv` | 102 |
| `products.csv` | 161 | `ui-reasoning.csv` | 161 |
| `colors.csv` | 160 | `ux-guidelines.csv` | 98 |
| `icons.csv` | 104 | `styles.csv` | 84 |
| `typography.csv` | 73 | `reference.csv` | 55 |
| `react-performance.csv` | 44 | `landing.csv` | 34 |
| `app-interface.csv` | 29 | `charts.csv` | 25 |
| `hero-header.csv` | 24 | `footer.csv` | 24 |

Plus 16 stack files under `data/stacks/`: angular, astro, flutter, html-tailwind,
jetpack-compose, laravel, nextjs, nuxt-ui, nuxtjs, react, react-native, shadcn,
svelte, swiftui, threejs, vue.

## Verify an install

```bash
python3 src/ui-ux-pro-max/scripts/search.py "corporate industrial hero" --domain reference -n 2
```

Non-empty results plus a resolvable `Screenshot:` path under
`src/ui-ux-pro-max/data/references/` means the library is intact.

## Update from this repo later

```bash
git pull
```

```bash
/plugin marketplace update ui-ux-pro-max-skill
```

## Keeping the fork in sync

When new rows or screenshots are added under `src/ui-ux-pro-max/data/`, re-mirror
before committing so the CLI path does not drift:

```bash
rsync -a --delete --exclude='__pycache__' --exclude='.DS_Store' src/ui-ux-pro-max/data/ cli/assets/data/
```

```bash
rsync -a --delete --exclude='__pycache__' --exclude='.DS_Store' src/ui-ux-pro-max/scripts/ cli/assets/scripts/
```

```bash
rsync -a --delete --exclude='__pycache__' --exclude='.DS_Store' src/ui-ux-pro-max/templates/ cli/assets/templates/
```

> Note when the working copy lives under `~/Desktop` on macOS with iCloud Drive:
> screenshot JPGs are often evicted (`dataless`, `du` reports 0 B) and `cp`/`git add`
> will hang on them. Materialize first:
> `find <dir> -type f -print0 | xargs -0 -P6 -I{} sh -c 'cat "{}" >/dev/null'`

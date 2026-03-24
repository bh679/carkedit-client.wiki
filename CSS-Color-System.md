[Home](Home) > [Features](Features) > CSS Color System

# CSS Color System

**Shipped:** 2026-03-24
**PR:** [#8](https://github.com/bh679/carkedit-online/pull/8)

## Overview

All game colors are now defined in a single file — `css/colors.css` — as CSS custom properties. No other CSS file may contain hardcoded color values.

## Color Tokens

### Core Theme

| Token | Value | Usage |
|---|---|---|
| `--color-bg` | `#1a1a2e` | Page background |
| `--color-surface` | `#16213e` | Card/panel surfaces |
| `--color-text` | `#eee` | Primary text |
| `--color-text-muted` | `#aaa` | Secondary/muted text |
| `--color-white` | `#fff` | Button text, high-contrast |
| `--color-primary` | `#e94560` | Buttons, accents, focus |
| `--color-primary-subtle` | `rgba(233,69,96,0.15)` | Badge backgrounds |
| `--color-secondary` | `#0f3460` | Secondary buttons |
| `--color-border` | `rgba(255,255,255,0.1)` | Panel/card borders |
| `--color-input-bg` | `rgba(255,255,255,0.06)` | Form input backgrounds |

### Card Overlays

| Token | Value | Usage |
|---|---|---|
| `--color-card-image-bg` | `rgba(255,255,255,0.04)` | Card image area tint |
| `--color-card-placeholder-start` | `rgba(255,255,255,0.05)` | Placeholder gradient start |
| `--color-card-placeholder-end` | `rgba(255,255,255,0.01)` | Placeholder gradient end |

### Player List

| Token | Value | Usage |
|---|---|---|
| `--color-shadow-sm` | `rgba(0,0,0,0.1)` | Box shadow |
| `--color-player-list-bg` | `#ffffff` | Player list container background |
| `--color-player-list-label` | `#364153` | Section label text |
| `--color-player-list-empty` | `#6b7280` | Empty state text |
| `--color-chip-bg` | `#f9fafb` | Player chip background |
| `--color-chip-director-bg` | `#fef9c2` | Director chip background |
| `--color-chip-director-border` | `#fdc700` | Director chip border |
| `--color-player-name` | `#1e2939` | Player name text |
| `--color-score` | `#4a5565` | Score text |

### Deck Accents

| Token | Value | Usage |
|---|---|---|
| `--color-die` | `#f5c518` | DIE deck border/accent |
| `--color-live` | `#4caf50` | LIVE deck border/accent |
| `--color-bye` | `#2196f3` | BYE deck border/accent |

## Load Chain

```
index.html
  └── css/base.css
        └── @import './colors.css'   ← all tokens defined here
```

All other CSS files receive tokens via this import. No additional `<link>` tags required.

## Rules

See [Visual Style Guide — Color Rules](https://github.com/bh679/carkedit-online/blob/main/visualstyle.md) for the enforced policy:

- All colors defined **only** in `css/colors.css`
- No hardcoded hex, `rgb()`, `rgba()`, or `hsl()` in any other CSS file
- Always reference via `var(--color-*)`
- New colors: add token to `css/colors.css` first, then reference

## Files Changed

| File | Change |
|---|---|
| `css/colors.css` | Created — 25 color tokens |
| `css/base.css` | `@import './colors.css'`; removed inline color vars; 3 hardcoded values replaced |
| `css/components/card.css` | 2 overlay rgba values → variables |
| `css/components/player-list.css` | Full redesign colors migrated to variables |
| `css/style.css` | 2 hardcoded values → variables |
| `visualstyle.md` | Color Rules section added |

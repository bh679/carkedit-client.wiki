[Home](Home) > [Features](Features) > CSS Color System

# CSS Color System

**Shipped:** 2026-03-24 · **Updated:** 2026-03-27
**PR:** [#8](https://github.com/bh679/carkedit-online/pull/8) · [#78](https://github.com/bh679/carkedit-online/pull/78)

## Overview

All game colors are now defined in a single file — `css/colors.css` — as CSS custom properties. No other CSS file may contain hardcoded color values.

## Color Tokens

### Core Theme

| Token | Value | Usage |
|---|---|---|
| `--color-bg` | `#1C1C2E` | Page background |
| `--color-surface` | `#252540` | Card/panel surfaces |
| `--color-text` | `#F0F0F0` | Primary text |
| `--color-text-muted` | `#9A9AB0` | Secondary/muted text |
| `--color-text-90` | `rgba(255,255,255,0.9)` | Near-white text (card labels) |
| `--color-text-80` | `rgba(255,255,255,0.8)` | Dimmed text (phase subtitles) |
| `--color-text-70` | `rgba(255,255,255,0.7)` | Muted text (phase flavour) |
| `--color-white` | `#fff` | Button text, high-contrast |
| `--color-primary` | `#9842FF` | Buttons, accents, focus |
| `--color-primary-subtle` | `rgba(152,66,255,0.15)` | Badge backgrounds |
| `--color-secondary` | `#2D2D50` | Secondary buttons |
| `--color-highlight` | `#FFB700` | Highlights |
| `--color-danger` | `#E91934` | Destructive actions (remove button, errors) |
| `--color-border` | `rgba(255,255,255,0.1)` | Panel/card borders |
| `--color-input-bg` | `rgba(255,255,255,0.06)` | Form input backgrounds, subtle item backgrounds |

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
| `--color-chip-director-bg` | `#FFF3D4` | Director chip background |
| `--color-chip-director-border` | `#FFB700` | Director chip border |
| `--color-chip-active-bg` | `#ede9fe` | Active player chip background |
| `--color-chip-active-border` | `#9842ff` | Active player chip border |
| `--color-chip-dead-bg` | `#000000` | Dead player chip background |
| `--color-chip-dead-text` | `#ffffff` | Dead player chip text |
| `--color-chip-submitted-bg` | `#c2fecb` | Submitted player chip background |
| `--color-player-name` | `#1e2939` | Player name text |
| `--color-score` | `#4a5565` | Score text |

### Deck Accents

| Token | Value | Usage |
|---|---|---|
| `--color-die` | `#DAA520` | DIE deck border/accent |
| `--color-live` | `#4D9E4D` | LIVE deck border/accent |
| `--color-bye` | `#6B88B0` | BYE deck border/accent |
| `--color-die-light` | `#F5DEB3` | DIE light variant |
| `--color-live-light` | `#A8D5A8` | LIVE light variant |
| `--color-bye-light` | `#B0C4DE` | BYE light variant |

### Overlays & Shadows

| Token | Value | Usage |
|---|---|---|
| `--color-overlay-dim` | `rgba(0,0,0,0.6)` | Full-screen overlay background, text shadow |
| `--color-shadow-text-light` | `rgba(0,0,0,0.15)` | Light text-shadow (card back words) |
| `--color-nav-btn-bg` | `rgba(255,255,255,0.2)` | Inspect overlay nav arrow background |
| `--color-nav-btn-hover-bg` | `rgba(255,255,255,0.35)` | Nav arrow hover state |

### Dev Dashboard

| Token | Value | Usage |
|---|---|---|
| `--color-dash-item-bg` | `rgba(255,255,255,0.03)` | List item / swatch / pre backgrounds |
| `--color-contrib-cell-1` | `rgba(76,175,80,0.3)` | Contribution grid level 1 |
| `--color-contrib-cell-2` | `rgba(76,175,80,0.5)` | Contribution grid level 2 |
| `--color-contrib-cell-3` | `rgba(76,175,80,0.7)` | Contribution grid level 3 |
| `--color-danger-subtle` | `rgba(233,25,52,0.08)` | Rate-limit warning background |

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

### PR #8 — Initial system (2026-03-24)

| File | Change |
|---|---|
| `css/colors.css` | Created — 25 color tokens |
| `css/base.css` | `@import './colors.css'`; removed inline color vars; 3 hardcoded values replaced |
| `css/components/card.css` | 2 overlay rgba values → variables |
| `css/components/player-list.css` | Full redesign colors migrated to variables |
| `css/style.css` | 2 hardcoded values → variables |
| `visualstyle.md` | Color Rules section added |

### PR #78 — Full audit & cleanup (2026-03-27)

Swept all remaining CSS files for hardcoded values; added missing tokens; removed duplicate variables that aliased existing ones.

| File | Change |
|---|---|
| `css/colors.css` | +15 new tokens (dev dashboard, nav buttons, text opacity, overlays, shadows); 5 duplicate entries removed |
| `css/components/player-list.css` | Remove button `#dc2626` → `var(--color-danger)` |
| `css/components/hand.css` | Overlay dim + nav button colours → variables |
| `css/components/gameboard.css` | Card-back label text + shadow → variables |
| `css/components/card-back.css` | Text-shadow → `var(--color-shadow-text-light)` |
| `css/screens/phase.css` | Opacity text colours (0.7, 0.8) + primary-subtle → variables |
| `css/dev-dashboard.css` | All hardcoded colours replaced (contrib cells, tooltips, item backgrounds, rate-limit warning) |

[Home](Home) > [Features](Features) > Card Grid

# Card Grid Component

Reusable 2–3 column grid for displaying revealed and selectable cards across Phase 2/3 screens.

---

## What It Does

`card-grid` renders a responsive grid of cards, each with a player label below. It replaces the old overlapping scatter layout on the revealed screen and the bespoke column layout on the judging screen.

- **2-column grid** by default (configurable to 3)
- **Interactive mode** — pass an `onClick` per entry to make cards tappable (judging screen)
- **Hover highlight** — green border glow on hover for interactive cards

---

## Files

| File | Purpose |
|---|---|
| `js/components/card-grid.js` | Component — `render(entries, { columns })` |
| `css/components/card-grid.css` | Grid styles, interactive states, label |

---

## API

```js
import { render as renderCardGrid } from './card-grid.js';

const html = renderCardGrid(entries, { columns: 2 });
```

### `entries` — `Array<{ card, label, onClick? }>`

| Property | Type | Description |
|---|---|---|
| `card` | `object` | Card data passed to `card.js` render |
| `label` | `string` | Text shown below the card (e.g. player name) |
| `onClick` | `string?` | Optional inline onclick expression (makes card interactive) |

---

## Where It's Used

| Screen / sub-state | Usage |
|---|---|
| Phase 2/3 — `revealed` | Shows all submitted cards in a grid after reveal |
| Phase 2/3 — `judging` | Living Dead picks their favourite — all cards tappable |

---

## PR

[#32 — feat: card-grid component](https://github.com/bh679/carkedit-online/pull/32) · merged 2026-03-26

[Home](Home) > [Features](Features) > Active Card Layout

# Active Card Layout

Unified layout pattern for any screen where one card is the primary focus in the gameboard.

## What Was Built

A `gameboard__active-card` CSS pattern and `renderActiveCard()` JS helper that replace three different ad-hoc CSS chains. Every screen showing a single prominent card now uses the same component.

**Affected states:**
- Phase 1 — face-down die card (before flip)
- Phase 1 — face-up die card (after flip)
- Phase 2/3 — die card prompt (living-dead, selecting, all-submitted, revealed screens)
- Phase 2/3 — pitching card (the card being pitched)

Also fixed: during pitching, only the active pitcher's card is shown. Other players' face-down cards are hidden so the screen stays focused.

## How It Works

### HTML Structure

```html
<div class="gameboard__active-card" [onclick="..."]>
  <div class="gameboard__active-card__slot">
    <!-- .card or .card-back -->
  </div>
  <!-- optional extra HTML (e.g. discussion prompt) -->
  <span class="gameboard__active-card__label">X's death</span>
</div>
```

### CSS Sizing

```css
.gameboard__active-card__slot > .card,
.gameboard__active-card__slot > .card-back {
  width: min(100cqw, calc(100cqh * 5 / 7));
}
```

`min(100cqw, calc(100cqh * 5/7))` — object-fit contain behaviour using CSS container queries. The card fills the full width unless height would be exceeded first (maintaining the 5:7 card aspect ratio). The `__slot` is a separate size container so `100cqh` measures the slot height only, excluding any label below it.

### JS Helper

```js
// gameboard.js
export function renderActiveCard(cardHtml, { label = '', extraHtml = '', onClick = '' } = {}) { ... }
```

Used in:
- `phase1.js` — face-down and face-up card states
- `phase2-3.js` — `renderDieCard()` wrapper
- `gameboard.js` — pitching player branch in `render()`

## Files Changed

| File | Change |
|---|---|
| `css/components/gameboard.css` | Added `gameboard__active-card` / `__slot` / `__label` rules; removed `gameboard__pitch-card` and direct-child card max-width rules |
| `css/screens/phase.css` | Removed gameboard-context overrides for `phase1__layout` / `phase__draw` |
| `js/components/gameboard.js` | Exported `renderActiveCard()`; replaced pitch-card HTML with `renderActiveCard()` call; hidden played-cards overlay during pitching |
| `js/screens/phase1.js` | Both card states replaced with `renderActiveCard()` |
| `js/screens/phase2-3.js` | `renderDieCard()` wrapped with `renderActiveCard()` |

## PR

[#33 — refactor: standardise active card layout with gameboard__active-card pattern](https://github.com/bh679/carkedit-online/pull/33)

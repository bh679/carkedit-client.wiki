[Home](Home) > [Features](Features) > Hand Overlay Navigation

# Hand Overlay Navigation

**Shipped:** 2026-03-26
**PR:** [#30](https://github.com/bh679/carkedit-online/pull/30)

## What Was Built

Two improvements to hand card selection in Phase 2 and Phase 3:

### 1. Navigation Arrows in the Inspect Overlay

When a player taps a card to inspect it, ‹ and › arrow buttons now appear on either side of the card. Tapping them cycles through the hand without closing the overlay. Navigation wraps around (last → first, first → last).

### 2. Selected Card Protrudes from Hand Fan

The card currently being viewed in the overlay also sticks up ~35% of its height (69px) above the rest of the hand fan, giving a visual indicator of which card is selected.

## Technical Details

**Files changed:**

| File | Change |
|---|---|
| `js/managers/phase23-manager.js` | Added `prevCard(cardId)` and `nextCard(cardId)` methods with wraparound index logic |
| `js/managers/game-manager.js` | Forwarding exports for `prevCard` / `nextCard` |
| `js/router.js` | Exposed `prevCard` / `nextCard` on `window.game` |
| `js/components/hand.js` | Arrow buttons in overlay HTML; `hand__card--selected` class on active fan card |
| `css/components/hand.css` | `.hand__card--selected { top: -63px }` protrusion; arrow button styles; `overflow: visible` on `.hand__fan` |

**Why `overflow: visible` on `.hand__fan`:**
CSS requires that when `overflow-x` is `auto`, `overflow-y` is computed as `auto` too — which clips the protruding card. Switching to `overflow: visible` removes the clip so the card can extend into the gameboard area above the hand.

**Protrusion calculation:**
Card height = 197.5px. 35% = ~69px. Normal card `top: 6px`. Selected card `top: 6px − 69px = −63px`.

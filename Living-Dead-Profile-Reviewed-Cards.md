[Home](Home) > [Features](Features) > Living Dead Profile — Reviewed Cards

# Living Dead Profile — Reviewed Cards

Phase 2/3 reviewed-card screens (`all-submitted` and `revealed`) now show the Living Dead profile (name + dates) instead of the die card, matching the layout used during card selection.

---

## What Changed

Previously the `all-submitted` sub-state showed the die card prominently via `renderGameboard`. The `revealed` sub-state used a separate `renderGameboard` grid.

Both now use `renderLivingDeadProfile` — the same component used during `selecting` — with card thumbnails stripped out so only the name and dates are shown.

### Before / After

| Sub-state | Before | After |
|---|---|---|
| `all-submitted` | Die card + face-down backs | Name + dates + face-down backs |
| `revealed` | Separate gameboard card grid | Name + dates + revealed card fronts (same grid) |

---

## Consistent Card Sizing

Revealed card fronts are rendered in the same `ld-profile__submitted` grid as the face-down backs, so cards stay in the same position when flipped.

---

## Centering for Small Player Counts

When fewer than 3 players have submitted cards the grid is constrained and centred:

| Cards | Grid width | Columns |
|---|---|---|
| 1 | 33% (centred) | 1 |
| 2 | 67% (centred) | 2 |
| 3 | 100% | 3 |
| 4+ | 100% | 4 |

---

## Files

| File | Change |
|---|---|
| `js/screens/phase2-3.js` | `renderAllSubmittedScreen` and `renderRevealedScreen` use `renderLivingDeadProfile` |
| `js/components/living-dead-profile.js` | Added `submittedRevealed` flag; dynamic col class based on card count |
| `css/components/living-dead-profile.css` | Added `.card` sizing rule alongside `.card-back`; col classes for 1–4 columns with centering |

---

## PR

[#65 — fix: show Living Dead profile on reviewed-card screens](https://github.com/bh679/carkedit-online/pull/65) · merged 2026-03-27

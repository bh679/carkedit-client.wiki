[Home](Home) > [Features](Features) > Living Dead Profile — Card Order

# Living Dead Profile — Card Order

Card thumbnails on the Living Dead profile now appear in chronological game order: **LIVE picks → DIE card → BYE picks**.

---

## What Changed

Previously the DIE card was always shown first, followed by all chosen cards in the order they were picked.

The new order reflects the sequence of the game:

| Position | Card | Phase |
|---|---|---|
| 1…n | LIVE picks | Phase 2 |
| n+1 | DIE card | Phase 1 |
| n+2… | BYE picks | Phase 3 |

This also fixes a bug where clicking a card thumbnail opened the **wrong card** in the inspect overlay — the UI render order and the `getProfileCards()` index lookup were out of sync.

---

## Files

| File | Change |
|---|---|
| `js/components/living-dead-profile.js` | `allProfileCards` built as LIVE → DIE → BYE |
| `js/managers/phase23-manager.js` | `getProfileCards()` returns cards in the same order |

---

## PR

[#81 — fix: reorder living dead profile cards to LIVE → DIE → BYE](https://github.com/bh679/carkedit-online/pull/81) · merged 2026-03-27

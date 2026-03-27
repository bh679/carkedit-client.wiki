[Home](Home) > [Features](Features) > Scoreboard Name Visibility Fix

# Scoreboard Name Visibility Fix

**Shipped:** 2026-03-27
**PR:** [#60](https://github.com/bh679/carkedit-online/pull/60)

## Problem

Player names on the **Phase Complete** screen were invisible — white text on a white card background.

The root cause: `.scoreboard__name` had `color: var(--color-white)` set for the end-game winner screen (dark background). The same CSS class is reused on every phase-complete card, which has a white background, making names unreadable.

## Fix

- Changed `.scoreboard__name` from `color: var(--color-white)` to `color: var(--color-hand-card-title)` — a dark colour that works on white card backgrounds.
- Wrapped the final winner screen's score table in `winner-announcement__card` to keep layout consistent with other score views.

## Files Changed

| File | Change |
|---|---|
| `css/screens/phase.css` | `.scoreboard__name` colour updated |
| `js/screens/phase4.js` | Score table wrapped in `winner-announcement__card` |

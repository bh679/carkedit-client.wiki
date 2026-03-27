[Home](Home) > [Features](Features) > Birthday Picker

# Birthday Picker

**Shipped:** 2026-03-26
**PR:** [#55](https://github.com/bh679/carkedit-online/pull/55)

## Overview

Players can have a birthday (month + day) stored alongside their name. The birthday is entered during player setup in the Lobby and displayed contextually throughout the game.

## Interaction

1. **Enter a name** in the player name field
2. **Select Birth Month and Birth Day** from the two dropdowns
3. **Tap Add** — the player is added with their birthday stored

Birthday is optional — players without one always show their score instead.

## Display Rules

| Context | What shows |
|---|---|
| Lobby | 🎂 Birthday (if set), otherwise score |
| Phase 1 — active turn | 🎂 Birthday (if set), otherwise score |
| Phase 2/3/4 — Living Dead player | 🎂 Birthday (if set), otherwise score |
| All other in-game contexts | Score |

## Dev Player Pool

The dev quick-add pool (empty name → auto-fill) includes a birthday for each preset player, so birthdates appear immediately during development testing.

## Implementation

| File | Change |
|---|---|
| `js/router.js` | Birthday selects read on `addPlayer()`; dev pool extended with `birthMonth`/`birthDay`; player object stores `{ birthMonth, birthDay }` |
| `js/screens/lobby.js` | Month/day `<select>` dropdowns added to player setup form |
| `css/screens/lobby.css` | `.lobby__birthday-row` and `.lobby__birthday-select` styles |
| `js/components/player-list.js` | `formatBirthday()` helper; conditional display — birthday or score based on context (`allowRemove`, `isActive`, `isLivingDead`) |
| `css/components/player-list.css` | `.player-list__birthday` — matches name text style; Living Dead inherits `--color-chip-dead-text` (white) |

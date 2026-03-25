[Home](Home) > [Features](Features) > Remove Player

# Remove Player

**Shipped:** 2026-03-25
**PR:** [#24](https://github.com/bh679/carkedit-online/pull/24)

## Overview

Players can be removed from the Lobby via a two-step tap interaction on their name chip.

## Interaction

1. **Tap a player chip** — a red ✕ button appears on that chip
2. **Tap ✕** — the player is removed and the list updates
3. **Tap the same chip again** — the ✕ dismisses without removing (safe toggle)

Tapping a different chip moves the ✕ to that chip instead.

## Scope

Remove buttons are **lobby-only**. They do not appear in Phase 1, Phase 2-3, or Phase 4 screens.

## Implementation

| File | Change |
|---|---|
| `js/state.js` | Added `selectedPlayerForRemoval: null` to initial state |
| `js/router.js` | Added `selectPlayerRemoval()` and `removePlayer()`, exposed on `window.game` |
| `js/screens/lobby.js` | Passes `allowRemove: true` and `selectedForRemoval` to player list |
| `js/components/player-list.js` | Renders clickable chips with conditional ✕ button |
| `css/components/player-list.css` | Styles for `.player-list__remove-btn` |

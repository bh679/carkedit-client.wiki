[Home](Home) > [Features](Features) > Hand Size Cap

# Hand Size Cap

**Shipped:** 2026-03-26
**PR:** [#54](https://github.com/bh679/carkedit-online/pull/54)

## Problem

Setting a large hand size with many players (e.g. 20 cards × 5 players = 100 cards) exceeded the deck size (68 cards). The dealing code silently exhausted the deck — first players received full hands while later players got fewer or no cards.

## Solution

Cap `handSize` to `Math.floor(68 / playerCount)` at every enforcement point:

- **UI** — the `+` button in Advanced Settings disables at the cap; a hint shows "Max N cards with P players"
- **Setting update** — `updateSetting('handSize', …)` clamps to the player-count-aware max
- **Player add** — adding a player auto-clamps the existing `handSize` to the new lower max

## Files changed

| File | Change |
|---|---|
| `js/router.js` | `updateSetting` computes max from player count for `handSize`; `addPlayer` clamps on player add |
| `js/screens/lobby.js` | `maxHandSize` used for `+` button disabled state + hint text |

## Examples

| Players | Max hand size |
|---|---|
| 2 | 34 |
| 3 | 22 |
| 4 | 17 |
| 5 | 13 |
| 6 | 11 |

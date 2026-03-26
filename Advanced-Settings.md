[Home](Home) > [Features](Features) > Advanced Settings

# Advanced Settings

Collapsible panel in the Lobby that lets the host customise game length and hand size before starting.

## How It Works

An **Advanced Settings ▼** button sits below the Player Setup section. Tapping it toggles a panel open/closed.

### Rounds

- Controls how many times each player is the Living Dead in Phase 2 (LIVE) and Phase 3 (BYE)
- Default: **2** — matches the standard rules
- Range: **1–10**
- A live **time estimate** (e.g. `20 min–40 min`) and **flavour text** (e.g. `Standard Death.`) update as you step through values

| Rounds | Flavour text |
|---|---|
| 1 | A quick death is a good death. |
| 2 | Standard Death. |
| 3 | You're in for a long death. |
| 4 | This is going to take a while… |
| 5 | Are you sure about this? |
| 6 | You might want to order pizza. |
| 7 | Cancel your plans for the evening. |
| 8 | This could be your whole weekend. |
| 9 | Your friends will hate you for this. |
| 10 | You will literally die before this ends. |

**Time estimate formula:** `players × (rounds + 1) × 10/3` min (lower bound), ×2 (upper bound)

### Cards in Hand

- Controls how many cards each player holds during Phase 2 and Phase 3
- Default: **5** — matches the standard rules
- Range: **1–68** (full deck size)

## Implementation

| File | Change |
|---|---|
| `js/state.js` | Added `gameSettings: { rounds: 2, handSize: 5 }` and `showAdvancedSettings: false` |
| `js/router.js` | Added `updateSetting(key, value)` and `toggleAdvancedSettings()` to `window.game` |
| `js/screens/lobby.js` | Advanced Settings toggle button + collapsible stepper panel with time estimate |
| `js/managers/phase23-manager.js` | `HAND_SIZE` constant replaced with `state.gameSettings.handSize`; round completion check uses `state.gameSettings.rounds` |
| `css/screens/lobby.css` | Stepper row styles (`.lobby__stepper-*`) and panel layout |

## PR

[#47 feat: advanced settings with rounds and hand size steppers](https://github.com/bh679/carkedit-online/pull/47)

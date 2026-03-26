[Home](Home) > [Features](Features) > Advanced Settings

# Advanced Settings

Collapsible panel in the Lobby that lets the host customise game length and hand size before starting.

## How It Works

A **Quick / Normal** toggle sits above the Advanced Settings button, letting the host set the game length in one tap:

| Mode | Rounds |
|---|---|
| Quick | 1 |
| Normal | 2 (default) |

The active mode is highlighted. Rounds can be further customised via the stepper in Advanced Settings.

An **Advanced Settings ▼** button sits below the mode toggle. Tapping it opens a collapsible panel.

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

### Pitch Timer

Appears when **Pitch Timer** is set to **On**.

| Setting | Default | Description |
|---|---|---|
| Count Up | Off | Timer counts up from 0:00 instead of counting down |
| Duration | 2 min | Countdown length (30s – 60 min); greyed out when Count Up is On |
| Show Timer | On | Display the timer on screen during pitching; locked On when Count Up is On |
| Auto-advance | On | Automatically move to the next pitcher when time expires; locked Off when Count Up is On |

When **Count Up** is enabled the Duration, Show Timer, and Auto-advance rows are visually dimmed and non-interactive. The timer starts at `0:00` and increments each second; the host advances manually via **Done Pitching**.

## Implementation

| File | Change |
|---|---|
| `js/state.js` | Added `gameSettings: { rounds: 2, handSize: 5 }` and `showAdvancedSettings: false` |
| `js/router.js` | Added `updateSetting(key, value)`, `toggleAdvancedSettings()`, and `setGameMode(mode)` to `window.game` |
| `js/screens/lobby.js` | Quick/Normal mode toggle + Advanced Settings toggle button + collapsible stepper panel with time estimate; Count Up toggle with conditional disabled state for sub-rows |
| `js/managers/phase23-manager.js` | `HAND_SIZE` constant replaced with `state.gameSettings.handSize`; round completion check uses `state.gameSettings.rounds`; timer increments in count-up mode, resets to 0 between pitchers |
| `js/screens/phase2-3.js` | `<30s` warning class skipped in count-up mode |
| `css/screens/lobby.css` | Stepper row styles (`.lobby__stepper-*`), panel layout, mode toggle styles; `.lobby__stepper-row--disabled` (opacity 0.4, pointer-events none) |

## PRs

- [#47 feat: advanced settings with rounds and hand size steppers](https://github.com/bh679/carkedit-online/pull/47)
- [#48 feat: add Quick/Normal mode toggle in lobby](https://github.com/bh679/carkedit-online/pull/48)
- [#50 feat: add timer advanced settings (on/off, duration, visibility, auto-advance)](https://github.com/bh679/carkedit-online/pull/50)
- [#53 feat: add count-up mode to pitch timer](https://github.com/bh679/carkedit-online/pull/53)

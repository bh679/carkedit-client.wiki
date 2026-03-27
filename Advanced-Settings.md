[Home](Home) > [Features](Features) > Advanced Settings

# Advanced Settings

Collapsible panel in the Lobby that lets the host customise game length and hand size before starting.

## How It Works

A **Game Modes** section sits above the Advanced Settings button, letting the host pick a preset in one tap:

| Mode | Threshold | Rounds | Ultra Quick | Optional Card Play |
|---|---|---|---|---|
| Quick | any | 1 | Off | Off |
| Normal | any | 2 (default) | Off | Off |
| Big Group | 7+ players | 1 | Off | On |
| Huge Group | 10+ players | 1 | On | On |

The active mode is highlighted. **Big Group** and **Huge Group** buttons are hidden until enough players have joined — they appear automatically once the threshold is reached. Rounds can be further customised via the stepper in Advanced Settings.

An **Advanced Settings ▼** button sits below the mode toggle. Tapping it opens a collapsible panel.

### Ultra Quick Mode

When enabled, only half the players take turns as Living Dead per phase instead of all of them.

- **Phase 2 (LIVE):** First half of the player list (indices 0 → ⌈n/2⌉ − 1)
- **Phase 3 (BYE):** Second half of the player list (indices ⌈n/2⌉ → n − 1)
- All players still suggest cards every round — only *who* gets to be Living Dead is split
- Recommended for **8+ players** where a full cycle per phase would be too long

When Ultra Quick Mode is **On**:
- Quick / Normal mode buttons are greyed out and non-interactive
- Rounds is locked to **1** and greyed out
- LIVE and BYE phase toggles are greyed out and non-interactive

Turning Ultra Quick Mode off restores all controls to their previous state.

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

### Round Toggles

Each game phase can be enabled or disabled before starting.

| Phase | Default | Behaviour |
|---|---|---|
| DIE | Always On | Greyed out — cannot be toggled |
| LIVE | On | Can be toggled Off to skip Phase 2 |
| BYE | On | Can be toggled Off to skip Phase 3; also hides the Wildcard sub-section |
| EULOGY | On | Can be toggled Off to skip Phase 4 |

Toggles use the same **On / Off** button style as the Pitch Timer toggle. When a phase is disabled, the game manager skips it during phase transitions (e.g. disabling LIVE jumps Phase 1 directly to Phase 3).

Disabling BYE hides the Wildcard sub-section (Wildcards in Deck and Force Wildcards) since wildcards are drawn from the bye deck.

### Wildcards in Deck

Controls how many wildcard cards are shuffled into the bye deck at the start of Phase 3.

- Default: **2**
- Range: **0–10**
- Greyed out and non-interactive when **Force Wildcards** is On

### Eulogists per Round

Controls how many players the wildcard holder picks to give their eulogy in Phase 4.

- Default: **2**
- Range: **1–10** (target value; effective value is capped at `players.length - 1`)
- The stepper displays the **effective** count (target clamped to available players)
- The **+** button is disabled when effective count equals `players.length - 1`

**Target memory:** The stored target persists through player additions and removals. If you set 3 eulogists but drop to 2 players (cap = 1), the display shows 1 — but when you add players back the count restores to 3 automatically.

**Auto-skip:** When the number of other players equals the required count (no real choice to make), the pick screen is skipped entirely and all eligible players are auto-selected.

**Points screen:** The runner-up row is hidden when only 1 eulogist was picked.

### Force Wildcards

When enabled, no wildcards are placed in the bye deck (deck count is treated as 0), but all players are considered to hold one wildcard entering Phase 4 (EULOGY). Off by default.

| State | Wildcards in deck | Players with wildcard in Phase 4 |
|---|---|---|
| Off | Set by stepper (default 2) | Only players who drew one |
| On | 0 | All players |

When Force Wildcards is On, the Wildcards in Deck stepper is visually dimmed and non-interactive.

### Playable Wildcards

Controls whether players can pitch a Wildcard Eulogy card during Phase 3 (BYE).

| State | Effect |
|---|---|
| On (default) | Wildcards can be submitted as a pitched card; if the Living Dead picks one, ownership transfers to them for Phase 4 |
| Off | Wildcards are protected — they cannot be submitted in Phase 3 and are always held for Phase 4 |

**Ownership transfer:** When Playable Wildcards is On and the Living Dead selects a wildcard as the winning card, the wildcard is removed from the pitcher's Phase 4 pool and added to the Living Dead's pool. The Living Dead will then host an Eulogy round in Phase 4 instead of the original card holder.

### Timer

A master **Timer** On/Off toggle gates all timer sub-settings. When Off, no timers run during the game.

When Timer is **On**, two sub-timers can be individually enabled:

| Sub-timer | Default | Description |
|---|---|---|
| Pitch Timer | On | Countdown shown during the pitching sub-state (each player pitching their card) |
| Play Card Timer | On | Countdown shown during the card-selection sub-state (each player picking which card to play) |

Both sub-timers share the same timer settings:

| Setting | Default | Description |
|---|---|---|
| Count Up | Off | Timer counts up from 0:00 instead of counting down |
| Duration | 2 min | Countdown length (30s – 60 min); greyed out when Count Up is On |
| Show Timer | On | Display the timer on screen; locked On when Count Up is On |
| Auto-advance | On | Automatically advance when time expires; locked Off when Count Up is On |

**Play Card Timer auto-advance** submits the currently selected card when time expires, or the first card in hand if none is selected.

When **Count Up** is enabled the Duration, Show Timer, and Auto-advance rows are visually dimmed and non-interactive. The timer starts at `0:00` and increments each second; the host advances manually.

## Implementation

| File | Change |
|---|---|
| `js/state.js` | `gameSettings` extended with `rounds`, `handSize`, `showAdvancedSettings`, `enabledPhases: { die, live, bye, eulogy }`, `wildcardCount: 2`, `forceWildcards: false`, `playableWildcards: true`, `ultraQuickMode: false`, `optionalCardPlay: false`; root state extended with `forcedPlayerNames: []` |
| `js/router.js` | Added `updateSetting(key, value)`, `toggleAdvancedSettings()`, `setGameMode(mode)` (now supports `big-group` and `huge-group` presets), `toggleUltraQuickMode()`, and `passCard` to `window.game` |
| `js/screens/lobby.js` | Game Modes section (renamed from "Game Settings"); Quick/Normal/Big Group/Huge Group mode buttons (Big Group visible at 7+, Huge Group at 10+); Optional Card Play toggle in Advanced Settings (disabled for ≤3 players) |
| `js/managers/game-manager.js` | Phase transition logic skips disabled phases using `enabledPhases` flags |
| `js/managers/phase23-manager.js` | `HAND_SIZE` replaced with `state.gameSettings.handSize`; round completion uses `gameSettings.rounds`; timer count-up mode; wildcards dealt from bye deck use `wildcardCount`; dealt cards appear correctly in player hands; `passCard()` added with forced-play fallback logic |
| `js/managers/phase4-manager.js` | Reads `forceWildcards` — treats all players as wildcard holders when enabled; `eulogistCount` target used to compute effective count; auto-skips pick screen when no choice |
| `js/screens/phase1.js` | Respects `enabledPhases.live` / `enabledPhases.bye` when determining next phase |
| `js/screens/phase2-3.js` | `<30s` warning class skipped in count-up mode; respects `enabledPhases` |
| `css/screens/lobby.css` | Stepper row styles (`.lobby__stepper-*`), panel layout, mode toggle styles; `.lobby__stepper-row--disabled` (opacity 0.4, pointer-events none) |

## PRs

- [#47 feat: advanced settings with rounds and hand size steppers](https://github.com/bh679/carkedit-online/pull/47)
- [#48 feat: add Quick/Normal mode toggle in lobby](https://github.com/bh679/carkedit-online/pull/48)
- [#50 feat: add timer advanced settings (on/off, duration, visibility, auto-advance)](https://github.com/bh679/carkedit-online/pull/50)
- [#53 feat: add count-up mode to pitch timer](https://github.com/bh679/carkedit-online/pull/53)
- [#49 feat: advanced settings — round toggles and wildcard controls](https://github.com/bh679/carkedit-online/pull/49)

---

### Optional Card Play

Controls whether players can **pass** instead of submitting a card during Phase 2 and Phase 3.

| State | Effect |
|---|---|
| Off (default) | All players must play a card each round |
| On | Each player may tap **Pass** to skip playing a card |

- Disabled (greyed out) when there are **3 or fewer players** — not enough players to make passing viable
- The Pass button is hidden in the selecting screen when `optionalCardPlay` is Off, or when the player is in a **forced play** round

**Forced play fallback:** If every player passes in a round (zero cards submitted), the game automatically forces the **first 2 players** (non-dead, in order) back to the selecting screen — this time without the Pass button. This guarantees at least one card is always submitted.

**Button layout:** Pass and Redraw Hand buttons appear side-by-side in the same row at the bottom of the hand area.

---

### Hand Redraws

Controls how often a player can redraw their hand.

| Option | Description |
|---|---|
| Off | No redraws allowed |
| Once / Phase | One redraw per phase (default) |
| Once / Round | One redraw per round |
| Unlimited | Unlimited redraws |

### Default Settings

A **Default Settings** button at the bottom of the Advanced Settings panel resets all game settings to their out-of-the-box values in one tap.

| Setting | Default |
|---|---|
| Ultra Quick Mode | Off |
| Rounds | 2 |
| Hand Size | 5 |
| All phases | On |
| Force Wildcards | Off |
| Wildcards in Deck | 2 |
| Eulogists per Round | 2 |
| Playable Wildcards | On |
| Hand Redraws | Once / Phase |
| Timer | Off |
| Pitch Timer | On (when Timer is On) |
| Play Card Timer | On (when Timer is On) |

## Lobby UI — Player Setup & Game Settings

The Advanced Settings panel sits within a **Game Modes** section that is visually separated from the **Add Player** section by a horizontal divider. This makes the two concerns — who's playing versus how you're playing — immediately distinct.

- **Add Player** — name input, Birth Month / Birth Day dropdowns, Add button
- **Game Modes** — Quick / Normal / Big Group / Huge Group mode buttons, Advanced Settings panel

The Advanced Settings panel uses a subtle background fill and consistent row heights (min 52 px, buttons min 48 px) for comfortable mobile use. Section labels (e.g. **PHASES**) use uppercase tracked text. The **Wildcard** and **Pitch Timer** sub-settings are indented with a left-border accent (`lobby__advanced-subsection`), giving a consistent visual treatment across all expandable sections.

## PRs

- [#58 feat: lobby UI improvements — player/settings separation, mobile-friendly advanced settings](https://github.com/bh679/carkedit-online/pull/58)
- [#62 fix: consistent expansion UI — add border line to Pitch Timer sub-items](https://github.com/bh679/carkedit-online/pull/62)
- [#66 feat: add Play Card Timer setting with master Timer toggle](https://github.com/bh679/carkedit-online/pull/66)
- [#67 feat: configurable eulogy player count with 2-player fix](https://github.com/bh679/carkedit-online/pull/67)
- [#68 feat: ultra quick mode (half players as living dead per phase)](https://github.com/bh679/carkedit-online/pull/68)
- [#79 feat: playable wildcards setting + wildcard ownership transfer on pick](https://github.com/bh679/carkedit-online/pull/79)
- [#82 feat: optional card play, Big Group & Huge Group modes](https://github.com/bh679/carkedit-online/pull/82)

# Screen Architecture

[Home](Home) › Screen Architecture

CarkedIt Online uses a **vanilla JS ES module** pattern — one `#app` container in `index.html`, screens and components rendered as HTML strings by JS modules, swapped in by the router.

---

## File Structure

```
js/
  router.js            ← screen manager: showScreen(name, updates)
  state.js             ← immutable game state: getState / setState
  screens/
    menu.js            ← render(state)
    lobby.js           ← render(state)
    phase1.js          ← render(state)
    phase2-3.js        ← render(phase, state)  ← Phases 2 & 3 share this file
    phase4.js          ← render(state)
  utils/
    shuffle.js         ← shuffle(arr)  ← Fisher-Yates, returns new array
    turn-order.js      ← computeDodTurnOrder(players)
  components/
    card.js            ← render(cardData)
    card-grid.js       ← render(entries, { columns })  ← grid of cards with labels
    phase-header.js    ← render({ phase, label, currentPlayer })
    phase-layout.js    ← render({ phase, label, players, playerListOptions, children })
    player-list.js     ← render(players, { funeralDirector })
    gameboard.js       ← render(state, content)
    hand.js            ← render(cards), renderInspectOverlay({ ... })
    pass-phone.js      ← render({ playerName, onReady, subtitle })

css/
  base.css             ← resets, CSS custom properties, layout cap, shared utilities
  screens/
    menu.css
    lobby.css
    phase.css          ← shared across all phase screens
  components/
    card.css           ← 5:7 aspect ratio, deck colour accents
    card-grid.css      ← 2-3 col grid, interactive hover, label
    phase-header.css
    player-list.css
    gameboard.css
    hand.css
```

---

## Screens

| Screen | File | Key components |
|---|---|---|
| Menu | `screens/menu.js` | — |
| Lobby | `screens/lobby.js` | `gameboard`, `player-list` |
| Phase 1 — Die | `screens/phase1.js` | `phase-header`, `player-list`, `gameboard`, `hand`, `card` |
| Phase 2 — Live | `screens/phase2-3.js` | `phase-header`, `player-list`, `gameboard`, `hand`, `card` |
| Phase 3 — Bye | `screens/phase2-3.js` | `phase-header`, `player-list`, `gameboard`, `hand`, `card` |
| Phase 4 — Eulogy | `screens/phase4.js` | `phase-header`, `player-list`, `gameboard`, `hand`, `card` |

### Component order within phase screens

```
1. phase-header   (phase label + current player's turn)
2. player-list    (player roster, FD badge)
3. gameboard      (board area containing card draw + hand + actions)
```

### Phases 2 & 3 — shared layout

`phase2-3.js` exports a single `render(phase, state)` function. The `phase` argument (`'live'` or `'bye'`) controls:
- The deck type passed to the card component
- The phase number and label shown in `phase-header`
- The next screen on the "Next Phase →" button

The layout HTML is identical for both phases.

### Phase 2/3 — game sub-states

Designed in Figma ([node 6:281 and family](https://www.figma.com/design/DAwtK5rdpr5AHhv8F3mkGZ)). All sub-states share the same screen layout — only the gameboard content and hand area change.

| `state.subState` | Description | Gameboard content | Hand |
|---|---|---|---|
| `spectating` | Player drew The Living Dead card — spectator this round | Prompt card only | Replaced by yellow Living Dead banner |
| `playing` | Normal turn — choose a card from hand | Prompt card (black) | Full hand visible |
| `viewing` | Player tapped a card to inspect it | Prompt card behind; large answer card in foreground | Rest of hand dimmed |
| `submitting` | Waiting for all players to submit | Prompt card + answer card + face-down backs floating in | Dimmed after your submit |
| `pitching` | Funeral Director reviewing submitted cards one by one | Large white answer card centred; floating face-down backs top-right | Your remaining hand |

---

## Router

`js/router.js` is the ES module entry point (`<script type="module">`).

```js
showScreen(name, updates)
// name: 'menu' | 'lobby' | 'phase1' | 'phase2' | 'phase3' | 'phase4'
// updates: optional state patch applied before rendering
```

`window.game` is exposed for inline `onclick` handlers:
- `window.game.showScreen(name)`
- `window.game.addPlayer()`
- `window.game.drawCard(deck)`
- `window.game.revealWinner()`

---

## State

`js/state.js` holds a single plain object. All updates return a new object (immutable pattern).

```js
{
  screen: 'menu',
  players: [],            // [{ name }]
  funeralDirector: null,
  phase: null,
  currentCard: null,
  currentPlayerIndex: 0,
  hand: [],
  winner: null,
}
```

---

## CSS Custom Properties

Phase accent colours are set via `data-phase` on the screen container, so `phase-header` and other components can use `var(--phase-accent)` without knowing which phase they're in:

```css
.screen--phase[data-phase="1"] { --phase-accent: var(--color-die); }   /* yellow */
.screen--phase[data-phase="2"] { --phase-accent: var(--color-live); }  /* green */
.screen--phase[data-phase="3"] { --phase-accent: var(--color-bye); }   /* blue */
.screen--phase[data-phase="4"] { --phase-accent: var(--color-bye); }   /* blue */
```

---

## Upcoming Components (not yet built)

Identified from Figma design analysis — required before Phase 2/3 sub-states are wired:

| Component | File | Purpose |
|---|---|---|
| Living Dead Banner | `js/components/living-dead-banner.js` | Yellow bordered box: "You are The Living Dead this round. Sit back and relax! 🪦" — replaces `hand` when `subState === 'spectating'` |
| Floating Cards | `js/components/floating-cards.js` | Absolutely positioned, slightly rotated face-down card backs representing other players' submissions during `submitting` and `pitching` sub-states |

### Planned `card.js` variants

| variant | Appearance | Used in |
|---|---|---|
| `prompt` | Black background, white text, "PROMPT" label | Gameboard (all phases) |
| `answer` | White background, large black text | Gameboard (viewing / pitching) |
| `answer-hand` | White background, small text | Hand tray |
| `back` | Deck colour (green/yellow/blue), face-down | Gameboard (submitting / pitching) |

### Planned `player-list.js` statuses

| status | Visual |
|---|---|
| `neutral` | No border, person icon |
| `fd` | Yellow border + crown icon (Funeral Director) |
| `submitted` | Green border + tinted |
| `active` | Green border (currently being pitched) |

---

## Adding a New Screen

1. Create `js/screens/<name>.js` — export `render(state)` returning an HTML string
2. Create `css/screens/<name>.css` — add a `<link>` in `index.html`
3. Add the screen to the `SCREENS` map in `js/router.js`
4. Call `window.game.showScreen('<name>')` to navigate to it

[Home](Home) > [Features](Features) > Shared Components Refactor

# Shared Components Refactor

**Shipped:** 2026-03-27 | **PR:** [#77](https://github.com/bh679/carkedit-online/pull/77)

Extracted 6 reusable patterns from duplicate code across the codebase, reducing total lines by ~50 with zero visual changes.

---

## New Files

| File | Purpose |
|---|---|
| `js/utils/shuffle.js` | Fisher-Yates shuffle — was duplicated in `router.js`, `phase1-manager.js`, and inline in `game-manager.js` |
| `js/components/phase-layout.js` | Standard phase screen wrapper (header + player list + children) — replaces 16 copies across phase screens |
| `js/components/pass-phone.js` | "Pass the phone to [name]" interstitial — shared by Phase 2/3 and Phase 4 |

## Refactored Patterns

### renderToggle / renderStepper (lobby.js)

Two helper functions extracted within `lobby.js` to DRY ~15 repeated stepper/toggle row patterns in the Advanced Settings panel.

- `renderToggle(label, value, onClick, options)` — On/Off button row
- `renderStepper(label, value, onDec, onInc, decDisabled, incDisabled, options)` — −/value/+ row

### Unified Card Overlay (hand.js + living-dead-profile.js)

`renderInspectOverlay` in `hand.js` gained optional `onDismiss`, `onPrev`, `onNext`, and `btnStyle` parameters. `living-dead-profile.js` now calls it instead of maintaining its own `renderViewOverlay`.

### createPhase23InitState (game-manager.js)

The identical 14-field state reset shared by `startPhase2()` and `startPhase3()` extracted into a single factory function.

---

## Files Changed

| File | Change |
|---|---|
| `js/utils/shuffle.js` | **New** — shared shuffle utility |
| `js/components/phase-layout.js` | **New** — phase screen wrapper |
| `js/components/pass-phone.js` | **New** — pass-phone interstitial |
| `js/screens/lobby.js` | Replaced 15 inline toggle/stepper blocks with helper calls |
| `js/components/hand.js` | Extended `renderInspectOverlay` with optional params |
| `js/components/living-dead-profile.js` | Replaced `renderViewOverlay` with `renderInspectOverlay` call |
| `js/managers/game-manager.js` | Extracted `createPhase23InitState()`, uses shared `shuffle()` |
| `js/managers/phase1-manager.js` | Uses shared `shuffle()` |
| `js/router.js` | Uses shared `shuffle()` |
| `js/screens/phase1.js` | Uses `renderPhaseLayout` |
| `js/screens/phase2-3.js` | Uses `renderPhaseLayout` + `layout()` helper |
| `js/screens/phase4.js` | Uses `renderPhaseLayout` + `layout()` helper |

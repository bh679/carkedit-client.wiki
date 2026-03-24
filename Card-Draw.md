[Home](Home) > [Features](Features) > Card Draw

# Card Draw

**Shipped:** 2026-03-24
**PR:** [#9](https://github.com/bh679/carkedit-online/pull/9)

## Overview

Cards drawn during gameplay now come from the real JSON card decks instead of a generic placeholder.

## What Changed

| File | Change |
|---|---|
| `js/router.js` | Replaced placeholder `drawCard()` with async implementation using Fisher-Yates shuffle |
| `js/data/cardTypes.js` | Added `loadDeck(typeId)` — fetches and returns a single deck's cards |
| `js/state.js` | Added `decks` field to track remaining cards per deck |

## How It Works

1. On first draw from a deck, `loadDeck()` fetches `js/data/cards/<type>.json`
2. Cards are shuffled with Fisher-Yates into a random order
3. One card is popped from the top on each draw and set as `currentCard`
4. The remaining shuffled deck is stored in `state.decks[deckId]`
5. When the deck is exhausted it reloads and reshuffles automatically

## Deck Sizes

| Deck | File | Cards |
|------|------|-------|
| Die | `js/data/cards/die.json` | 48 |
| Live | `js/data/cards/live.json` | 68 |
| Bye | `js/data/cards/bye.json` | 68 |

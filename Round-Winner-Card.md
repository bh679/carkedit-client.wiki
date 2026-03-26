[Home](Home) > [Features](Features) > Round Winner Card

# Round Winner Card

**Shipped:** 2026-03-26
**PR:** [#34](https://github.com/bh679/carkedit-online/pull/34)

## What It Does

When the judge picks a winning card in Phase 2 (LIVE) or Phase 3 (BYE), the winner screen now displays the winning card as an active card above the celebration announcement.

Previously the screen showed only the player name, "+1 point", and "Next Round" — with no visual reminder of which card won.

## How It Works

### State

`roundWinnerCard` added to `js/state.js` (default `null`).

### Manager (`js/managers/phase23-manager.js`)

In `pickWinner()`, before `submittedCards` is cleared, the winning player's card is saved:

```js
roundWinnerCard: state.submittedCards[playerName] ?? null,
```

### Screen (`js/screens/phase2-3.js`)

`renderWinnerScreen()` renders the card using `renderActiveCard()` above the announcement box:

```js
const activeCardHtml = winnerCard
  ? renderActiveCard(renderCard({ ...winnerCard, deckType: winnerCard.deckType || config.deckType }))
  : '';
```

## Files Changed

| File | Change |
|------|--------|
| `js/state.js` | Added `roundWinnerCard: null` |
| `js/managers/phase23-manager.js` | Save winner's card before clearing `submittedCards` |
| `js/screens/phase2-3.js` | Render card with `renderActiveCard()` above announcement |

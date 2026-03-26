[Home](Home) > [Features](Features) > Player Count Label

# Player Count Label

The player list label (e.g. "8 Players") is hidden when all players fit on screen, and appears only when the row overflows horizontally — saving space for the common case.

## Behaviour

| State | Label |
|---|---|
| All players visible (no scroll) | Hidden |
| Players overflow (row scrollable) | "N Players" shown above the row |

## Implementation

After every `showScreen` call in `js/router.js`, a `requestAnimationFrame` callback compares the `.player-list` scroll width against its client width. If content overflows, the `.player-list-container--scrollable` class is added to the container, which makes the label visible via CSS.

**Files changed:**
- `js/components/player-list.js` — label text format: `${players.length} Players`
- `css/components/player-list.css` — label hidden by default; shown via `.player-list-container--scrollable`
- `js/router.js` — overflow detection after each render

## PR

[#43 feat: show player count label only when list overflows](https://github.com/bh679/carkedit-online/pull/43)

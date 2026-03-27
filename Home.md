# CarkedIt Online Wiki

Welcome to the CarkedIt Online documentation.

## Quick Links

- [Features](Features) — All shipped features
- [Dev Dashboard](Dev-Dashboard) — Internal dev dashboard for monitoring and testing
- [Card Illustrations](Card-Illustrations) — Artwork setup and illustration keys
- [Screen Architecture](Screen-Architecture) — JS/CSS module structure
- [Roadmap](Roadmap) — Planned and in-progress work

## About

CarkedIt Online — turn-based card game web app. Local multiplayer first, online multiplayer later.

**Live:** [brennan.games/carkeditonline](https://brennan.games/carkeditonline)
**Repo:** [GitHub](https://github.com/bh679/carkedit-online)

## Recent Updates

<!-- Add entries here as features ship -->
| Date | Feature | Notes |
|---|---|---|
| 2026-03-27 | [Menu Version Footer](Menu-Version-Footer) | App version shown faded at the bottom of the main menu |
| 2026-03-27 | [Living Dead Profile — Reviewed Cards](Living-Dead-Profile-Reviewed-Cards) | Phase 2/3 reviewed screens show Living Dead name+dates; consistent flip layout; centred <3 cards |
| 2026-03-27 | [Hand Footer Buttons](Hand-Footer-Buttons) | All hand-area buttons unified into `.hand__footer` with white background |
| 2026-03-26 | [Round Winner Card](Round-Winner-Card) | Winning card shown above the winner announcement |
| 2026-03-26 | [Card Grid](Card-Grid) | Reusable card grid component for revealed & judging screens |
| 2026-03-25 | [Dev Dashboard](Dev-Dashboard) | Internal dashboard with contrib graph, commits, card tester, rate limit display, localStorage cache |
| 2026-03-24 | [Card Draw](Card-Draw) | Real shuffled cards from JSON decks; lazy load + auto-reshuffle |
| 2026-03-24 | [CSS Color System](CSS-Color-System) | 25 color tokens in `css/colors.css`; no hardcoded colors allowed elsewhere |
| 2026-03-24 | [Card Illustrations — DIE deck](Card-Illustrations) | 48 JPGs extracted from print PDF, gitignored |

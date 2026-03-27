[Home](Home) > Features

# Features

All shipped features in CarkedIt Online, newest first.

<!-- Add entries as features ship. Format: | Date | [Feature Name](Feature-Name) | Brief description | -->

| Shipped | Feature | Description |
|---|---|---|
| 2026-03-27 | [Optional Card Play & Group Modes](Advanced-Settings#optional-card-play) | Players can pass instead of playing a card; Big Group (7+) and Huge Group (10+) presets added to lobby |
| 2026-03-27 | [Living Dead Profile — Card Order](Living-Dead-Profile-Card-Order) | Profile card thumbnails reordered to LIVE → DIE → BYE; fixes inspect overlay showing wrong card |
| 2026-03-27 | [Playable Wildcards](Advanced-Settings#playable-wildcards) | Setting to allow/block wildcards being pitched in Phase 3; wildcard ownership transfers to the Living Dead when they pick one |
| 2026-03-27 | [Shared Components Refactor](Shared-Components-Refactor) | Extracted shuffle utility, phase layout wrapper, pass-phone component, lobby stepper/toggle helpers, unified card overlay, and phase 2/3 init state |
| 2026-03-27 | [Menu Version Footer](Menu-Version-Footer) | App version shown faded at the bottom of the main menu; loaded dynamically from `package.json` |
| 2026-03-27 | [Eulogy Player Count](Advanced-Settings#eulogists-per-round) | Configurable "Eulogists per Round" setting; 2-player games auto-skip picking; target count remembered across player changes |
| 2026-03-27 | [Play Card Timer](Advanced-Settings#timer) | Timer shown during card selection sub-state; master Timer toggle with Pitch Timer and Play Card Timer sub-toggles |
| 2026-03-27 | [Living Dead Profile — Reviewed Cards](Living-Dead-Profile-Reviewed-Cards) | Phase 2/3 all-submitted and revealed screens show Living Dead name+dates instead of die card; consistent card grid sizing; centred when <3 cards |
| 2026-03-27 | [Hand Footer Buttons](Hand-Footer-Buttons) | All hand-area action buttons unified into consistent `.hand__footer` subsection with white background |
| 2026-03-27 | [Scoreboard Name Visibility Fix](Scoreboard-Name-Visibility) | Player names invisible (white-on-white) on phase-complete screen fixed; consistent colour across all scoreboard contexts |
| 2026-03-26 | [Round Toggles & Wildcard Controls](Advanced-Settings#round-toggles) | LIVE/BYE/EULOGY phases can be toggled On/Off in Advanced Settings (DIE always on); Wildcards in Deck stepper (0–10, default 2); Force Wildcards mode; wildcard dealing fix |
| 2026-03-26 | [Birthday Picker](Birthday-Picker) | Month/day birthday stored per player; shown on active turn (Phase 1), when Living Dead (Phase 2/3/4), and in Lobby — score shown all other times |
| 2026-03-26 | [Hand Size Cap](Hand-Size-Cap) | Hand size capped to Math.floor(68 / playerCount); auto-clamps on player add; hint shown in lobby |
| 2026-03-26 | [Mobile-Friendly Settings Buttons](Mobile-Friendly-Settings-Buttons) | Settings stepper and header icon buttons increased to 44×44px touch targets |
| 2026-03-26 | [Advanced Settings](Advanced-Settings) | Quick/Normal one-tap mode toggle (1 or 2 rounds); collapsible panel to set Rounds (1–10) and Cards in Hand (1–68); live time estimate and flavour text per round count |
| 2026-03-26 | [Active Card Layout](Active-Card-Layout) | Unified gameboard__active-card pattern for all single-card focus states; cards fill width or height whichever first (CSS container queries) |
| 2026-03-26 | [Player Count Label](Player-Count-Label) | Player list label hidden when all players fit on screen; shows "N Players" only when the row overflows |
| 2026-03-26 | [Round Winner Card](Round-Winner-Card) | Winning card displayed as active card above the round winner announcement |
| 2026-03-26 | [Hand Overlay Navigation](Hand-Overlay-Navigation) | ‹ › arrows in the card inspect overlay to browse the hand; selected card protrudes from the fan |
| 2026-03-26 | [Card Grid](Card-Grid) | Reusable 2-column card grid component — used for revealed and judging screens in Phase 2/3; replaces overlapping scatter layout |
| 2026-03-25 | [Remove Player](Remove-Player) | Tap a player chip in the Lobby to reveal a red ✕ button; tap ✕ to remove that player |
| 2026-03-25 | [Dev Dashboard](Dev-Dashboard) | Internal dashboard with contribution graph, multi-repo commits, card tester, color palette, wiki updates, todo board, rate limit display, and localStorage caching |
| 2026-03-24 | [Card Draw](Card-Draw) | Cards drawn from real shuffled JSON decks; Fisher-Yates shuffle with lazy load and auto-reshuffle on exhaustion |
| 2026-03-24 | [CSS Color System](CSS-Color-System) | All 25 game colors centralised in `css/colors.css`; no hardcoded values in any other CSS file |
| 2026-03-24 | [Card Illustrations — LIVE deck](Card-Illustrations) | 68 JPG card images extracted from print PDF, named by `illustrationKey`, gitignored |
| 2026-03-24 | [Card Illustrations — DIE deck](Card-Illustrations) | 48 JPG card images extracted from print PDF, named by `illustrationKey`, gitignored |

[Home](Home) > [Features](Features) > Dev Dashboard

# Dev Dashboard

Internal development dashboard for monitoring project activity and testing game components.

**File:** `dev-dashboard.html`
**URL:** `/dev-dashboard.html`

## Sections

### Contribution Graph
- Heatmap of daily commits across all 5 project repos
- Shows last 2 months (9 weeks)
- Hover cells to see commit count and date
- Repos: carkedit-online, carkedit-api, CarkedIt, carkedit-client, fill-in-the-blank

### Recent Commits
- Merged commit list from all 5 repos, sorted by date
- Color-coded SHA and repo badge per repo
- Outdated repos (client, fill-in-the-blank) shown at reduced opacity
- Click to expand file changes; link to commit on GitHub
- "Show More" loads additional commits; "View on GitHub" always visible

### Design Docs Viewer
- Toggle buttons for gamedesign.md, gamerules.md, visualstyle.md
- Fetches and displays raw markdown content
- Link to each file on GitHub

### Mini Card Tester
- Deck selector (DIE / LIVE / BYE)
- Tap card to advance; cross-deck navigation at end
- Link to full card-test.html

### Color Palette
- All CSS custom properties grouped by category
- Live-sampled from computed styles
- Link to color-demo.html

### Wiki Updates
- Recent wiki edit events from GitHub Events API
- Click to expand: shows heading outline or first 75 words
- Direct link to each wiki page

### To-Do Board
- Open issues from GitHub, sorted by last updated
- Labels shown as colored pills
- Link to GitHub Projects board

## Rate Limit Display

Shows `API: X/60 · resets HH:MM` next to the Refresh button. Turns red when remaining requests drop to 10 or below.

## localStorage Cache

All GitHub API data is persisted to localStorage. On page load, cached data renders instantly with a "(cached Xm ago)" label while fresh data loads in the background. If the API is rate-limited (403), cached data is shown as fallback.

## Authentication

Unauthenticated: 60 requests/hour (shared across all GitHub API consumers on the same IP).

To use authenticated mode (5,000 req/hr), append a GitHub personal access token:

```
/dev-dashboard.html?token=ghp_YOUR_TOKEN
```

The token is stored in `sessionStorage` for the duration of the browser session.

## Technical Details

- **Files:** `dev-dashboard.html`, `js/dev-dashboard.js`, `css/dev-dashboard.css`
- **Dependencies:** `js/data/cardTypes.js`, `js/components/card.js`, `css/base.css`, `css/components/card.css`
- **API calls on load:** ~11 (5 commit fetches + 5 contrib fetches + 1 events + 1 issues)
- **Cache:** sessionStorage (5-min TTL for API responses) + localStorage (persistent fallback)

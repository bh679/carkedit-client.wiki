[Home](Home) > [Features](Features) > Menu Version Footer

# Menu Version Footer

The main menu screen displays the current app version number (`v1.04.0000`) faded at the bottom of the screen, giving players and testers a quick way to confirm which build they're on.

## Behaviour

The version label is:
- Positioned absolutely at the bottom of the menu screen
- Styled with `--color-text-muted` at 40% opacity — subtle but readable
- Loaded dynamically from `package.json` via `fetch` so it stays in sync with the version field automatically

## Implementation

After rendering the menu screen, `js/router.js` fetches `package.json` and populates a `<p id="menu-version">` element injected by the menu template.

**Files changed:**
- `js/screens/menu.js` — added `<p class="menu__version" id="menu-version"></p>` after `.menu__actions`
- `css/screens/menu.css` — added `.menu__version` styles (absolute position, `--color-text-muted`, 0.4 opacity); added `position: relative` to `.screen--menu`
- `js/router.js` — fetch `package.json` and set `#menu-version` text after menu render

## PR

[#72 feat: show version number faded in menu footer](https://github.com/bh679/carkedit-online/pull/72)

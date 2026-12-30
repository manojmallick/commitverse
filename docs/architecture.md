# Commitverse architecture

Commitverse is intentionally one offline `index.html`. It uses semantic HTML, inline CSS, plain JavaScript and Canvas. No framework, server, font service or network request is required.

## State and storage

The authoritative state uses the exact `commitverse.v1` localStorage key and version 1 shape:

- `version`
- `goals[]`, each with `id`, `title`, three `steps[]` and `wins[]`
- `activeGoalId`
- `game.bestScore`
- `game.lastPattern[]`, with normalized catch `x` and `y`
- `card.name`
- `card.edition2027`

UI-only preferences use a separate `commitverse.prefs.v1` key. `validState` applies limits for 500 planets, 10,000 wins per planet and 10,000 pattern points before imports mutate live state.

## Event flow

`render` refreshes the active planet, plan, journal, prompt and card controls. Goal creation, step edits, win edits/removal and card changes call `persist`. Navigation is handled by `showView`, which also stops an active game when leaving the arcade.

The game uses a single elapsed-time interval. `startGame` resets only the current attempt, `tick` checks the deadline and `finishGame` saves a completed pattern and best score. Exit, skip, navigation and page hiding call `stopGame`. Catch positions are normalized against the board and are stored only in `game.lastPattern`; they never touch goal wins.

## Drawing

The exact supplied `sky.png` is embedded once and reused by `drawSky` for the viewport background and `drawCard` for the 1080 × 1350 portrait crop. `drawFourPoint` places earned gold stars from two stable hash coordinates derived from goal and win IDs. A pointer-free `winStars` canvas overlays the scene for active-goal stars. Removing an earlier win therefore does not move later stars. Decorative stars in the supplied landscape are separate from real wins.

`drawCard` draws the preview directly to the 1080 × 1350 canvas. `drawCardDownload` exports that same canvas as `commitverse-card.png`. Card content includes only the selected goal title, optional name, real win count, 2027 option and optionally the saved game constellation. Steps and journal text are never drawn.

## Backups

`exportJson` writes the existing `{ version, exportedAt, state }` envelope. `validateImport` runs before `pendingImport` can replace state. Cancel and failure clear pending data. Invalid or unreadable saves remain untouched and the interface continues in memory with an honest storage warning.

## Editing guide

- Palette and core visual tokens: the `:root` block near the top of `index.html`.
- Seasonal welcome: `renderWelcome` and the New Year welcome setting.
- Layout breakpoints: the responsive `@media` rules.
- Artwork: `drawSky`, `drawPlanetScene`, `drawCliffScene` and `drawFourPoint`.
- Card composition: `drawCard`.
- Backup contract: `validState`, `exportJson` and `validateImport`.
- Screenshots: `docs/images/desktop.png`, `mobile.png` and `card.png`.

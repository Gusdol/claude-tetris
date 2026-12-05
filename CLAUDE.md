# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

No build, lint, package manager, or test suite. Plain static files, vanilla JS, no dependencies.

- Run: open `index.html` directly, or serve the folder (`python3 -m http.server 8000`, `npx serve .`). Use a server if browser blocks local file loading.
- Test: none exists. Verify manually in a browser; there is no way to run a single test.

## Architecture

Three files, no modules. `index.html` loads `style.css` and a single `<script src="game.js">` at the end of `<body>`. All game logic lives in `game.js`, which on load calls `showStartScreen()` (the `#start-overlay` with the records table); the **Jugar** button calls `init()` to start the first game.

- **State** is a set of module-level `let` variables in `game.js`: `board` (ROWS × COLS matrix, `0` = empty, `1–7` = color index), `current` / `next` (`{type, shape, x, y}`), `score`, `lines`, `level`, `dropInterval`, `paused`, `gameOver`, plus the timing fields `lastTime`, `dropAccum`, `animId`.
- **Piece definitions** are `PIECES` (matrices where each non-zero cell is also the color index into `COLORS`). `randomPiece()` picks types 1–7 uniformly; there is no bag randomizer.
- **Frame loop**: `loop(ts)` runs via `requestAnimationFrame`, accumulates `dt` into `dropAccum`, and on each `dropInterval` either moves the piece down or calls `lockPiece()`. Then it calls `draw()`, which repaints everything from scratch each frame.
- **Lock sequence**: `lockPiece()` → `merge()` (write piece into `board`) → `clearLines()` (remove full rows, update score/level/speed, refresh HUD) → `spawn()` (promote `next` to `current`, generate new `next`, call `endGame()` if it collides immediately).
- **Input** is one `keydown` listener. `KeyP` toggles pause and is handled before the pause/game-over guard; all other keys are ignored while paused or game over. Movement and rotation are checked with `collide()` before applying. Hard drop and soft drop call the same lock path as the loop.
- **Rotation** (`tryRotate`) rotates the matrix clockwise via `rotateCW` and tries horizontal kicks `[0, -1, 1, -2, 2]`; the first non-colliding position wins, otherwise the rotation is discarded.
- **Ghost piece** is computed by `ghostY()` on every draw and drawn with low alpha. It is not stored.
- **Rendering**: two canvases. `#board` (300×600) is the playfield, drawn with `BLOCK`-sized cells; `#next-canvas` (120×120) shows the next piece with its own block size (30) in `drawNext()`.
- **Game over / pause UI**: a single `#overlay` element is shown/hidden by toggling the `hidden` class and its title/score text is set from JS. `init()` resets everything and is also the restart button handler. On game over, `endGame()` also calls `showGameOverRecords()`, which reveals `#overlay-records-section` inside `#overlay` (`init()` hides it again).
- **Records**: persisted in `localStorage` key `tetris.records` as `{ top: [{name, score, lines, date}], bestCombo, maxLines }` (top 5 by score). All access goes through `loadRecords()` / `saveRecords()` (try/catch, fall back to empty). `bestClearThisGame` (max lines in one `clearLines()` call) feeds `bestCombo`. Tables are built with DOM + `textContent` in `renderRecords()`; never use `innerHTML` for names. The `keydown` listener ignores events from `#record-name` and before the first game (`current` unset).

## Coupling to keep in mind

- Canvas size in `index.html` and the constants `COLS`, `ROWS`, `BLOCK` in `game.js` must agree. Changing one without the other breaks rendering.
- `LINE_SCORES` and the speed formula in `clearLines()` (`max(100, 1000 − (level − 1) × 90)`) are the only scoring and difficulty knobs; `init()` resets `dropInterval` to 1000 separately, so keep those two values in sync.
- UI text is in Spanish (`index.html`, overlay strings in `game.js`, and `README.md`). Keep new user-facing strings in Spanish to match.

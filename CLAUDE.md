# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

A single-page, vanilla JavaScript implementation of Tetris using the HTML5 Canvas 2D API. No build tools, no package manager, no dependencies — just three files:

- `index.html` — DOM structure: the `#board` canvas (300×600, 10×20 grid at 30px/cell), the `#next-canvas` preview (120×120), HUD elements (`#score`, `#lines`, `#level`), and the pause/game-over `#overlay`.
- `style.css` — dark/retro arcade visual theme (flexbox layout, backdrop-blur overlays).
- `game.js` — all game logic (~300 lines, single file, no modules).

## Running the game

There is no build or test step. Open directly or serve statically:

```bash
start index.html          # Windows, opens directly in default browser
python3 -m http.server 8000   # or: npx serve .
```

No lint/test/build commands exist in this repo — don't invent npm scripts or a `package.json` unless the user asks for one.

## Architecture (`game.js`)

Everything lives in module-level (`let`) state and runs as a single `requestAnimationFrame` loop — there is no framework, no classes, no event bus.

- **Board model**: `board` is a `ROWS × COLS` matrix; each cell is `0` (empty) or an integer `1–7` indexing into `COLORS`/`PIECES` (the piece type that placed it).
- **Pieces**: `PIECES` are square matrices (index 0 unused/null so type indices 1–7 match color/shape arrays directly). `current` and `next` are `{ type, shape, x, y }`. Rotation is done via `rotateCW` (transpose + reverse), not by storing rotation states.
- **Collision** (`collide(shape, ox, oy)`): checks board bounds and overlap with locked cells; used for movement, rotation, ghost projection, and spawn-blocking (game over check).
- **Wall kicks** (`tryRotate`): after rotating, tries offsets `[0, -1, 1, -2, 2]` and keeps the first that doesn't collide.
- **Locking** (`lockPiece` → `merge` + `clearLines` + `spawn`): merges the current piece into `board`, clears full rows (scanning bottom-up, re-checking the same row index after a splice via `r++`), then spawns the next piece.
- **Scoring**: `LINE_SCORES = [0, 100, 300, 500, 800]` multiplied by `level`; hard drop adds `2 × rows dropped`; soft drop adds `1` per row.
- **Leveling/speed**: `level = floor(lines / 10) + 1`; `dropInterval = max(100, 1000 - (level - 1) * 90)` ms.
- **Ghost piece** (`ghostY`): projects the current piece straight down until collision, drawn at `globalAlpha = 0.2`.
- **Game loop** (`loop(ts)`): accumulates `dt` in `dropAccum`; when it exceeds `dropInterval`, advances the piece one row or locks it; then calls `draw()` and re-requests the frame.
- **Input**: a single `keydown` listener switches on `e.code` (arrows, `Space` for hard drop, `KeyX`/`ArrowUp` for rotate, `KeyP` for pause) and calls `updateHUD()` after each action.
- **Restart**: `restartBtn` click re-runs `init()`, which resets all state and cancels/restarts the animation frame.

### Tunable constants (top of `game.js`)

`COLS`, `ROWS`, `BLOCK`, `COLORS`, `PIECES`, `LINE_SCORES`. If `COLS`/`ROWS`/`BLOCK` change, the `#board` canvas `width`/`height` in `index.html` must be updated to match (`COLS × BLOCK`, `ROWS × BLOCK`) since they aren't computed dynamically.

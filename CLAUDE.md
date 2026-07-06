# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A clone of the classic arcade game **Asteroids**, built with pure HTML5 Canvas and vanilla JavaScript (ES6+). No frameworks, no bundler, no dependencies, no build step. All game logic lives in a single file: `game.js`.

## Running & Developing

There is nothing to build or install. To run:

- Open `index.html` directly in a browser (double-click), **or**
- Serve locally: `npx serve .` then visit `http://localhost:3000`, **or**
- Use the VS Code Live Server extension (configured to port `5501` in `.vscode/settings.json`).

There is no test suite, linter, or package manager. Verify changes by loading the game in a browser and playing it.

## Architecture

Everything runs off a single `requestAnimationFrame` loop at the bottom of `game.js` (`loop`), which computes a delta time `dt` (clamped to 0.05s to survive tab stalls) and calls `update(dt)` then `draw()` each frame. **All motion is time-based (`px/s`, `rad/s`), scaled by `dt`** — never hardcode per-frame deltas.

Key structural conventions:

- **Entities are classes** (`Ship`, `Asteroid`, `Bullet`, `Particle`), each with `update(dt)` and `draw()`. New entity types should follow this same shape and be stored in a module-level array.
- **Removal via `dead` flag**: entities set `this.dead = true`; `update()` filters them out each frame (`arr = arr.filter(e => !e.dead)`). Don't splice during iteration.
- **Global mutable game state** lives in module-level `let` bindings near the middle of the file: `ship, bullets, asteroids, particles, score, lives, level, state, deadTimer`. `initGame()` and `nextLevel()` reset these.
- **State machine** is the `state` string: `'playing' | 'dead' | 'gameover'`. `update()` branches on it early (dead = respawn countdown, gameover = wait for Space to restart).
- **Toroidal space**: positions wrap with the `wrap(v, max)` helper. Screen is a fixed `W=800 × H=600` (also set as canvas attributes in `index.html` — keep them in sync).

Input handling (top of file): `keys` tracks held keys; `pressed(code)` is edge-triggered (consumes a single keypress, used for shooting and restart). Arrow/Space defaults are `preventDefault`ed.

Asteroid design: three sizes indexed 1–3, driven by parallel lookup arrays `RADII`, `SPEEDS`, `POINTS` (index 0 is an unused placeholder). `split()` spawns two asteroids one size smaller; size 1 splits into nothing. Each asteroid generates an irregular polygon in its constructor.

## Notes

- The README lists power-ups and special asteroid types (e.g. "estrella fugaz") as features — these are **not implemented** in the current `game.js`. Treat the README's feature list as aspirational, not authoritative.
- UI text and code comments are in Spanish; match that convention.

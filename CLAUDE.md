# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) and other AI assistants when working in this repository.

## Project Overview

`testingapp` is a **single-file, zero-dependency browser game**: a classic 75-ball Bingo implementation. The entire application — markup, styling, and game logic — lives in one file, `index.html`. There is no build step, no package manager, no framework, and no backend. Open the file in a browser and it runs.

## Repository Structure

```
.
└── index.html    # The complete application: HTML + inline CSS + vanilla JS
```

> Note: The game source (`index.html`) is developed on the `claude/general-session-UdBdk` branch. This `CLAUDE.md` documents that application. If you don't see `index.html` on your current branch, it lives on the source branch above.

## Running & Testing

There is no toolchain. To run or test:

- **Run:** Open `index.html` directly in any modern browser (`file://` works — no server required), or serve it with `python3 -m http.server` and visit `http://localhost:8000`.
- **Test:** Testing is manual/visual. Verify the core flows by hand:
  1. Page loads showing a 5×5 board with `B I N G O` headers and a `FREE` center cell pre-marked.
  2. "Call Number" reveals a `LETTER-number` (e.g. `G-52`) and appends it to the "Called:" list.
  3. Clicking a board cell only marks it if that number has already been called; clicking again unmarks it.
  4. Completing any row, column, or diagonal triggers the "BINGO! You win!" message and disables calling.
  5. "New Game" reshuffles the board and resets all state.

## Architecture & Code Conventions

Everything is in `index.html`, organized as three sections in one file:

1. **`<style>`** — All CSS, using a fixed dark palette (`#1a1a2e` background, accent colors `#ef476f`, `#06d6a0`, `#ffd166`). Layout is CSS grid (`.board` is `repeat(5, 64px)`). Keep styling inline in this block; do not introduce external stylesheets.
2. **`<body>`** — A small static skeleton; the board grid is generated dynamically by JS, not authored in HTML.
3. **`<script>`** — Vanilla JS (no modules, no libraries). All game logic.

### Key constants & data model

- `LETTERS = ['B','I','N','G','O']` and `RANGES` map each column letter to its number range (`B:1–15, I:16–30, N:31–45, G:46–60, O:61–75`).
- **State is module-level (top-of-script) variables**, not a class or store:
  - `board` — `5×5` grid indexed **`board[col][row]`** (column-major).
  - `marked` — parallel `5×5` boolean grid, also **`[col][row]`**.
  - `calledSet` (Set of called numbers), `callOrder` (array, call sequence), `pool` (remaining shuffled numbers), `won` (boolean).

### Conventions to follow

- **Indexing is column-major: always `board[col][row]` / `marked[col][row]`.** This is easy to get backwards — match the existing order.
- The **center cell (row 2, col 2) is the FREE space**: pre-marked, rendered with the `free` class, and not clickable.
- **`render()` rebuilds the entire board DOM** from state on every change (clears `boardEl.innerHTML` and re-appends). State changes should be followed by a `render()` call rather than surgical DOM mutation — keep this pattern.
- Shuffling uses `array.sort(() => Math.random() - 0.5)` (used for both column picks and the call `pool`).
- Naming: DOM element references use the `El` suffix (`boardEl`, `statusEl`, `currentEl`, `calledEl`); buttons use `Btn` (`callBtn`, `resetBtn`).
- Win detection (`checkWin`) covers all 5 rows, 5 columns, and both diagonals.
- Keep the project **dependency-free and single-file.** Do not add a framework, bundler, or `package.json` unless explicitly asked.

## Git & Contribution Notes

- Develop changes on the branch you've been assigned for the task; do not push to other branches without explicit permission.
- Commit messages should be short and descriptive (e.g. the existing history: `Add single-file browser bingo game`).
- Do not open a pull request unless explicitly requested.

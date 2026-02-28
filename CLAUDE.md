# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a single-file browser-based Tic Tac Toe game. The entire application lives in `tictactoe.html` — HTML structure, CSS styles, and JavaScript game logic are all inline in that one file.

## Running the Project

Open `tictactoe.html` directly in a browser. No build step, no dependencies, no server required.

## Architecture

Everything is in `tictactoe.html`:

- **State**: `board` (9-element array), `current` (active player `'X'`/`'O'`), `gameOver` (boolean), `scores` (object tracking X/O/Draw counts)
- **Win detection**: `checkWin()` checks `board` against the 8 hardcoded winning combos in `WINS`
- **UI**: Cell clicks drive all game logic; `reset()` clears board state and removes CSS classes without touching scores
- **Scoring**: Persists across games within the same page session (no localStorage)

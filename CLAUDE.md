# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

A single-file Pomodoro Timer web app (`pomodoro.html`) — vanilla HTML/CSS/JS with no dependencies, no build system, and no package manager. Open the file directly in a browser to run.

## How to run

```
start pomodoro.html
```

Or open `pomodoro.html` in any modern browser. No server or build step needed.

## Architecture

All code lives in one file with three inline blocks:

- **CSS** — Custom properties for theming (work=red, short break=green, long break=blue), dark mode color scheme, responsive breakpoint at 400px.
- **HTML** — SVG circular progress ring (radius 136px, circumference ≈ 854.5), mode tabs, controls (start/pause/reset/skip), collapsible settings panel.
- **JS** — `setInterval`-driven countdown timer. Core state: `mode` (work/short/long), `timeLeft`, `totalTime`, `isRunning`, `isPaused`, `sessionNum`. The `autoNext()` function encodes the Pomodoro rule: after N work sessions (default 4), trigger a long break; otherwise short break; after any break, return to work.

SVG progress ring updates via `stroke-dashoffset = CIRCUMFERENCE * (1 - timeLeft/totalTime)`. The SVG is rotated -90° so progress starts from 12 o'clock.

Audio uses Web Audio API `OscillatorNode` (no external files). Desktop notifications use the `Notification` API.

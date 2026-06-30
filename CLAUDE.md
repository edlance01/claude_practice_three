# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project purpose

A minimal Vite + React app intended for use as a Claude Code tutorial sandbox. It is a stock `create-vite` scaffold (react template, JS not TS) — keep changes small and easy to follow when extending it for tutorial purposes.

## Commands

```bash
npm install      # install dependencies
npm run dev      # start Vite dev server with HMR
npm run build    # production build to dist/
npm run preview  # preview the production build locally
npm run lint     # lint with Oxlint
```

There is no test suite configured in this project.

## Architecture

- Entry point is `src/main.jsx`, which mounts `<App />` from `src/App.jsx` into `#root` (defined in `index.html`).
- `src/App.jsx` is currently the only component — all UI lives in this single file with styles in `src/App.css` and `src/index.css`.
- Static assets referenced directly (logos, hero image) live in `src/assets/`; files served as-is (favicon, sprite-sheet icons referenced via `<use href="/icons.svg#...">`) live in `public/`.
- Linting uses Oxlint (not ESLint) configured in `.oxlintrc.json`, with the `react` and `oxc` plugins enabled.
- No backend, routing, or state management library is present — this is intentionally a blank slate for tutorial exercises.

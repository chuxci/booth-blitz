# Booth Blitz

A 45-second event-booth mini game that runs in any modern browser — no install, touch and mouse friendly, made for a big screen and a queue of players.

## How to play
1. **Round 1 — Reaction (23s):** Targets pop up at random. Tap them fast: quicker hits score more, and streaks raise your combo multiplier (up to ×8). Missed targets reset the combo.
2. **Round 2 — Memory (22s):** Match 8 pairs of original icons before the clock runs out. Each pair scores 80 × combo.
3. **Results:** Final score, a shareable one-liner, and a local top-5 leaderboard (stored in the browser only).

## Run it
Open `index.html` in a browser, or serve the folder with any static host. No build step, no dependencies, no network calls.

## Why it fits an event booth
- One full game is exactly 45 seconds — short enough for a line, long enough to feel competitive.
- Zero setup: one HTML file, works offline, scales from phone to booth display.
- Original name, art (emoji/CSS only) and mechanics; no third-party game IP.

## Methodology
Designed around booth constraints first (session length, readability at distance, touch targets ≥54px), then implemented as dependency-free HTML/CSS/JS so it can be hosted anywhere and audited easily. Scoring rewards speed and streaks rather than luck; the memory round reuses the combo earned in round 1 so both rounds matter.

Developed with JetBrains tooling (see `.idea/`), with an AI-assisted workflow documented in `AI_SHOWCASE.md`.

## License
MIT — see `LICENSE`.

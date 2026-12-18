# Blackjack Counting Sim

A browser-based blackjack card-counting simulator, part of [Hexcast](https://jacksonmartinks.github.io/).

- **Simulator** – set table rules, a count, a bet ramp and table play (play all, sit out, back-count, no mid-shoe entry, 2 spots), then run Monte Carlo shoes. Every run's bankroll path is drawn faintly, with the average and ±1σ/±2σ bands. Reports EV/hr, win rate, risk of ruin, DI/SCORE, N0 and edge by true count.
- **Play** – a dealt game on a drawn table (shoe or hand-held deck, discard tray) that grades your basic strategy, index plays, insurance, bet sizing against your ramp, and optional count checks.
- **Strategy** – combinatorial-analysis strategy for the selected rules: basic strategy chart with index plays (computed, or the Illustrious 18 / Fab 4), EV of every move against every dealer upcard, and the margin of the best move over the next best, at any true count.
- **Bet ramp** – measures edge and variance by true count, then solves for the ramp that maximizes EV at a target risk of ruin under table limits.
- **Compare** – saved runs side by side.

Everything runs client-side in one `index.html` (simulations run in Web Workers). Settings and saved comparisons are stored in the browser's localStorage.

## Deploy (GitHub Pages)

1. Create a public repo named `blackjack-counting-simulator`.
2. Upload every file in this folder to the repo root and commit.
3. Settings → Pages → Build and deployment → Source: **Deploy from a branch**, Branch: **main**, folder **/ (root)** → Save.
4. After a minute or so the site is live at `https://jacksonmartinks.github.io/blackjack-counting-simulator/`.

To run it locally, just open `index.html` in a browser.

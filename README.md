# topgame

Two self-contained browser games, built from scratch — no engine, no asset pipeline, no dependencies beyond what loads over HTTPS.

- **[Overclock](./overclock/)** — a roguelike circuit-scoring deckbuilder. Place chips on a grid, chain and multiply your way past an exponentially rising Firewall, with a daily-seeded challenge and shared leaderboard.
- **[Gridlock](./gridlock/)** — an open-world low-poly night-city sandbox. Drive, get out and fight, trigger a wanted system, chase endlessly-spawning jobs.

Each game is a single `index.html` file — open it directly in a browser, no build step. See each game's own README for how it works and how it's tuned.

## Deploying

This repo is plain static HTML (`index.html`, `overclock/index.html`, `gridlock/index.html`) — any static host works. On Vercel, import this repo with no framework preset and it deploys as-is.

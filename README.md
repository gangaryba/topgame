# topgame — two browser games, built from scratch

Two self-contained browser games by [Makak Studio](https://www.makakstudio.com): no engine, no asset pipeline, no build step, no dependencies beyond a couple of things loaded over HTTPS. Open-sourced under MIT — see [`LICENSE`](./LICENSE).

- **[Overclock](./overclock/)** — a roguelike circuit-scoring deckbuilder. Place chips on a grid, chain and multiply your way past an exponentially rising Firewall, with a daily-seeded challenge.
- **[Gridlock](./gridlock/)** — an open-world low-poly night-city sandbox. Drive, get out and fight, trigger a wanted system, chase endlessly-spawning jobs.

Each game is a single `index.html` file. Clone the repo, open it in a browser, play. Each game's own README explains its design and how it's tuned.

## Why we're open-sourcing these

These are prototypes, not products — tech demos we built to explore genres and push what a browser game can do, separate from Makak Studio's actual games ([Highland Command](https://www.highlandcommand.com), a real-time strategy game, and Last Caravan, a social deduction game). There's nothing proprietary in them worth keeping closed, and open code is worth more to us as a portfolio piece than as a secret.

### What this can help other people do

- **Clone a working, non-trivial browser game and learn from a complete example**, not a toy. Overclock's deterministic RNG, scoring resolution order, and meta-progression loop; Gridlock's physics, AI steering, wanted-level system, and procedural city generation are all here in full, in plain JS, with nothing hidden behind a framework or a bundler.
- **Fork either one as a starting point.** Change the chip set, the city layout, the mission types, the difficulty curve — every tunable constant is called out in each game's README under "Design notes."
- **Reuse the daily-seeded-challenge pattern** (`mulberry32` + a string hash of today's UTC date) — the same mechanic behind Wordle and Balatro's daily runs, in about 15 lines, with no server.
- **Reuse the camera-convention writeup in Gridlock's README** — a real bug (Three.js's default -Z-forward camera vs. this project's +Z-forward object convention) that was invisible in code review and only caught by actually running the game in a real browser. Worth reading if you're shipping anything with a first-person camera in Three.js.
- **Host either one for free, anywhere.** No server, no database, no API keys — a static file host is the entire deployment.

### What's good about them

- **Zero install friction.** No engine, no npm install, no build step — the entire game is one HTML file. Open it and you're playing.
- **Genre-accurate in a weekend-project footprint.** Overclock targets the specific four-part pattern behind recent breakout indie hits (tiny ruleset → deep combos, sub-10-minute runs, an escalating stakes curve, a reason to compare scores) rather than generically copying one game. Gridlock isolates the one mechanic that makes GTA-likes compelling — freedom to choose your own verb in one continuous world — instead of attempting (and failing at) AAA scope.
- **Genuinely offline-capable.** Everything - gameplay, meta-progression, local high scores - runs via `localStorage` with no network calls after the page loads its fonts (and, for Gridlock, Three.js).
- **No dead ends.** Both games have a real difficulty curve, a reason to replay, and an actual ending state (Overclock: breach the core or get cut off at an ante; Gridlock: an open loop of races/hits/deliveries with consequences that scale).

### What this shows about Makak Studio

- **We ship across genres fast.** A 2D grid-based roguelike deckbuilder and a 3D open-world action sandbox, built independently, both playable and polished in a browser with no install — that's range, not a one-trick build.
- **We test for real, not just in code review.** The Gridlock camera bug is the clearest example: it would have silently broken on-foot aiming for every player, passed a visual skim of the diff, and was only caught by running the actual shipped build in a real browser and checking where a shot actually landed versus where the movement math said "forward" was. That's our default way of working, not an exception.
- **We sweat the fundamentals, not just the fun part.** Both games ship with correct document structure, meta tags, Open Graph/Twitter cards, canonical URLs, and schema.org data — the unglamorous production details that separate a demo from a real release.
- **We know when to cut scope and when not to.** Overclock's leaderboard originally piggybacked on a platform-specific capability that only worked in one hosting context; we pulled it rather than ship a feature that would silently fail for most players. Both games stay honest about what they are: finished, bounded prototypes, not unfinished live services.

## Deploying

This repo is plain static HTML (`index.html`, `overclock/index.html`, `gridlock/index.html`) — any static host works. On Vercel, import this repo with no framework preset and it deploys as-is.

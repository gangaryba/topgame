# Overclock

A browser roguelike deckbuilder. Play it live: **games/overclock/index.html** (open directly in any browser — no build step, no dependencies).

## Why this game

Scanning what actually sells in the current indie/mid-market landscape (Balatro, Vampire Survivors, Slay the Spire, Wordle, Among Us, Stardew Valley) turns up a consistent pattern behind the breakout hits: a **tiny rule set that produces deep emergent combos**, a **run-based loop that resets in minutes**, an **exponentially escalating stakes curve**, and a **built-in reason to compare scores with other people**. The gap in the market isn't "another card roguelike" — those are common now — it's one that nails all four of those simultaneously *and* ships in a browser with zero install friction and a real shared leaderboard, which most of the genre's imitators skip.

Overclock is built to hit that gap directly:

- **One rule set, deep combos.** Six chip types (Number, Mult, Chain, Wild, Overload, Glitch) combine on a grid where *placement* matters, not just *which cards you drew* — a spatial layer Balatro doesn't have, which is the game's actual differentiator rather than a reskin.
- **Sessions under 10 minutes**, structured as 12 antes against an exponentially rising score target ("the Firewall"), so a full run — win or lose — fits a coffee break.
- **A real meta-progression loop** (the Lab): permanent unlocks purchased with Cores earned per run, giving players a reason to come back after a loss instead of feeling done.
- **A Daily Challenge with a deterministic seed and a live, shared leaderboard** (via the Artifact `db` capability) — the Wordle/Balatro-seed mechanic that turns a solo score into something worth screenshotting and comparing, which is the single biggest lever for organic, zero-cost virality this genre has.
- **Built entirely in HTML/CSS/vanilla JS** — no engine, no asset pipeline, runs anywhere, costs nothing to host, and is trivially embeddable.

## How to play

Draw a hand of circuit chips each ante. Place every chip on the grid, then Execute:

1. **Glitch** chips transform into a copy of a random chip already on the board.
2. **Chain** chips linked orthogonally form a group scoring `(sum of bases) × group size`.
3. **Wild** chips copy their strongest orthogonal neighbour's value.
4. Everything sums to a **Base** score.
5. **Mult** chips add to a global multiplier — but only when adjacent to a scoring chip.
6. **Overload** chips (rare, single-use) multiply the *entire* total again.

Beat the ante's Firewall target to advance to the shop and buy/upgrade/remove chips from your deck. Miss it once and the run ends. Antes get exponentially harder — by ante 10+ you need genuine synergy, not just big numbers.

## Playing it

Open `games/overclock/index.html` directly in a browser — it's fully self-contained (fonts load from Google Fonts CDN over HTTPS; everything else is inline). All core gameplay, the meta-progression Lab, and local high scores work completely offline via `localStorage`.

The **live, shared Daily Challenge leaderboard** requires the Claude Artifact runtime (`window.claude` + the `db` capability), so it only appears when this page is opened through its published Claude Artifact link, not from a plain file/static host. Outside that context the game still runs end-to-end — it just tells you the leaderboard is unavailable and falls back to local-only progress.

## Design notes / balance levers

All tunable constants live near the top of the `<script>` block in `index.html`:

- `CHIP_DEFS` — every chip's base value/power/cost/rarity.
- `firewallTarget(ante)` — the difficulty curve (`18 × 1.33^(ante-1)`, rounded to the nearest 5).
- `bitsReward` / `coresReward` — in-run and meta-progression payout curves.
- `LAB_ITEMS` — the permanent unlock tree.
- `ANTE_MAX` — run length (12 antes to "breach the core").

No external game engine, no build tooling — the whole game is one HTML file so it stays easy to iterate on and easy to fork.

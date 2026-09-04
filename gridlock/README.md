# Gridlock

An open-world, low-poly night-city sandbox in the browser. Play it: **games/gridlock/index.html** (open directly — no build step, no dependencies besides Three.js, loaded from a CDN).

## Why this game

The user asked for something in the spirit of GTA, Forza, and Call of Duty — an open world to drive, a reason to fight, and a wanted/chaos system that escalates. A solo build can't approach AAA production values, but it can isolate the shared mechanic that makes that genre of game compelling: **freedom to choose your own verb** (drive, fight, or just cause trouble) inside one continuous world, with consequences that scale with how reckless you are.

Gridlock is a tight vertical slice of that fantasy:

- **Open-world driving** (Forza-flavored) — an arcade car model, a procedurally generated 9×9-block city, chase-cam, checkpoint races against the clock.
- **On-foot combat** (COD-flavored) — first-person mouse-look, hitscan shooting with headshot bonus damage, "Search & Destroy"-style hit missions against spawned hostiles.
- **Open-world chaos** (GTA-flavored) — a five-star Wanted system: run someone over or gun down a cop and the police come looking, chase you, and ram your car; stay out of their sight long enough and they call it off.
- **Endless jobs** — races, hits, and deliveries spawn continuously with on-screen and minimap markers, so there's always a next thing pulling you across the map, GTA-free-roam style.

## How to play

- **W A S D** — drive (in a vehicle) or move (on foot)
- **Mouse** — look and aim (on foot only)
- **Click** — fire (on foot); the first click after entering foot mode just acquires mouse-look
- **E** — enter / exit the vehicle (only works within a few meters of it)
- **Shift** — sprint on foot
- **Esc** — pause

Beat a Firewall... no wait, wrong game — just don't get taken down. Losing all your Condition respawns you near your car and costs 30% of your cash.

## Playing it

Open `games/gridlock/index.html` in a browser. It loads Three.js r128 from cdnjs and Barlow/Barlow Condensed from Google Fonts over HTTPS; everything else — city generation, physics, AI, audio — is inline vanilla JS, so it runs anywhere with no build step.

## Design notes / tuning knobs

Everything lives in one `<script>` block in `index.html`:

- `GRID` / `BLOCK` / `ROAD` — city size and street layout.
- `CAR` / `COP_CAR` — arcade vehicle tuning (accel, brake, top speed, turn rate).
- `EVADE_RADIUS` / `EVADE_TIME` — how long and how far you need to stay clear of cops to lose a wanted star.
- `spawnMission()` — the three job types (`race`, `hit`, `delivery`) and their rewards/time limits.
- `bumpWanted()` / `trimCops()` — the wanted-to-cop-count spawn curve.

### A bug worth knowing about (and how it was caught)

Three.js cameras face **-Z** by default; every other object in this game (cars, humanoids) was built around a **+Z-forward** convention consistent with its own mesh geometry. Setting the first-person camera's `rotation.y` directly to the movement yaw therefore pointed the camera exactly opposite to the direction "forward" actually walks you — invisible in code review, and it would have made on-foot movement and aiming feel completely broken for every player. It was only caught by actually running the game in a real (headless, software-rendered) browser against the exact Three.js build being shipped and firing a shot at a target placed directly "in front" per the movement math — the miss traced straight back to the camera-vs-movement convention mismatch. Fixed with a one-line `+ Math.PI` offset isolated to the on-foot camera branch; the third-person chase camera (which uses `camera.lookAt(...)` instead of a raw rotation assignment) was unaffected.

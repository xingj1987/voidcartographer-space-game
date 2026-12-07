# VOIDCARTOGRAPHER — Deep Space Survey

[![make.fun](https://make.fun/badge/best-space-exploration-game-20261204-1200.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200)
[![rank](https://make.fun/badge/best-space-exploration-game-20261204-1200/xingj1987/voidcartographer-space-game/rank.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200)
[![reward](https://make.fun/badge/best-space-exploration-game-20261204-1200/xingj1987/voidcartographer-space-game/reward.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200)


A keyboard-and-mouse space exploration game. The year is 2187 and you are
the lone survey pilot charting the Kestrel Reach: a seeded 6400×4800
region holding 26 worlds, 3 stations, asteroid fields and five anomalies
that no chart has ever named. You have a 12-minute survey window — every
anomaly you chart buys back 45 seconds.

Open `game/index.html` in desktop Chrome (or run `node serve.ts` and visit
http://localhost:8080). The game is one self-contained HTML file: canvas
art, WebAudio sound, zero network requests, zero image assets.

## How to play

- **Fly**: WASD / arrow keys thrust, Shift boosts (burns fuel faster).
  Click anywhere — or press T for the nearest uncharted world — to set a
  waypoint and let the autopilot fly it. Mouse wheel zooms.
- **Discover**: worlds appear on your minimap once they enter sensor
  range. Undiscovered space stays dark: the map is earned, not given.
- **Scan (hold E)** a world to catalog it. Scanning banks survey data
  whose value scales with the world's type and richness.
- **Probe (F)** a scanned world for a cargo sample — worth more than raw
  data, but cargo space is limited.
- **Scoop (hold G)** beside a gas giant to refill fuel for free, at the
  cost of hull wear from the upper atmosphere.
- **EMP (Space)** clears nearby asteroids and rogue drones on a cooldown.
- **Dock (E at a station)** to sell data and samples, refuel, repair, and
  buy upgrades across six lines: Ion Engine, Fuel Tank, Deep Scanner,
  Cargo Bay, Hull Plating, Probe Array (three marks each). The first
  station visit is a real choice: fuel security, scanner range, or cargo.
- **Events** interrupt any route: distress rescues, derelict salvage,
  rogue drones, solar flares, relay bounties, and an emergency tow home
  if you strand yourself with the credits to pay for it.

**Win** by cataloging at least 15 worlds, charting all 5 anomalies, and
docking back at Helios Home Station. **Lose** if your hull reaches zero,
you strand without tow money, or the survey window closes. Your score and
rank (D Drifter up to S Master Cartographer) persist as a local best.

P / Esc pauses, M mutes. Everything you find is written into the
discovery log on screen.

## Design notes

The loop is discover → scan → probe → trade → upgrade → push deeper,
with fuel as the soft leash and the clock as the hard one. Anomalies sit
far from home on purpose: reaching them demands either a bigger tank, a
gas-giant scoop route, or a station hop, and each one refunds time so
bold routes pay. Prices are tuned so the first dock forces a genuine
trade-off instead of buying everything. The world is generated from a
seed (mulberry32) — a new survey after each run rolls a fresh Reach,
while `?seed=<n>` reproduces a specific one. Planets are gradient-shaded
with seeded surface detail, rings and terminator shading over a
three-layer parallax starfield and nebula backdrop, all drawn per frame;
sound is synthesized live (engine hum tracks speed, scan pings, dock
chimes, EMP discharge).

## Entry layout

- `game/index.html` — the whole game, static and offline.
- `main.ts` — copies `game/` and `screenshots/` to `/output` and writes
  `/output/dossier.json` via `buildDossier` from
  `vendor/makefun-game.ts` (kit library, copied unchanged).
- `screenshots/` — four real renders of the running game in headless
  Chrome (deterministic `?shot=` staging), first by name is the cover.

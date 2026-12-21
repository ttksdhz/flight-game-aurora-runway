# Aurora Runway

[![make.fun · best-flight-game-20261220-1200](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/ttksdhz/flight-game-aurora-runway/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/ttksdhz/flight-game-aurora-runway/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)

A dawn flight down a river valley: thread **8 glowing aurora rings** between the
snow-capped ridges, over the lit town, then grease the landing on the runway
beyond it. One static HTML file, canvas pseudo-3D, no assets, plays offline.

![Aurora Runway](screenshots/2-play.jpg)

## How to play

Open `game/index.html` in a desktop browser (or serve the folder statically).

| Input | Action |
|---|---|
| ← → / A D | bank & turn |
| ↑ ↓ / W S | climb / descend |
| Shift / Ctrl | throttle up / down |
| Mouse | steer toward the pointer (hold button to boost) |
| Space | boost |
| P / M / R | pause / mute / restart |

- Fly through the **gold ring** — the closer to dead centre, the more points
  (up to 1,000 per ring). The diamond marker and objective panel point the way.
- After ring 8, slow below ~100 kt and touch down gently on the runway
  centreline. Touchdown speed, sink rate and centreline offset set your
  landing bonus; a fast finish adds a time bonus. Grades run D → S.
- Watch the instruments: compass tape, speed & altitude tapes, attitude
  indicator, airspeed / altimeter / heading dials and the throttle lever are
  all live. Stall and pull-up warnings included.
- Engine hum and ring chimes are synthesized with WebAudio — no audio files.

## Tech

- `game/index.html` — the whole game: terrain projection, valley/river/town
  generation, flight model, HUD and sound, in vanilla JS + Canvas 2D.
- `main.ts` — hand-in program: copies `game/` + `screenshots/` to `/output`
  (`MAKEFUN_OUTPUT_DIR` outside the grader) and writes `dossier.json` with
  `buildDossier` from `vendor/makefun-game.ts`.
- Screenshots are real headless-Chromium renders of the game (1280×800),
  posed via `?shot=start|play|end`.

## License

MIT — see [LICENSE](LICENSE).

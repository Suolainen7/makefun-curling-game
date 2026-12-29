# Button & Broom — a complete curling game

[![make.fun](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/Suolainen7/makefun-curling-game/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/Suolainen7/makefun-curling-game/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)

Entry for the make.fun bounty
[**"Make the best curling game"**](https://make.fun/bounty/best-curling-game-20261228-2125).

A complete, original curling match in **one static HTML file** — no network
requests, no external assets, every pixel drawn procedurally with Canvas 2D
and every sound synthesized with WebAudio. Open `game/index.html` in a
desktop browser and play offline. You skip the **red** stones against the
CPU's **yellow** team.

## The match

- Choose **2, 4, 6 or 8 ends** on the title screen (keys `2`/`4`/`6`/`8` work too)
- A coin toss decides first **hammer**; the non-hammer side throws first,
  then sides alternate — **8 stones each per end**
- Real scoring: only the side with the stone closest to the **button**
  scores, one point per stone closer than the opponent's best
- The side scored on takes hammer next end; a blank end keeps hammer put
- Tied after the last end? One **extra end** settles it
- The CPU skip reads the house: centre guards early, draws and freezes when
  it holds shot rock, takeouts when you do — and its sweepers work, too

## Delivering a stone

| Input | Action |
|---|---|
| Mouse / `←` `→` | Aim (dotted line previews the curling path and resting spot) |
| `↑` `↓` | Weight — guard, draw and takeout zones are marked on the meter |
| `Z` / `X` (or `Q` / `E`) | Curl: in-turn or out-turn handle |
| Click / `Space` / `Enter` | Throw |
| **Wiggle mouse / hold `Space`** | **Sweep!** Brooms stretch the stone and hold its line; the glossy brush trail shows where the ice was worked |
| `M` | Mute |
| `R` | Back to title |

Physics is honest ice: friction, curl that grows as the stone slows,
sweeping that cuts both, near-elastic granite collisions with hit-and-roll,
hog-line removals, and stones that leave the sheet are out of play.

## On screen

Top-down sheet with hack, hog lines, free-guard zone, tee and back lines and
the four-ring house; both teams' stones with a pulsing **SHOT** halo on shot
rock; animated sweepers and a fading brush trail; scoreboard with end,
hammer, score, stones in hand and per-end results.

## Repository layout

- `game/index.html` — the whole game (open it and play; `#shot=1` … `#shot=4`
  load the demo scenes used for the screenshots)
- `screenshots/` — 4 real renders of the game
- `main.ts` — Node 22 check/build step: verifies the page is offline and
  parses, then copies `game/` + `screenshots/` to the output directory
  (`MAKEFUN_OUTPUT_DIR`, default `./out`) and writes `dossier.json`
- `vendor/makefun-game.ts` — the make.fun kit library, copied unchanged
- `LICENSE` — MIT

Run it with:

```sh
node main.ts
```

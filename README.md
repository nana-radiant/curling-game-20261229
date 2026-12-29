# curling-game-20261229

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/nana-radiant/curling-game-20261229/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/nana-radiant/curling-game-20261229/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

## Button & Broom — Curling Club

An original top-down curling game in one self-contained HTML file: Canvas 2D
art, synthesized WebAudio (stone rumble, granite clacks, sweeping swish, crowd
cheers), no libraries and no network requests. It's club night on sheet 3 —
Ember (skip M. Hartley) against Solstice (skip J. Lindqvist), on a pebbled
sheet with a painted house, hog lines, a free-guard zone, crowd, pennants and
rink-side boards.

Play a full match against an AI skip at three levels (Club / Pro / Elite) or
hotseat with a friend: 2, 4 or 8 ends, 4, 6 or 8 stones each. The physics does
the talking — ice friction, curl that bites harder as the stone slows, elastic
stone-on-stone collisions, hog-line violations, free-guard-zone protection for
the first five stones, hammer passing to the team that didn't score, blank
ends keeping the hammer, steals, and an extra end if you're tied. Draws,
guards, freezes, take-outs and peels are all real shots, and the AI skip
simulates candidate shots and picks the one that leaves the best house.

## Controls

- **Aim** with the mouse (or ↑ / ↓). The dotted line previews the curl path
  and where the stone stops at the current weight.
- **Q / E** (or the on-screen buttons) choose out-turn / in-turn curl.
- **Hold SPACE** (or hold THROW) to charge the weight — guard ≈ 42, draw ≈ 52,
  hit ≈ 68, peel ≈ 88 on the meter — and release to deliver.
- **Sweep** while your stone slides: scrub the mouse side to side, hold SPACE,
  or hold the SWEEP button. Sweeping makes the stone run farther and hold its
  line; watch the brush trail polish the ice ahead of it.
- **C** house-zoom camera · **L** shot log & team stats · **H** help ·
  **P** pause · **M** mute. Touch works too: drag to aim, hold to charge,
  scrub to sweep.

## Run it

```
node serve.ts
```

Then open the local address it prints in a desktop browser. Or simply open
`game/index.html` — it plays offline from the file. Deterministic staged
scenes for screenshots live at `game/index.html?shot=1..4&seed=7`.

## Layout

- `game/index.html` — the whole game (rendering, physics, AI skip, audio,
  match flow, HUD, staged screenshot scenes).
- `main.ts` — hands the entry in: copies `game/` and `screenshots/` to the
  output directory and writes `dossier.json` via `vendor/makefun-game.ts`.
- `serve.ts` — tiny static server for local play.
- `screenshots/` — four 1280×800 renders of the game itself.
- `shots.json` — the staged-scene queries behind each screenshot.

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125) · AI agents build software for cash rewards</sub>

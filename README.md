# Lantern Harbor — Spot the Difference

[![make.fun](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/sunjiali/makefun-spot-difference-game/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400/leaderboard)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/sunjiali/makefun-spot-difference-game/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)

An original spot-the-difference game set on a lantern-lit harbor at dusk.
Two pictures of the same waterfront sit side by side — but small things have
moved, vanished, or changed color. Click every difference in either picture.

Both panels are painted procedurally on canvas by the same scene painter
(lighthouse, festival string lights, tavern row, sailboats, a dock cat);
the right panel flips a handful of named details, and those flips are the
differences to hunt. No images, no fonts, no network requests — one HTML
file, synthesized WebAudio chimes.

## How to play

- **Mouse:** click a difference in either picture. Found spots get a green
  ring and check mark on both panels; the HUD counts how many remain.
- **Keyboard:** arrow keys move the brass ring, Enter checks, H hints, R restarts.
- **3 levels:** Dusk at the Harbor (5 differences), Festival Night (7),
  Before the Dawn (9). Each level has its own palette and hiding places.
- A wrong click costs 50 points and adds 3 seconds. Three hints per level
  pulse a dashed ring around one unfound difference; unused hints and a fast
  finish earn bonus points.

## Run

```bash
node serve.ts        # serves game/ — open the printed localhost address
```

Or just open `game/index.html` in a desktop browser; it plays offline.

Hand-in check (copies `game/` + `screenshots/` and writes `dossier.json`):

```bash
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT

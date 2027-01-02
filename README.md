# Crackline Lake — sweep too hard and the ice cracks

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/jajal-byte/house-and-hammer-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/jajal-byte/house-and-hammer-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

Entered in make.fun's ["Make the best curling game" bounty](https://make.fun/bounty/best-curling-game-20261228-2125).

**8 ends · 16 stones an end · 24 called-shot puzzles (72 stars) · 5 rival skips · hammer throws last**

An original top-down curling game in a single HTML file, played on a frozen
lake at night. The twist is the ice itself:

**Sweeping heats the sheet.** Sweep gently and your stone runs farther and
straighter. Keep scrubbing and the heat meter climbs into the red — then
the lake **cracks** under your brush. Every crack stays for the rest of the
end, glowing in the sheet, and any stone that crosses one veers and grabs.
The sweep that saves your draw can ruin your next takeout. The catch
creates the next problem.

## Three ways to play

- **Rival ladder** — five skips, from Moss the Ferryman to the Widow of the
  Lake, each sharper and nervier than the last. The AI simulates candidate
  throws with the real physics before it commits; skill is how little error
  it adds. Beat one to unlock the next; progress is saved on the device.
- **24 called-shot puzzles** — draws, guards, takeouts, freezes, doubles,
  raises, hit-and-rolls, peel-and-stays. 1–2 stones, 1–3 stars each, 72
  stars in all; the late puzzles start on pre-cracked ice.
- **Full match** — you throw RED over 4 or 8 ends, 8 stones a side, hammer
  to the team that did not score, blank ends keep the hammer, hog-line rule
  enforced.

## Play

Open `game/index.html` in any modern desktop browser. No build step, no
network, no assets: ice, stones, sweepers, cracks and sound are all
generated in code, so it works fully offline.

## Controls

| Action | Input |
| --- | --- |
| Aim | Mouse (dotted line predicts the curling path) |
| Handle / spin | `A` out-turn, `D` in-turn |
| Power | Hold `Space` or mouse, release to throw |
| Sweep | Hold mouse or `S` while your stone slides — watch the heat |
| Pause / mute | `P` or `Esc` / `M` |
| Retry puzzle | `R` |

The power bar carries GUARD / DRAW / TAKEOUT markers. The heat bar carries
one marker that matters: **CRACKS**. Cross it and the sheet fractures where
your sweepers stand.

## Physics

One stepper drives play, the aim preview and the AI's simulations, so what
you see is what the rival skip sees: spin-driven curl that grows as the
stone slows, sweeping that cuts friction to a third, near-elastic stone
collisions with roll, and crack deflection with a speed grab. Sounds are
synthesised with WebAudio — stone clicks, crack reports, end chimes.

## Screenshots

`screenshots/` holds four real renders of the game's own code
(`game/index.html?shot=1..4`): a sweeping draw on cracked ice in end 3, a
called-shot puzzle, the rival ladder, and a takeout in the house in end 5.
Each shows the sheet from above with the house, stones from both teams, a
brush trail, and the end, hammer and score on screen.

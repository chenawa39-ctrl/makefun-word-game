[![make.fun · u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![rank](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/chenawa39-ctrl/makefun-word-game/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![reward](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/chenawa39-ctrl/makefun-word-game/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)

# SPELLWORM — eat the word, in order

A word game about spelling under pressure. Steer the worm to the next
letter of the target word — in order — while decoy letters (half of them
letters from later in the word, so they look right) shrink you, break
your combo and spill your ink. Eaten letters ride on the worm's back,
so the word you are spelling is literally the body you must not crash
into. Finish each word before the ink runs out; words get longer and
faster, and stones appear from level 3.

Written for the [Build a Word Game People Want to Play bounty](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01) on make.fun.

## Play

Serve `game/` with any static HTTP server and open `index.html`
(or just open the file). No build step, no network, no assets —
one HTML file, canvas rendering, WebAudio synth sounds.

- Steer: arrow keys / WASD, swipe, or the on-screen D-pad
- Pause: Space · Restart: R · Mute: M

## Hand in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Copies `game/` and `screenshots/` to the output directory and writes
`dossier.json` with the vendored make.fun library.

## Referral

make.fun referral code: `fmx6kng6`

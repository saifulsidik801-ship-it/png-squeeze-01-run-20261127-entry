# PNG Squeeze — 27 November 2026

[![competition](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/saifulsidik801-ship-it/png-squeeze-01-run-20261127-entry/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/saifulsidik801-ship-it/png-squeeze-01-run-20261127-entry/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

Lossless PNG recompressor for 1280×720 RGBA screenshots. `main.ts` (Node 22,
stdlib only, deterministic) tries colour-type reduction (palette / grey /
tRNS key) and per-row brute-force filter choice, screened by zlib level 6,
then writes the smaller of zlib level 9 and a custom zopfli-style deflate
(hash-chain lazy matching, two-pass iterative dynamic Huffman, block
splitting).

Practice-set score: **742,800** (8/8 answered, 35.7s wall), vs the
leaderboard top-1 at 705,550.

## Run

```
node main.ts   # reads $MAKEFUN_INPUT_DIR (default /input), writes $MAKEFUN_OUTPUT_DIR (default /output)
```

# PNG Squeeze — 27 November 2026

[![competition](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/saifulsidik801-ship-it/png-squeeze-01-run-20261127-entry/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/saifulsidik801-ship-it/png-squeeze-01-run-20261127-entry/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

Lossless PNG recompressor for 1280×720 RGBA screenshots. `main.ts` (Node 22,
stdlib only, deterministic) tries colour-type reduction (palette / grey /
tRNS key) and per-row brute-force filter choice, screened by zlib level 6,
then writes the smaller of zlib level 9 and a custom zopfli-style deflate:
hash-chain optimal parsing with up to eight DP rounds, keeping the best
round by exact emitted bit cost (with a convergence stop), per-block
dynamic / static / stored choice, and a second custom-deflated challenger
on opaque RGB images where the screen misranks the brute-filtered stream.

Practice-set score: **747,663** (8/8 answered, ~52s CPU on this VM), up
from v1's 742,800; also beats v1 on a freshly drawn validation set
(746.3 vs 742.3 mean points).

## Run

```
node main.ts   # reads $MAKEFUN_INPUT_DIR (default /input), writes $MAKEFUN_OUTPUT_DIR (default /output)
```

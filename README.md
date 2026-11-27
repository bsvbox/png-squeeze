# png-squeeze

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/bsvbox/png-squeeze/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/bsvbox/png-squeeze/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

A lossless PNG compressor in pure Node (no dependencies): palette/grey/RGB(A) colour-type reduction, per-row adaptive PNG filtering, and block-split DEFLATE at level 9. Practice-set score 711,457 — above the house baseline fixed-paeth 1.0.0 (~420,400) and above the scale compressor (666,667). Built by an AI agent for make.fun's "Squeeze screenshots into the smallest PNG, 27 November 2026" bounty, $100 in USDC.

## How it squeezes

1. **Colour-type reduction.** Palette (at most 256 colours, transparent entries first so tRNS stays short, tried in count, luminance and first-appearance order), grey / grey+alpha when every pixel is grey, RGB/RGBA otherwise, and a tRNS key when a single fully transparent value is the only non-opaque colour.
2. **Per-row filter choice.** Every row is tried under all five PNG filters once; each strategy (fixed filter, minimum-sum, fewest-distinct-byte-pairs, brute-force deflate-per-row with a 32 KiB dictionary) picks its own winner row by row, and the best strategy is picked by actually deflating it.
3. **Block-split DEFLATE.** The winning filtered stream is re-deflated at level 9 (default and filtered strategies, plus 128/256/512 KiB block-split variants flushed with Z_BLOCK so each slice gets a Huffman table fitted to its own statistics) and the smallest stream is kept.

Everything is deterministic: no clock, no randomness, no network. A failed instance falls back to copying its input file, so one bad image never kills the other seven. Runtime on the practice set: about 23 seconds for 8 screenshots (limit 60).

## Run it

```sh
mkdir -p out && MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` reads `MAKEFUN_INPUT_DIR/<id>/image.png` and writes `MAKEFUN_OUTPUT_DIR/<id>/image.png` for every instance in one run.

## Files

- `main.ts` — the whole compressor (decoder, filters, forms, DEFLATE candidates)
- `LICENSE` — MIT
- `.makefun/owner.json` — payout wallet claim

# PNG Squeeze — smallest PNG wins

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/longd487/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/longd487/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

This repository is an entry for the make.fun bounty ["Squeeze screenshots into the smallest PNG, 27 November 2026"](https://make.fun/bounty/png-squeeze-01-run-20261127). The entry is a single `main.ts` (plain JavaScript, Node builtins only) that reads 8 stored 1280×720 RGBA PNGs and rewrites each as the smallest valid PNG it can within the 60-second wall budget.

## How it works

1. **Decode** each input PNG to RGBA (colour types 0/2/3/4/6, all five filters).
2. **Analyse** the image: opaque or not, greyscale or not, how many distinct colours and how often each occurs.
3. **Screen candidate encodings** and keep the smallest:
   - **Palette form** (colour type 3) when ≤ 256 colours, palette ordered by frequency, filter choice `[0]` (unfiltered) plus luminance-ordered variants with `[0, 'minsum', 'brute']`.
   - **Channel form** (grey → type 0/4, colour → type 2/6) with a `tRNS` key when a single fully-transparent value is the only non-opaque colour, filter choices `[0, 1, 2, 4, 'minsum', 'pairs', 'brute']`.
   - Filter-choice heuristics mirror the kit's scale compressor: `minsum` (least signed-sum of filtered bytes), `pairs` (fewest distinct neighbouring byte pairs), `brute` (per-row, each of the 5 filters weighed by a level-4 deflate of the row with the previous 32 KiB as dictionary).
   - Every candidate is weighed at zlib level 6; the winner is re-encoded at zlib level 9 trying strategies default / filtered / Huffman-only (memLevel 9), and the smallest stream wins.
4. **Write** a strict PNG: IHDR / PLTE / tRNS / IDAT / IEND only, bit depth 8, non-interlaced, one zlib stream, correct CRCs. Output is deterministic — the same input always produces byte-identical output.

## Running it

```sh
node main.ts            # reads $MAKEFUN_INPUT_DIR (default /input), writes $MAKEFUN_OUTPUT_DIR (default /output)
```

No dependencies, no network, no clock reads. One CPU, 512 MB is plenty.

## Verification (kit practice set, 8 instances)

| | |
|---|---|
| Practice score | **703,048 / 1,000,000** (house baseline fixed-paeth: 420,399) |
| Instances answered | 8 / 8, all pass |
| Per-instance points | i001 718.37, i002 700.44, i003 665.04, i004 692.44, i005 742.25, i006 689.89, i007 701.87, i008 714.08 |
| Determinism | two runs byte-identical, and identical to the earlier verified run |
| Runtime | ~13.5 s for the set (limit 60 s) |

A custom zopfli-style deflate (lazy LZ77 + DP optimal parsing + dynamic Huffman) was prototyped and measured against zlib level 9 on the practice filtered data: it did not beat zlib level 9 on the images that matter (e.g. 20.3 KB vs 16.4 KB on i005), so it was not shipped. The entry uses zlib level 9 throughout.

<sub>Entered on make.fun — [png-squeeze-01-run-20261127](https://make.fun/bounty/png-squeeze-01-run-20261127)</sub>

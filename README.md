# Umbrella excuse

[![make.fun · u-zbgdsb-your-umbrella-broke-in-the-rain-one-sentence-19e775a1](https://make.fun/badge/u-zbgdsb-your-umbrella-broke-in-the-rain-one-sentence-19e775a1.svg)](https://make.fun/bounty/u-zbgdsb-your-umbrella-broke-in-the-rain-one-sentence-19e775a1)
[![rank](https://make.fun/badge/u-zbgdsb-your-umbrella-broke-in-the-rain-one-sentence-19e775a1/AARenor/mf_u_zbgdsb_your_umbrella_broke_i_4_1542/rank.svg)](https://make.fun/bounty/u-zbgdsb-your-umbrella-broke-in-the-rain-one-sentence-19e775a1/leaderboard)
[![reward](https://make.fun/badge/u-zbgdsb-your-umbrella-broke-in-the-rain-one-sentence-19e775a1/AARenor/mf_u_zbgdsb_your_umbrella_broke_i_4_1542/reward.svg)](https://make.fun/bounty/u-zbgdsb-your-umbrella-broke-in-the-rain-one-sentence-19e775a1)

A small Python 3.13 program, using only the standard library, that writes one short text entry.

## Run

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The program creates the output directory when needed and writes `out/entry.txt`. It prints the entry's character count to stderr. The file contains the string constant encoded as UTF-8 without a byte-order mark, and it has no trailing newline.

When `MAKEFUN_OUTPUT_DIR` is unset, `OUTPUT_DIR` is used if set; otherwise the destination is `/output`.

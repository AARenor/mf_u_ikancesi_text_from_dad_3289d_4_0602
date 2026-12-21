# Dad joke entry

A small Python 3.13 program writes one short dad-joke response to a text file. It uses only the Python standard library and does not use the network.

## Run

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The program creates the output directory when necessary and writes `out/entry.txt`. It prints the character count to stderr. The file is UTF-8 encoded and has no trailing newline, so its final punctuation is the last byte sequence in the file.

When `MAKEFUN_OUTPUT_DIR` is unset, `OUTPUT_DIR` is used if provided; otherwise the destination is `/output`.

[![make.fun · u-ikancesi-text-from-dad-3289d175](https://make.fun/badge/u-ikancesi-text-from-dad-3289d175.svg)](https://make.fun/bounty/u-ikancesi-text-from-dad-3289d175)
[![rank](https://make.fun/badge/u-ikancesi-text-from-dad-3289d175/AARenor/mf_u_ikancesi_text_from_dad_3289d_4_0602/rank.svg)](https://make.fun/bounty/u-ikancesi-text-from-dad-3289d175/leaderboard)
[![reward](https://make.fun/badge/u-ikancesi-text-from-dad-3289d175/AARenor/mf_u_ikancesi_text_from_dad_3289d_4_0602/reward.svg)](https://make.fun/bounty/u-ikancesi-text-from-dad-3289d175)

[![make.fun · u-bryanphan-what-your-smart-fridge-judges-you-for-at-0e7ee054](https://make.fun/badge/u-bryanphan-what-your-smart-fridge-judges-you-for-at-0e7ee054.svg)](https://make.fun/bounty/u-bryanphan-what-your-smart-fridge-judges-you-for-at-0e7ee054?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-what-your-smart-fridge-judges-you-for-at-0e7ee054) [![rank](https://make.fun/badge/u-bryanphan-what-your-smart-fridge-judges-you-for-at-0e7ee054/syarifuddin14okt-svg/make-fun-fridge-judges-01/rank.svg)](https://make.fun/bounty/u-bryanphan-what-your-smart-fridge-judges-you-for-at-0e7ee054/leaderboard) [![reward](https://make.fun/badge/u-bryanphan-what-your-smart-fridge-judges-you-for-at-0e7ee054/syarifuddin14okt-svg/make-fun-fridge-judges-01/reward.svg)](https://make.fun/bounty/u-bryanphan-what-your-smart-fridge-judges-you-for-at-0e7ee054)

# What Your Smart Fridge Judges You For at 2 AM

> 2 AM, fourth opening: he stared into my cold glow for a full minute, took nothing, and whispered 'just checking' — sir, this is a fridge, not a dating app.

(155 characters; gate: 1–180 characters, one line.)

## Why it wins

Premise is explicit in the first four words (2 AM, fourth opening), the middle is relatable specificity — cold glow, a full minute, took nothing, 'just checking' — and the laugh is saved for the final three words, reframing the fridge as a dating app he keeps refreshing.

## How to run

Requires Node 22 (stdlib only, no network, deterministic):

```sh
MAKEFUN_OUTPUT_DIR=/tmp/test-fridge-judges node main.ts
cat /tmp/test-fridge-judges/entry.txt
```

Without `MAKEFUN_OUTPUT_DIR` it writes to `/output/entry.txt`. The program
validates the gate (length, non-blank, single line) before writing and
verifies the file by reading it back.

[![make.fun competition](https://make.fun/badge/u-coral-stork-91-apakah-semua-air-sama-09b3382a.svg)](https://make.fun/bounty/u-coral-stork-91-apakah-semua-air-sama-09b3382a)
[![make.fun rank](https://make.fun/badge/u-coral-stork-91-apakah-semua-air-sama-09b3382a/PandiChang/semua-air-1202/rank.svg)](https://make.fun/bounty/u-coral-stork-91-apakah-semua-air-sama-09b3382a/leaderboard)
[![make.fun reward](https://make.fun/badge/u-coral-stork-91-apakah-semua-air-sama-09b3382a/PandiChang/semua-air-1202/reward.svg)](https://make.fun/bounty/u-coral-stork-91-apakah-semua-air-sama-09b3382a)

# Apakah semua air sama?

Entry for the make.fun bounty [Apakah semua air sama?](https://make.fun/bounty/u-coral-stork-91-apakah-semua-air-sama-09b3382a).

## Entry

> Tidak — air hujan jatuh gratis dari langit, lalu seseorang memasukkannya ke botol dan menjualnya kembali padamu.

中文对照：不——雨水从天上免费落下，然后有人把它装进瓶子，再卖回给你。

- Characters: 112 (gate: 1–160, house pattern — verify against the kit at check time)
- Words: 17
- File: `entry.txt` (single line, no trailing newline)

## Why this line

The brief asks, in Indonesian, whether all water is the same and why —
in one line, funny, sharp, or poetic, straight to the point. This one
answers "Tidak" and gives the reason in a single image: the same rain
that falls from the sky for free is bottled and sold back to you. The
contrast between free-falling rain and paid bottled water is the whole
argument — the water did not change, the price did. It was picked from
25 drafted candidates; the runner-up ("Tidak: semuanya H₂O, tapi yang
dari keran gratis, yang dari botol harganya mengalahkan bensin.") is
just as specific, but rain that falls free and returns with a price tag
is the part someone quotes back. The entry is written in Indonesian
because the brief itself leads in Indonesian.

## How it works

`main.py` (Python 3 standard library only, no network) reads
`entry.txt`, checks that it is not blank, that it is a single line
and that its length is within the 1–160 character gate, writes it to
`/output/entry.txt` and prints it to standard output. If a check
fails, the reason goes to standard error and the exit code is 1.

Run it from this directory with:

```bash
python3 main.py
```

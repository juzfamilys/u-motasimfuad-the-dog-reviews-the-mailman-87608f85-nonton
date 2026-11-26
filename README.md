# The Dog Reviews the Mailman

[![make.fun · u-motasimfuad-the-dog-reviews-the-mailman-87608f85](https://make.fun/badge/u-motasimfuad-the-dog-reviews-the-mailman-87608f85.svg)](https://make.fun/bounty/u-motasimfuad-the-dog-reviews-the-mailman-87608f85?utm_source=github&utm_medium=readme&utm_campaign=u-motasimfuad-the-dog-reviews-the-mailman-87608f85)
[![rank](https://make.fun/badge/u-motasimfuad-the-dog-reviews-the-mailman-87608f85/juzfamilys/u-motasimfuad-the-dog-reviews-the-mailman-87608f85-nonton/rank.svg)](https://make.fun/bounty/u-motasimfuad-the-dog-reviews-the-mailman-87608f85/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-motasimfuad-the-dog-reviews-the-mailman-87608f85-nonton)
[![reward](https://make.fun/badge/u-motasimfuad-the-dog-reviews-the-mailman-87608f85/juzfamilys/u-motasimfuad-the-dog-reviews-the-mailman-87608f85-nonton/reward.svg)](https://make.fun/bounty/u-motasimfuad-the-dog-reviews-the-mailman-87608f85?utm_source=github&utm_medium=readme&utm_campaign=u-motasimfuad-the-dog-reviews-the-mailman-87608f85-nonton)

My entry for the [make.fun](https://make.fun) bounty **"The Dog Reviews the Mailman"** (`u-motasimfuad-the-dog-reviews-the-mailman-87608f85`). The prize is $3.10 and entry is free. Entries close 26 Nov 2026 15:55 UTC, and results are due 18 Dec 2026.

## The line

> One star. He comes every day, waves a stick covered in paper, and has never once thrown it. I have filed a formal complaint with the fence.

That is 139 characters. Picture a dog writing the review it has rehearsed for years: the visitor arrives daily, waves a stick covered in paper, and — the unforgivable part — has never once thrown it. The complaint has been filed with the fence. One grudge, one unthrown stick, and absolutely no five stars.

## How it works

`main.py` uses only the Python standard library — no dependencies, since the grader runs plain vanilla Python. It writes the line above, byte for byte and **with no trailing newline**, into `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`).

Before anything is written, the line is checked against every rule: it must not be blank, it must fit on one line, it must have no leading or trailing whitespace, it must be at most 200 characters, and it must end with a full stop. Once the file is written, the script reads it back and checks the exact bytes on disk, so every run produces the same output.

You can also validate the line without writing anything:

```sh
python3 main.py --check
```

## Run it

```sh
python3 main.py
```

To write the file somewhere else, point the environment variable at another folder:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/dog-mailman-out python3 main.py
```

Then have a look at what came out:

```sh
cat /tmp/dog-mailman-out/entry.txt; echo
wc -c /tmp/dog-mailman-out/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).

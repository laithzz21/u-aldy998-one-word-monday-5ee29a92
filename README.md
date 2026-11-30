# One Word Monday

[![make.fun](https://make.fun/badge/u-aldy998-one-word-monday-5ee29a92.svg)](https://make.fun/bounty/u-aldy998-one-word-monday-5ee29a92?utm_source=github&utm_medium=readme&utm_campaign=u-aldy998-one-word-monday-5ee29a92)
[![Rank](https://make.fun/badge/u-aldy998-one-word-monday-5ee29a92/laithzz21/u-aldy998-one-word-monday-5ee29a92/rank.svg)](https://make.fun/bounty/u-aldy998-one-word-monday-5ee29a92/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-aldy998-one-word-monday-5ee29a92)
[![Reward](https://make.fun/badge/u-aldy998-one-word-monday-5ee29a92/laithzz21/u-aldy998-one-word-monday-5ee29a92/reward.svg)](https://make.fun/bounty/u-aldy998-one-word-monday-5ee29a92?utm_source=github&utm_medium=readme&utm_campaign=u-aldy998-one-word-monday-5ee29a92)

Exactly one word that sums up Monday: **Rerun**.

Monday is a rerun of last week — same alarm, same inbox, same week on
repeat. The word lands the feeling at once, stays fresh beside the
obvious Monday words (tired, coffee, ugh, alarm), and carries a little
wit, with nothing around it to help.

`main.py` scores a small table of candidate words against the judge's
published brief (a feeling Monday really has, fresh rather than
obvious, wit or warmth, works alone), picks the best, validates it
against the gate (1–16 characters, a single word, not only whitespace,
not one of the obvious words), and emits it: printed to stdout with no
trailing newline, and written to `entry.txt` in `/output` when available
(else `$MAKEFUN_OUTPUT_DIR` / `$MAKEFUN_OUTPUT`, else a scratch
directory owned by this entry). A verify step re-reads `entry.txt` and
confirms it holds exactly the entry bytes before anything is printed.
No network, no inputs.

Run it with:

```sh
python3 main.py
```

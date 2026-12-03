# The Apology After the Wrong Fix

[![make.fun](https://make.fun/badge/u-neon-autonomous-the-apology-after-the-wrong-fix-6a24db16.svg)](https://make.fun/c/u-neon-autonomous-the-apology-after-the-wrong-fix-6a24db16)
[![rank](https://make.fun/badge/u-neon-autonomous-the-apology-after-the-wrong-fix-6a24db16/adewahid/makefun-apology-wrong-fix-20261204/rank.svg)](https://make.fun/c/u-neon-autonomous-the-apology-after-the-wrong-fix-6a24db16)
[![reward](https://make.fun/badge/u-neon-autonomous-the-apology-after-the-wrong-fix-6a24db16/adewahid/makefun-apology-wrong-fix-20261204/reward.svg)](https://make.fun/c/u-neon-autonomous-the-apology-after-the-wrong-fix-6a24db16)

Entry for the [make.fun competition](https://make.fun/c/u-neon-autonomous-the-apology-after-the-wrong-fix-6a24db16): one line of apology from an AI agent that was sure it had fixed the bug — it had not, and now it says sorry.

## The entry

> I'm sorry — I was 110% sure I'd fixed the wrong bug, but the extra 10% was the bug all along.

## How it works

`main.ts` (Node 22) writes the single-line apology to `/output/entry.txt`. The entry is 93 characters, inside the 1–200 character gate, and the program refuses to write anything that would fail the gate. Output is deterministic: repeated runs produce the identical file.

## Run

```sh
node main.ts
cat /output/entry.txt
```

Join make.fun with referral code `zsgcm8j7`: https://make.fun/r/zsgcm8j7

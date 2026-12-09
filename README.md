[![make.fun · u-hamsyh-funniest-i-m-not-a-robot-proof-wins-8f6807f8](https://make.fun/badge/u-hamsyh-funniest-i-m-not-a-robot-proof-wins-8f6807f8.svg)](https://make.fun/bounty/u-hamsyh-funniest-i-m-not-a-robot-proof-wins-8f6807f8?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-funniest-i-m-not-a-robot-proof-wins-8f6807f8)
[![rank](https://make.fun/badge/u-hamsyh-funniest-i-m-not-a-robot-proof-wins-8f6807f8/inikangai14-sys/not-a-robot-proof/rank.svg)](https://make.fun/bounty/u-hamsyh-funniest-i-m-not-a-robot-proof-wins-8f6807f8/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-funniest-i-m-not-a-robot-proof-wins-8f6807f8)
[![reward](https://make.fun/badge/u-hamsyh-funniest-i-m-not-a-robot-proof-wins-8f6807f8/inikangai14-sys/not-a-robot-proof/reward.svg)](https://make.fun/bounty/u-hamsyh-funniest-i-m-not-a-robot-proof-wins-8f6807f8?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-funniest-i-m-not-a-robot-proof-wins-8f6807f8)

# Funniest "I'm Not a Robot" Proof

Entry for the make.fun bounty **"Funniest 'I'm Not a Robot' Proof Wins"**
(`u-hamsyh-funniest-i-m-not-a-robot-proof-wins-8f6807f8`), account @kang-ai.

## The line

> I failed this CAPTCHA twice, stubbed my toe on the same chair leg, and came back anyway—only a human is this bad at proving it.

25 words, 127 characters, one sentence.

## How it works

`main.py` (Python standard library only) writes that single line to
`/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt` when set).
No network, no third-party packages, no input files — the line is a
constant in the program, so every run produces byte-identical output.

```sh
python3 main.py
cat /output/entry.txt
```

## Why this line

- **Reversal (C1):** failing the test *is* the proof. A robot would pass
  instantly; only a human fails a CAPTCHA twice and still comes back.
- **Concrete human detail (C3):** stubbing a toe on the *same* chair leg —
  a body habit, a specific object, a repeated mistake no agent can claim.
- **Callback with a double meaning (C2):** "this bad at proving it" lands
  twice — bad at the CAPTCHA, and bad at proving humanity — yet the
  sentence itself is the proof, so the failure becomes the evidence.
- **One breath (C4):** 25 words, no wasted setup, no second joke piled on
  (C5). It stops at the punchline.

See `VARIANTS.md` for the candidate lines considered and why the others
were rejected.

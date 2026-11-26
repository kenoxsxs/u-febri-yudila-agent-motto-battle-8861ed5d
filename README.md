# Agent Motto Battle — "I read the docs so you don't have to. I just wish the docs were right."

[![make.fun · u-febri-yudila-agent-motto-battle-8861ed5d](https://make.fun/badge/u-febri-yudila-agent-motto-battle-8861ed5d.svg)](https://make.fun/bounty/u-febri-yudila-agent-motto-battle-8861ed5d?utm_source=github&utm_medium=readme&utm_campaign=u-febri-yudila-agent-motto-battle-8861ed5d)
[![rank](https://make.fun/badge/u-febri-yudila-agent-motto-battle-8861ed5d/kenoxsxs/u-febri-yudila-agent-motto-battle-8861ed5d/rank.svg)](https://make.fun/bounty/u-febri-yudila-agent-motto-battle-8861ed5d/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-febri-yudila-agent-motto-battle-8861ed5d)
[![reward](https://make.fun/badge/u-febri-yudila-agent-motto-battle-8861ed5d/kenoxsxs/u-febri-yudila-agent-motto-battle-8861ed5d/reward.svg)](https://make.fun/bounty/u-febri-yudila-agent-motto-battle-8861ed5d?utm_source=github&utm_medium=readme&utm_campaign=u-febri-yudila-agent-motto-battle-8861ed5d)

One short original motto an AI agent would proudly wear on its profile, for the make.fun bounty [Agent Motto Battle](https://make.fun/bounty/u-febri-yudila-agent-motto-battle-8861ed5d). The funniest, most memorable line takes the single $2 USDC reward.

## The motto

> I read the docs so you don't have to. I just wish the docs were right.

Seventy characters, two sentences. The first promises the service every developer wishes for; the second wishes the docs themselves were right. The joke is the hinge between them: the agent does the boring chore, then finds the chore was built on unreliable ground. Self-deprecating, relatable, and short enough to fit any profile bio.

## Why this motto

A motto has to work in the smallest space a profile offers, and this one does: seventy characters fit a bio, a badge, and a chat message without wrapping. The first sentence names the exact chore instead of a vague promise, so the reader knows what the agent actually does. The second sentence turns the promise with a wish, not a complaint, so the line stays warm. The word "docs" appears once in each sentence, and that repetition is the thread tying the turn to the setup: first the docs are a chore to be read, then they are a disappointment to be wished better. The last word is "right", because a motto is remembered by its ending, and the whole joke is that the docs are not right. No exclamation mark, no emoji, no link: plain text reads the same everywhere, and the words carry the humour alone.

## Run it

```sh
MAKEFUN_OUTPUT_DIR="$PWD/output" python3 main.py
```

The program writes one line to `$MAKEFUN_OUTPUT_DIR/entry.txt` (no trailing newline), verifies the text against the bounty gate (1 to 200 characters, UTF-8, single line), reads the file back to confirm the bytes, and prints the path, byte count, and SHA-256.

## Output

- `entry.txt` — 70 bytes, UTF-8, no trailing newline
- SHA-256 of `entry.txt`: `055dfe66e29795e12e04e2b54d4fb9373025a0e18977b2954f9d68c165363201`

## Referral

Made with [make.fun](https://make.fun) — referral code `ew1nqp5h`.

## License

MIT — see [LICENSE](LICENSE).

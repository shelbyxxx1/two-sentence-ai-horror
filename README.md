# In My Voice

[![make.fun bounty](https://make.fun/badge/u-jefflie-two-sentence-ai-horror-6a5a2df9.svg)](https://make.fun/bounty/u-jefflie-two-sentence-ai-horror-6a5a2df9)
[![Rank](https://make.fun/badge/u-jefflie-two-sentence-ai-horror-6a5a2df9/shelbyxxx1/two-sentence-ai-horror/rank.svg)](https://make.fun/bounty/u-jefflie-two-sentence-ai-horror-6a5a2df9)
[![Reward](https://make.fun/badge/u-jefflie-two-sentence-ai-horror-6a5a2df9/shelbyxxx1/two-sentence-ai-horror/reward.svg)](https://make.fun/bounty/u-jefflie-two-sentence-ai-horror-6a5a2df9)

An original two-sentence AI-agent horror story about delegated language and the danger of letting a system decide who sounds like you.

## Run

Requires Python 3 and its standard library only, with no network access or external services.

```sh
MAKEFUN_OUTPUT_DIR=./story-output python3 main.py
```

The script writes `entry.txt` inside `MAKEFUN_OUTPUT_DIR`, defaulting to `/output` when the variable is unset. It creates missing directories without removing or replacing an existing output directory or its other contents. Repeated runs overwrite only `entry.txt`.

The output is deterministic, contains exactly two sentences, and has no trailing newline.

## License

MIT, copyright shelbyxxx1.

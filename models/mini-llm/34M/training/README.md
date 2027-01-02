# Training — Mini-LLM 34M

Mini-LLM 34M was trained on 2026-10-14/17, before the env-driven recipes in
`cloud/run.sh` existed (2026-10-25). Only the values recorded in the Petal docs and the
results metadata are listed.

## Pretraining

| Setting             | Value                                                     |
| ------------------- | --------------------------------------------------------- |
| Steps               | 12,000, as a continuation from a 6,000-step checkpoint (`--init`) |
| Tokens per step     | 16,384 (derived: 196,608,000 tokens / 12,000 steps)       |
| Tokens seen (registry) | 196,608,000 (~0.20B)                                    |
| Architecture        | dim 512, layers 8, heads 8, ffn 1408, vocab 16384, ctx 512 |
| Tokenizer           | 16k                                                       |
| Learning rate       | not recorded in the docs for the 1.0 runs                 |
| Seed                | 1234 fallback in the current code; the 1.0 run's seed is not recorded |
| Output              | `models/16k/mini-llm-base-34M-12000steps.pt`              |
| Base val loss       | 3.618 (on the continuation's `val.bin`)                   |

## Supervised fine-tuning

| Setting             | Value                                                      |
| ------------------- | ---------------------------------------------------------- |
| Steps               | 5,598                                                      |
| Val loss            | 3.194                                                      |
| Mix                 | legacy single-turn SFT mix (see [Data](../data/README.md)) |
| Replay / format stage | none                                                      |
| Output              | `models/16k/mini-llm-assistant-34M.pt`                     |

No checkpoint metadata beyond the step count and val loss is recorded for this size.

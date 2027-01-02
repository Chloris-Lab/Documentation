# Training — Mini-LLM 70M

Mini-LLM 70M was trained on the cloud on 2026-10-16, before the env-driven recipes in
`cloud/run.sh` existed (2026-10-25). Only the values recorded in the Petal docs, the
model card and the checkpoints are listed.

## Pretraining

| Setting             | Value                                                     |
| ------------------- | --------------------------------------------------------- |
| Steps               | 22,000                                                    |
| CUDA batch          | 32 × 4 × 512 = 65,536 tokens per step                     |
| Tokens seen         | 1,441,792,000 (~1.44B)                                    |
| Prepared tokens     | `PREP_MILLIONS=1500` (current `cloud/run.sh` recipe)      |
| Architecture        | dim 640, layers 12, heads 10, ffn 1728, vocab 16384, ctx 512 |
| Tokenizer           | 16k                                                       |
| Learning rate       | current fallback for 70M is 6e-4 → 6e-5 with 500 warmup steps; the 1.0 run's exact schedule is not recorded |
| Seed                | 1234 fallback in the current code; the 1.0 run's seed is not recorded |
| Output              | `models/16k/mini-llm-base-70M-22000steps.pt`              |
| Base val loss       | 3.030                                                     |

## Supervised fine-tuning

| Setting             | Value                                                      |
| ------------------- | ---------------------------------------------------------- |
| Epochs              | 2 of 3 saved as the best epoch (epoch 2/3)                 |
| Steps (saved checkpoint) | 3,800                                                |
| Val loss            | 2.718                                                      |
| Mix                 | legacy single-turn SFT mix (see [Data](../data/README.md)) |
| Replay / format stage | none                                                      |
| Output              | `models/16k/mini-llm-assistant-70M.pt`                     |

# Training — Mini-LLM 150M

Mini-LLM 150M was trained on the cloud GPU on 2026-10-16/17, before the env-driven
recipes in `cloud/run.sh` existed (2026-10-25). The values below are the ones recorded
in the Petal docs, the model card and the checkpoints; anything not recorded is marked
as such.

## Pretraining

| Setting             | Value                                                        |
| ------------------- | ------------------------------------------------------------ |
| Steps               | 34,332                                                       |
| CUDA batch          | 64 × 4 × 512 = 131,072 tokens per step                       |
| Tokens seen         | 4,499,963,904 (~4.50B; ~29 tokens per parameter)             |
| Architecture        | dim 768, layers 18, heads 12, ffn 2048, vocab 32768, ctx 512 |
| Tokenizer           | classic 32k                                                  |
| Learning rate       | not recorded in the docs for the 1.0 runs                    |
| Seed                | 1234 fallback in the current code; the 1.0 run's seed is not recorded |
| Output              | `models/32k/150M/mini-llm-base-150M-34332steps.pt`           |
| Base val loss       | 2.941                                                        |

## Supervised fine-tuning

| Setting             | Value                                                    |
| ------------------- | -------------------------------------------------------- |
| Epochs              | 2                                                        |
| Steps (saved checkpoint) | 3,880 (epoch 2/2)                                   |
| Val loss            | 2.780                                                    |
| Mix                 | legacy single-turn SFT mix (see [Data](../data/README.md)) |
| Replay / format stage | none                                                   |
| Output              | `models/32k/150M/mini-llm-assistant-150M.pt`             |

Known issue: the 150M SFT overfit at 2 epochs and lost 15–25 points on lambada / sciq /
piqa. Petal 1 150M uses 1 epoch with 15% raw-text replay instead.

## Distillation role

The base can be converted into a frozen teacher for legacy 40M distillation:

```
uv run teacher                                # -> models/32k/150M/teacher-150M-base.pt
uv run pretrain 35096 --size 40M --teacher models/32k/150M/teacher-150M-base.pt
```

The teacher is downloaded from `GautierP/MiniLLM-150M` (`base/`), checked against a
pinned SHA-256 and verified against the HF logits. Loss is
`(1 - a) × CE + a × T² × KL` with `a = 0.5` and `T = 2.0`. The converted teacher is not
a deliverable and is never selected automatically.

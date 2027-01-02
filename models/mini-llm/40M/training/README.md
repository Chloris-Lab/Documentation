# Training — Mini-LLM 40M

Mini-LLM 40M was trained on a RunPod pod on 2026-10-19/22, before the env-driven
recipes in `cloud/run.sh` existed (2026-10-25). The values below are the ones recorded
in the Petal docs, the model card and the checkpoints.

## Pretraining

| Setting             | Value                                                     |
| ------------------- | --------------------------------------------------------- |
| Steps               | 35,096                                                    |
| CUDA batch          | 64 × 2 × 1024 = 131,072 tokens per step                   |
| Tokens seen         | 4,600,268,800 (~4.60B; ~108 tokens per parameter)         |
| Prepared tokens     | `PREP_MILLIONS=4600`                                      |
| Architecture        | dim 512, layers 8, heads 8, ffn 1408, vocab 32768, ctx 1024 |
| Tokenizer           | classic 32k                                               |
| Learning rate       | 5e-4 → 5e-5 cosine, warmup 1000 (current recipe/fallback; the 1.0 run's exact schedule is not recorded) |
| Seed                | 1234 fallback in the current code; the 1.0 run's seed is not recorded |
| Output              | `models/32k/40M/mini-llm-base-40M-35096steps.pt`         |
| Base val loss       | 3.202                                                     |

## Supervised fine-tuning

| Setting             | Value                                                      |
| ------------------- | ---------------------------------------------------------- |
| Epochs              | 2                                                          |
| Val loss            | 3.058                                                      |
| Mix                 | legacy single-turn SFT mix (see [Data](../data/README.md)) |
| Replay / format stage | none                                                      |
| Output              | `models/32k/40M/mini-llm-assistant-40M.pt`                 |

## Distillation option

For a legacy 40M student the 150M base can be converted into a frozen teacher:

```
uv run teacher
uv run pretrain 35096 --size 40M --teacher models/32k/150M/teacher-150M-base.pt
```

The student still starts from random weights; loss becomes
`(1 - a) × CE + a × T² × KL` with `a = 0.5` and `T = 2.0`, on the 150M data so the
validation loss stays comparable. A distillation step costs about twice a plain 40M
step (~6–7 h for the full run). Whether the published 40M used the teacher is not
recorded in its card.

## Continued training

`--init` can continue a finished 40M on a fresh `prep` mix while keeping the same
`val.bin`, e.g. from a 30,000-step base for 6,000 more steps with
`--lr 5e-4 --lr-cont 3e-4 --lr-min 5e-5 --warmup 1000`, written as
`mini-llm-base-40M-12000steps.pt`. The published base is the 35,096-step run.

# Training — Petal 1 150M

The full pipeline is `prep → pretrain → midtrain → sft → eval / export`, driven by
`cloud/run.sh` with `SIZE=150M` (the default) on a RunPod GPU. General rules and
command-line flags: [Petal training](../../../Petal/training.md) and
[Cloud GPU](../../../Petal/cloud-gpu.md).

## Pretraining recipe

From `cloud/run.sh` (`SIZE=150M`) and the command it launches:

| Setting              | Value                                                        |
| -------------------- | ------------------------------------------------------------ |
| Steps                | 53,375                                                       |
| Tokens per step      | 131,072 (micro-batch 32 × accumulation 2 × ctx 2048)          |
| Tokens seen          | 6,995,968,000 (~7.0B)                                        |
| Prepared tokens      | `PREP_MILLIONS=7300`                                         |
| Optimizer            | AdamW, betas (0.9, 0.95), weight decay 0.1 on matrices only  |
| Learning rate        | 5e-4 peak → cosine → 5e-5                                    |
| Continued-run peak   | 3e-4 (`--lr-cont`, used by `--init` runs)                    |
| Warmup               | 1000 steps (capped at 1/20 of the run)                       |
| Gradient clipping    | global norm 1.0                                              |
| Seed                 | 1234 (`PETAL_SEED`; drives weights, data order)              |
| Architecture flags   | `--dim 768 --layers 18 --heads 12 --ffn 2048 --vocab 32768 --ctx 2048` |

## Format stage (`midtrain`)

600 steps starting from the pretrained base:

| Setting              | Value                                         |
| -------------------- | --------------------------------------------- |
| Steps                | 600 (`MID_STEPS`)                             |
| Tokens per step      | 131,072                                       |
| Learning rate        | 1e-4 → 1e-5 cosine, warmup 50 (capped to 30) |
| Mix                  | 70% format batches, 30% raw-text replay      |
| AI cap               | 15% of supervised tokens (`MID_AI_SHARE`)     |
| Prompt tokens        | masked (`-100`); loss on answers only         |
| Seed                 | 1234                                          |
| Output               | `petal-1-150M-base-53975steps.pt`             |

The stage teaches the `System:` / `User:` / `Assistant:` markup so SFT does not have to
spend its budget on it. `val.bin` loss after the stage is 2.748 (0.920 bits/byte);
the stage changes the loss on format text, not on web text.

## Supervised fine-tuning

| Setting              | Value                                                       |
| -------------------- | ----------------------------------------------------------- |
| Epochs               | 1 (`SFT_EPOCHS`)                                            |
| Learning rate        | 1e-4 → 1e-5 cosine, warmup 100                              |
| Raw-text replay      | 15% of microbatches (`SFT_REPLAY`)                         |
| Family caps          | AI 15%, math 20%, instruction 12%, honesty 6%, language 8%  |
| Seed                 | 1234                                                        |
| Input                | `petal-1-150M-base-53975steps.pt` (the format-stage output) |
| Output               | `petal-1-150M.pt`                                           |

The first SFT (2 epochs, no replay, higher learning rate) overfit and regressed on the
chat helpers; it was replaced by the one-epoch, replay-0.15 recipe above (see
[Context](../context/README.md)). Its checkpoint is kept as
`petal-1-150M-before-retrain.pt`.

## Checkpoint metadata

| Checkpoint                            | Kind      | Step  | Total steps | Val loss | Bits/byte |
| ------------------------------------- | --------- | ----- | ----------- | -------- | --------- |
| `petal-1-150M-base-53375steps.pt`     | base      | 53375 | 53375       | 2.7027   | 0.9051    |
| `petal-1-150M-base-53975steps.pt`     | base      | 53975 | 53975       | 2.7476   | 0.9202    |
| `petal-1-150M.pt`                     | assistant | 9065  | 9065        | 2.4367 (SFT val) | — |
| `petal-1-150M-before-retrain.pt`      | assistant | 18706 | 18706       | 3.2096 (SFT val) | — |

Base val losses are on `val.bin`; the SFT val losses are on the stratified SFT
validation mix and are not comparable with them or with other mixes.

## Commands

```
SIZE=150M cloud/run.sh prep       # digit32k tokenizer + 7.3B tokens
SIZE=150M cloud/run.sh train      # 53,375 steps -> base-53375steps.pt
SIZE=150M cloud/run.sh midtrain   # 600 steps  -> base-53975steps.pt
SIZE=150M cloud/run.sh sft        # 1 epoch    -> petal-1-150M.pt
SIZE=150M cloud/run.sh eval       # protocol v3 small_lm on petal-1-150M-local
SIZE=150M cloud/run.sh export-hf  # tests, then HF exports of base + assistant
```

`pretrain`, `midtrain` and `sft` call `seed_all(seed)`: Python, NumPy, torch and CUDA
are seeded, checkpoints and resume states store the seed, and `--resume` refuses a
different seed (and, for SFT, a different mix or replay setting).

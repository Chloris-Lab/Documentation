# Petal 1 150M (`petal-1-150M`)

The current release of the lab: a 152M-parameter assistant trained from scratch on the
`digit32k` lineage, with a 2048-token context. It replaces Mini-LLM 150M as the 150M
model and is the first release under the **Chloris / Petal** name.

|                        |                                                                                   |
| ---------------------- | --------------------------------------------------------------------------------- |
| Model                  | Petal 1 150M (`petal-1-150M`)                                                     |
| Family                 | Petal 1                                                                           |
| Parameters             | 152,596,224 total; 127,430,400 non-embedding                                      |
| Architecture           | decoder-only transformer: 18 layers, dim 768, 12 heads, FFN 2048, RMSNorm, RoPE, SwiGLU, tied embedding |
| Context length         | 2048 tokens                                                                       |
| Tokenizer              | `digit32k` — BPE, 32,768 tokens, every digit split into its own token              |
| Pretraining            | 53,375 steps, ~7.0B tokens on FineWeb-Edu + Wikipedia                             |
| Post-training          | 600-step format stage (`midtrain`), then 1-epoch SFT with 15% raw-text replay     |
| Baseline checkpoint    | `models/digit32k/150M/petal-1-150M-base-53375steps.pt`                            |
| Format-stage checkpoint | `models/digit32k/150M/petal-1-150M-base-53975steps.pt`                           |
| Assistant checkpoint   | `models/digit32k/150M/petal-1-150M.pt`                                            |
| Hugging Face           | `GautierP/Petal-1-150M` — assistant at the root, base under `base/`               |
| Evaluation             | `petal-1-150M-base`, `petal-1-150M-format` and `petal-1-150M` in `models.yaml` (only the first and last are `public: true`) |
| Status                 | public release                                                                    |

## Pages

- [Context](context/README.md) — why Petal 1 exists, its timeline, what changed versus
  Mini-LLM 150M, and the `before-retrain` assistant.
- [Architecture](architecture/README.md) — shape, context window, tokenizer, prompt
  format, generation defaults.
- [Data](data/README.md) — the pretraining corpus, the token budget, the SFT mix.
- [Training](training/README.md) — the full recipe and checkpoint metadata.
- [Benchmarks](benchmarks/README.md) — protocol v3 `small_lm` scores and where they
  were run.

## Checkpoints

| File                                          | Kind          | Metadata                                                         | SHA-256 (prefix) |
| --------------------------------------------- | ------------- | ---------------------------------------------------------------- | ---------------- |
| `petal-1-150M-base-53375steps.pt`             | base          | step 53375, val loss 2.703, bits/byte 0.905                      | `f660bf14`       |
| `petal-1-150M-base-53975steps.pt`             | base + 600 format steps | step 53975, val loss 2.748, bits/byte 0.920        | `a89e3811`       |
| `petal-1-150M.pt`                             | assistant     | SFT epoch 1/1, step 9065, SFT val loss 2.437                    | `fd127301`       |
| `petal-1-150M-before-retrain.pt`              | assistant (old) | SFT epoch 2/2, step 18706, SFT val loss 3.210                  | `01a35069`       |

The base `53375`, the format-stage checkpoint `53975` (`petal-1-150M-format`, pinned
as an internal intermediate, not `public: true`) and the assistant `petal-1-150M.pt` are
the native entries pinned in
[`models.yaml`](https://github.com/Chloris-Lab/Petal/blob/main/models.yaml). The base
val loss is the next-token loss on `val.bin`; the SFT val loss is measured on the
stratified SFT validation mix and is not comparable to the base number.

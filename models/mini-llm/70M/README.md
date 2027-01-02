# Mini-LLM 70M (`mini-llm-70M`)

The 70M model of the Mini-LLM 1.0 generation (October 2026), on the 16k tokenizer at
ctx 512. It was the first model trained on the cloud after the 34M local runs, and it
sits between the 34M and the 150M on the 16k/32k split.

|                        |                                                                    |
| ---------------------- | ------------------------------------------------------------------ |
| Model                  | Mini-LLM 70M (`mini-llm-70M`)                                       |
| Family                 | Mini-LLM (1.0, internal alpha)                                      |
| Parameters             | 69,975,680 total; 59,489,920 non-embedding                          |
| Architecture           | decoder-only transformer: 12 layers, dim 640, 10 heads, FFN 1728, RMSNorm, RoPE, SwiGLU, tied embedding |
| Context length         | 512 tokens                                                          |
| Tokenizer              | 16k BPE, 16,384 tokens (`models/16k/tok.json`)                      |
| Pretraining            | 22,000 steps, ~1.44B tokens on FineWeb-Edu + Wikipedia              |
| Base val loss          | 3.030                                                               |
| Format stage           | none                                                                |
| SFT                    | saved checkpoint epoch 2/3, 3,800 steps, val loss 2.718              |
| Base checkpoint        | `models/16k/mini-llm-base-70M-22000steps.pt`                        |
| Assistant checkpoint   | `models/16k/mini-llm-assistant-70M.pt`                              |
| Hugging Face           | `GautierP/MiniLLM-70M` — assistant at the root, base under `base/`  |
| Evaluation             | `mini-llm-70M-22000steps` (protocol v2, 2026-10-22)                 |
| Status                 | legacy, internal alpha                                              |

## Pages

- [Context](context/README.md) — where it fits in the family and why it was replaced.
- [Architecture](architecture/README.md) — shape, 16k tokenizer, prompt format.
- [Data](data/README.md) — corpus, token budget and SFT sources.
- [Training](training/README.md) — recipe and checkpoint metadata.
- [Benchmarks](benchmarks/README.md) — protocol v2 scores and comparability caveats.

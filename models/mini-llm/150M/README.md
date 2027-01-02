# Mini-LLM 150M (`mini-llm-150M`)

The 150M model of the Mini-LLM 1.0 generation (October 2026), built on the classic
32k tokenizer at ctx 512. It is the direct predecessor of
[Petal 1 150M](../../petal-1-150M/README.md), which keeps the size but changes the
tokenizer, the context and the post-training recipe.

|                        |                                                                    |
| ---------------------- | ------------------------------------------------------------------ |
| Model                  | Mini-LLM 150M (`mini-llm-150M`)                                     |
| Family                 | Mini-LLM (1.0, internal alpha)                                      |
| Parameters             | 152,596,224 total; 127,430,400 non-embedding                       |
| Architecture           | decoder-only transformer: 18 layers, dim 768, 12 heads, FFN 2048, RMSNorm, RoPE, SwiGLU, tied embedding |
| Context length         | 512 tokens                                                          |
| Tokenizer              | classic 32k BPE, 32,768 tokens (`models/32k/tok.json`)             |
| Pretraining            | 34,332 steps, ~4.50B tokens on FineWeb-Edu + Wikipedia             |
| Base val loss          | 2.941                                                               |
| Format stage           | none                                                                |
| SFT                    | 2 epochs, 3,880 steps, val loss 2.780                              |
| Base checkpoint        | `models/32k/150M/mini-llm-base-150M-34332steps.pt`                 |
| Assistant checkpoint   | `models/32k/150M/mini-llm-assistant-150M.pt`                       |
| Hugging Face           | `GautierP/MiniLLM-150M` — assistant at the root, base under `base/` |
| Evaluation             | `mini-llm-150M-base` (HF, protocol v3, private view); native `mini-llm-150M-34332steps` (protocol v2) |
| Status                 | legacy, internal alpha                                              |

## Pages

- [Context](context/README.md) — why it exists, what it changed in the family, its
  role as the 40M teacher and its replacement by Petal 1.
- [Architecture](architecture/README.md) — shape, classic 32k tokenizer, prompt format.
- [Data](data/README.md) — what it saw and which SFT sources it used.
- [Training](training/README.md) — recipe and checkpoint metadata.
- [Benchmarks](benchmarks/README.md) — protocol v3 score of the HF base and the legacy
  protocol v2 run.

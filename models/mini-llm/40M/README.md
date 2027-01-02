# Mini-LLM 40M (`mini-llm-40M`)

The 40M model of the Mini-LLM generation (October 2026): the direct successor of the
34M, with the same non-embedding shape but a 32,768-token vocabulary and a 1024-token
context. It is the last Mini-LLM model trained before the Petal 1 recipe and has no
Petal 1 successor yet.

|                        |                                                                     |
| ---------------------- | ------------------------------------------------------------------- |
| Model                  | Mini-LLM 40M (`mini-llm-40M`)                                       |
| Family                 | Mini-LLM (successor of 34M, internal alpha)                         |
| Parameters             | 42,476,032 total; 25,698,816 non-embedding                          |
| Architecture           | decoder-only transformer: 8 layers, dim 512, 8 heads, FFN 1408, RMSNorm, RoPE, SwiGLU, tied embedding |
| Context length         | 1024 tokens                                                         |
| Tokenizer              | classic 32k BPE, 32,768 tokens (`models/32k/tok.json`)              |
| Pretraining            | 35,096 steps, ~4.60B tokens on FineWeb-Edu + Wikipedia             |
| Base val loss          | 3.202                                                               |
| Format stage           | none                                                                |
| SFT                    | 2 epochs, val loss 3.058                                            |
| Base checkpoint        | `models/32k/40M/mini-llm-base-40M-35096steps.pt`                    |
| Assistant checkpoint   | `models/32k/40M/mini-llm-assistant-40M.pt`                          |
| Hugging Face           | `GautierP/MiniLLM-40M` (assistant) and `GautierP/MiniLLM-40M-base` (separate base repo) |
| Evaluation             | `mini-llm-40M-35096steps` (protocol v2, 2026-10-22)                 |
| Status                 | legacy, internal alpha                                              |

## Pages

- [Context](context/README.md) — why the 40M replaced the 34M and what it inherited.
- [Architecture](architecture/README.md) — shape, classic 32k tokenizer, prompt format.
- [Data](data/README.md) — corpus, token budget and SFT sources.
- [Training](training/README.md) — recipe, distillation option and checkpoint metadata.
- [Benchmarks](benchmarks/README.md) — protocol v2 scores and comparability caveats.

# Mini-LLM 34M (`mini-llm-34M`)

The first model of the family — the "1.0" of the small-assistant line (October 2026).
It is a 34M-parameter decoder on the 16k tokenizer at ctx 512, trained in a continued
run from a 6,000-step checkpoint. The 40M replaced it as the small size.

|                        |                                                                  |
| ---------------------- | ---------------------------------------------------------------- |
| Model                  | Mini-LLM 34M (`mini-llm-34M`)                                    |
| Family                 | Mini-LLM (1.0, internal alpha)                                   |
| Parameters             | 34,087,424 total; 25,698,816 non-embedding                       |
| Architecture           | decoder-only transformer: 8 layers, dim 512, 8 heads, FFN 1408, RMSNorm, RoPE, SwiGLU, tied embedding |
| Context length         | 512 tokens                                                       |
| Tokenizer              | 16k BPE, 16,384 tokens (`models/16k/tok.json`)                   |
| Pretraining            | 12,000 steps (continued from 6,000), ~0.20B tokens               |
| Base val loss          | 3.618 (continuation `val.bin`, see caveat)                       |
| Format stage           | none                                                             |
| SFT                    | 5,598 steps, val loss 3.194                                      |
| Base checkpoint        | `models/16k/mini-llm-base-34M-12000steps.pt`                     |
| Assistant checkpoint   | `models/16k/mini-llm-assistant-34M.pt`                           |
| Hugging Face           | no Hub repository named in the docs; local exports `exports/mini-llm-assistant-34M-hf/` and `exports/mini-llm-base-34M-12000steps-hf/` |
| Evaluation             | `mini-llm-34M-12000steps` (protocol v1, 2026-10-17)              |
| Status                 | legacy, internal alpha                                           |

## Pages

- [Context](context/README.md) — the 1.0 of the family, the continued run, why the 40M
  replaced it.
- [Architecture](architecture/README.md) — shape, 16k tokenizer, prompt format.
- [Data](data/README.md) — corpus, token budget and SFT sources.
- [Training](training/README.md) — recipe and checkpoint metadata.
- [Benchmarks](benchmarks/README.md) — protocol v1 scores and comparability caveats.

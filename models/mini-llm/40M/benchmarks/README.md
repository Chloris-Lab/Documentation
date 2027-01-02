# Benchmarks — Mini-LLM 40M

The only recorded evaluation is the protocol **v2** `small_lm` run of 2026-10-22 on
the native base checkpoint (`Petal/results/mini-llm-40M-35096steps/small_lm/20261022-203341/`).
The 40M is not in the protocol v3 line-up, so its scores are history, not part of the
current `reports/`.

| Suite                    | Status                                                                    |
| ------------------------ | ------------------------------------------------------------------------- |
| `small_lm` — protocol v2 | run 2026-10-22 (two runs, same scores) — [scores](small_lm.md)           |
| `small_lm` — protocol v3 | not run (not registered)                                                  |
| `chat` / diagnostics     | not run                                                                   |

## Caveats

- Protocol v2 predates `gsm8k_cot_zeroshot` and the 13-gram decontamination.
- The model was trained on the classic 32k tokenizer: only bits per byte (wikitext) is
  comparable with the 16k and `digit32k` models; its bits/byte (1.023) is better than
  the 70M's (1.067) and worse than the 150M's (0.941).
- The assistant was not evaluated; the table is the base model.

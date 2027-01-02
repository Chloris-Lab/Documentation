# Benchmarks — Mini-LLM 34M

The only recorded evaluation is the protocol **v1** `small_lm` run of 2026-10-17 on the
native base checkpoint (`Petal/results/mini-llm-34M-12000steps/small_lm/20261017-224241/`,
one of three v1 runs that day with the same values). The 34M is not in the protocol v3
line-up, so its scores are history, not part of the current `reports/`.

| Suite                    | Status                                                                    |
| ------------------------ | ------------------------------------------------------------------------- |
| `small_lm` — protocol v1 | run 2026-10-17 — [scores](small_lm.md)                                    |
| `small_lm` — protocol v2/v3 | not run (not registered)                                               |
| `chat` / diagnostics     | not run                                                                   |

## Caveats

- Protocol v1 predates protocol v2 (Linux-only CUDA runs, batch 4, 40M entry) and v3
  (`gsm8k_cot_zeroshot`, decontamination, private/public reports). It has no gsm8k
  column.
- The model was trained on the 16k tokenizer: only bits per byte (wikitext) is
  comparable with the 32k and `digit32k` models.
- The assistant was not evaluated; the table is the base model.

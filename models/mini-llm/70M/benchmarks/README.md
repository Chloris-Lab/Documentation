# Benchmarks — Mini-LLM 70M

The only recorded evaluation is the protocol **v2** `small_lm` run of 2026-10-22 on
the native base checkpoint (`Petal/results/mini-llm-70M-22000steps/small_lm/20261022-210421/`).
The 70M is not in the protocol v3 line-up: legacy native entries other than
`mini-llm-150M-base` were removed, so its scores are history, not part of the current
`reports/`.

| Suite                        | Status                                                    |
| ---------------------------- | --------------------------------------------------------- |
| `small_lm` — protocol v2     | run 2026-10-22 — [scores](small_lm.md)                    |
| `small_lm` — protocol v3     | not run (not registered)                                  |
| `chat` / diagnostics         | not run                                                   |

## Caveats

- Protocol v2 predates `gsm8k_cot_zeroshot` and the 13-gram decontamination.
- The model was trained on the 16k tokenizer: only bits per byte (wikitext) is
  comparable with the 32k and `digit32k` models.
- The run is not in `reports/`; the table is read directly from `results.json`.

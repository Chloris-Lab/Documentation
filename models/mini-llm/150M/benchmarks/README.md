# Benchmarks — Mini-LLM 150M

Mini-LLM 150M is the only Mini-LLM size that was re-evaluated after protocol v3:
the registry entry `mini-llm-150M-base` loads the base from
`GautierP/MiniLLM-150M` (`base/` subfolder, revision `6c218a1`) and appears in the
`private` report only — Mini-LLM is the internal alpha, so it is excluded from the
`public` view.

| Suite                                       | Status                                                       |
| ------------------------------------------- | ------------------------------------------------------------ |
| `small_lm` — protocol v3, HF base           | run 2026-11-16 — [scores](small_lm.md)                       |
| `small_lm` — protocol v2, native checkpoint | run 2026-10-22 — same scores as v3, kept in `results/mini-llm-150M-34332steps/` |
| `chat` / diagnostics                        | not run                                                      |

The assistant had no separate `small_lm` run in the v3 line-up: the registry evaluates
the base only.

## Comparability

- Protocol v3 adds `gsm8k_cot_zeroshot` and the 13-gram decontamination; this model's
  training data predates the filter, so its score is a legacy reference, not a
  like-for-like comparison with Petal 1's decontaminated training.
- The v3 report row is `0.941` bits/byte on wikitext vs `0.890` for
  `petal-1-150M-base` (base, 7.0B tokens, `digit32k`) — a different tokenizer lineage,
  so only bits/byte (and not loss) is comparable.

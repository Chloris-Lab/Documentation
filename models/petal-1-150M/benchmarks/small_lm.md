# `small_lm` — Petal 1 150M

Protocol v3, lm-eval 0.4.13, 0-shot, full test sets, batch 4, native context, CUDA.
Values are the primary metric of each task ± standard error, from the latest run of
each checkpoint. Source: `Petal/results/petal-1-150M-base/small_lm/20261117-195710/`
and `Petal/results/petal-1-150M/small_lm/20261117-163149/`, rendered in
`Petal/reports/public/with_base/small_lm_public.md`.

| Model              | Run date   | hellaswag (acc_norm) | arc_easy (acc_norm) | arc_challenge (acc_norm) | piqa (acc_norm) | winogrande (acc) | openbookqa (acc_norm) | sciq (acc_norm) | lambada_openai (acc) | wikitext (bits/byte, lower is better) | gsm8k (exact_match, flexible-extract) |
| ------------------ | ---------- | -------------------- | ------------------- | ------------------------ | --------------- | ---------------- | --------------------- | --------------- | -------------------- | ------------------------------------- | ------------------------------------- |
| `petal-1-150M-base` | 2026-11-17 | 0.336 ± 0.005 | 0.479 ± 0.010 | 0.261 ± 0.013 | 0.628 ± 0.011 | 0.519 ± 0.014 | 0.300 ± 0.021 | 0.685 ± 0.015 | 0.279 ± 0.006 | 0.890 | 0.012 ± 0.003 |
| `petal-1-150M` (assistant) | 2026-11-17 | 0.315 ± 0.005 | 0.424 ± 0.010 | 0.240 ± 0.012 | 0.603 ± 0.011 | 0.507 ± 0.014 | 0.274 ± 0.020 | 0.654 ± 0.015 | 0.205 ± 0.006 | 1.064 | 0.020 ± 0.004 |
| Random guessing     |            | 0.250 | 0.250 | 0.250 | 0.500 | 0.500 | 0.250 | 0.250 | 0.000 | — | 0.000 |

- Lower bits/byte is better; higher is better for the accuracy columns.
- The assistant is evaluated in base format (raw zero-shot, no chat template), so this
  table is not a measure of its chat quality.
- Tokens seen for both checkpoints: 6.996B; non-embedding parameters: 127.4M.
- The earlier assistant (`petal-1-150M-before-retrain.pt`, run of 2026-11-16) scored
  0.284 / 0.333 / 0.248 / 0.549 / 0.481 / 0.254 / 0.415 / 0.078 / 1.646 / 0.011 in the
  same column order — the reason for the re-SFT. The run is kept in
  `Petal/results/petal-1-150M/small_lm/20261116-151501/`, not in the current report.
- The score-against-tokens and score-against-non-embedding-parameters plots are in
  `Petal/reports/public/with_base/` (`small_lm_public_vs_tokens.png`,
  `small_lm_public_vs_params.png`).

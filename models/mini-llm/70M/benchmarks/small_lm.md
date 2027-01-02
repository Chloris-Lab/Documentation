# `small_lm` — Mini-LLM 70M

Base model `mini-llm-70M-22000steps`, protocol v2, lm-eval 0.4.13, 0-shot, full test
sets, CUDA, run 2026-10-22 in
`Petal/results/mini-llm-70M-22000steps/small_lm/20261022-210421/`. Protocol v2 has no
gsm8k column.

| Model                     | hellaswag | arc_easy | arc_challenge | piqa | winogrande | openbookqa | sciq | lambada_openai | wikitext (bits/byte) |
| ------------------------- | --------- | -------- | ------------- | ---- | ---------- | ---------- | ---- | -------------- | -------------------- |
| `mini-llm-70M-22000steps` | 0.285 ± 0.005 | 0.405 ± 0.010 | 0.232 ± 0.012 | 0.586 ± 0.011 | 0.515 ± 0.014 | 0.278 ± 0.020 | 0.579 ± 0.016 | 0.197 ± 0.006 | 1.067 |

Columns are the primary metric ± standard error: `acc_norm` for hellaswag, arc_easy,
arc_challenge, piqa, openbookqa and sciq; `acc` for winogrande and lambada_openai;
`bits_per_byte` (lower is better) for wikitext. Chance levels: 0.25 (hellaswag, arc,
openbookqa, sciq), 0.50 (piqa, winogrande), 0.0 (lambada). Tokens seen: 1.44B;
non-embedding parameters: 59.5M.

No assistant score exists: the assistant (val loss 2.718) was never evaluated under
protocol v2/v3.

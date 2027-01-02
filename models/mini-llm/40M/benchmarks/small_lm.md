# `small_lm` — Mini-LLM 40M

Base model `mini-llm-40M-35096steps`, protocol v2, lm-eval 0.4.13, 0-shot, full test
sets, CUDA, run 2026-10-22 in
`Petal/results/mini-llm-40M-35096steps/small_lm/20261022-203341/` (an earlier run the
same day, `20261022-194512/`, has identical values). Protocol v2 has no gsm8k column.

| Model                      | hellaswag | arc_easy | arc_challenge | piqa | winogrande | openbookqa | sciq | lambada_openai | wikitext (bits/byte) |
| -------------------------- | --------- | -------- | ------------- | ---- | ---------- | ---------- | ---- | -------------- | -------------------- |
| `mini-llm-40M-35096steps`  | 0.284 ± 0.005 | 0.426 ± 0.010 | 0.232 ± 0.012 | 0.588 ± 0.011 | 0.496 ± 0.014 | 0.280 ± 0.020 | 0.621 ± 0.015 | 0.195 ± 0.006 | 1.023 |

Columns are the primary metric ± standard error: `acc_norm` for hellaswag, arc_easy,
arc_challenge, piqa, openbookqa and sciq; `acc` for winogrande and lambada_openai;
`bits_per_byte` (lower is better) for wikitext. Chance levels: 0.25 (hellaswag, arc,
openbookqa, sciq), 0.50 (piqa, winogrande), 0.0 (lambada). Tokens seen: 4.60B;
non-embedding parameters: 25.7M.

No assistant score exists: the assistant (2 epochs, val loss 3.058) was never evaluated
under protocol v2/v3.

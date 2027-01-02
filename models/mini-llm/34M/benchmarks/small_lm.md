# `small_lm` — Mini-LLM 34M

Base model `mini-llm-34M-12000steps`, protocol v1, lm-eval, 0-shot, full test sets,
CUDA, run 2026-10-17 in
`Petal/results/mini-llm-34M-12000steps/small_lm/20261017-224241/` (earlier runs
`20261014-135803/` and `20261016-185842/` have the same values). Protocol v1 has no
gsm8k column.

| Model                      | hellaswag | arc_easy | arc_challenge | piqa | winogrande | openbookqa | sciq | lambada_openai | wikitext (bits/byte) |
| -------------------------- | --------- | -------- | ------------- | ---- | ---------- | ---------- | ---- | -------------- | -------------------- |
| `mini-llm-34M-12000steps`  | 0.270 ± 0.004 | 0.333 ± 0.010 | 0.222 ± 0.012 | 0.548 ± 0.012 | 0.515 ± 0.014 | 0.250 ± 0.019 | 0.486 ± 0.016 | 0.137 ± 0.005 | 1.289 |

Columns are the primary metric ± standard error: `acc_norm` for hellaswag, arc_easy,
arc_challenge, piqa, openbookqa and sciq; `acc` for winogrande and lambada_openai;
`bits_per_byte` (lower is better) for wikitext. Chance levels: 0.25 (hellaswag, arc,
openbookqa, sciq), 0.50 (piqa, winogrande), 0.0 (lambada). Tokens seen: 0.20B;
non-embedding parameters: 25.7M.

No assistant score exists: the assistant (5,598 SFT steps, val loss 3.194) was never
evaluated under protocol v1/v2/v3.

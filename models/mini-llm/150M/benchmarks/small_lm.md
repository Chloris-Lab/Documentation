# `small_lm` — Mini-LLM 150M

Base model, protocol v3, lm-eval 0.4.13, 0-shot, full test sets, batch 4, native
context 512, CUDA. Registry entry `mini-llm-150M-base`
(`GautierP/MiniLLM-150M`, subfolder `base`, revision
`6c218a122ce1a410bbe3cf5afe4b8504ae6e8684`), run `2026-11-16 15:55:26` in
`Petal/results/mini-llm-150M-base/small_lm/20261116-155526/`.

| Model                  | hellaswag | arc_easy | arc_challenge | piqa | winogrande | openbookqa | sciq | lambada_openai | wikitext (bits/byte) | gsm8k |
| ---------------------- | --------- | -------- | ------------- | ---- | ---------- | ---------- | ---- | -------------- | -------------------- | ----- |
| `mini-llm-150M-base`   | 0.331 ± 0.005 | 0.472 ± 0.010 | 0.255 ± 0.013 | 0.628 ± 0.011 | 0.517 ± 0.014 | 0.304 ± 0.021 | 0.689 ± 0.015 | 0.280 ± 0.006 | 0.941 | 0.003 ± 0.002 |

Columns are the primary metric ± standard error: `acc_norm` for hellaswag, arc_easy,
arc_challenge, piqa, openbookqa and sciq; `acc` for winogrande and lambada_openai;
`bits_per_byte` (lower is better) for wikitext; `exact_match, flexible-extract` for
gsm8k. Chance levels: 0.25 (hellaswag, arc, openbookqa, sciq), 0.50 (piqa, winogrande),
0.0 (lambada, gsm8k). Tokens seen: 4.50B; non-embedding parameters: 127.4M.

The earlier native run `mini-llm-150M-34332steps` (protocol v2, 2026-10-22,
`Petal/results/mini-llm-150M-34332steps/small_lm/20261022-205215/`) reported the same
nine task values (0.331 / 0.472 / 0.255 / 0.628 / 0.517 / 0.304 / 0.689 / 0.280 /
0.941) and has no gsm8k column; protocol v2 did not include it.

There is no assistant score: the assistant (2 epochs, val loss 2.780) was never run
under protocol v3, and the legacy 1.0 numbers in old reports are not kept here.

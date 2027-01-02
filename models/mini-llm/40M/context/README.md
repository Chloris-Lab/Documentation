# Context — Mini-LLM 40M

Mini-LLM 40M was added on 2026-10-19/22 as the successor of the 34M. It keeps the
34M's non-embedding shape (dim 512, 8 layers, 8 heads, FFN 1408) and adds a 32,768-token
vocabulary and a 1024-token context; it is the only Mini-LLM size besides the 150M on
the classic 32k lineage.

## Position in the family

- **Successor of 34M** — same non-embedding parameters (25,698,816), twice the
  embedding (32,768 × 512) and twice the context. The 34M and 40M base val losses are
  not comparable: different tokenizer and token count.
- **Matches or beats the 70M** — trained on ~4.6B tokens (three times the 70M's 1.44B)
  for 40% fewer parameters; its card states zero-shot scores at or above the 70M with
  ~115 tokens/parameter. In the protocol v2 table the 40M is better on arc_easy, sciq
  and wikitext, roughly equal on hellaswag, piqa and openbookqa.
- **Distillation option** — the code supports training a legacy student from the
  converted 150M base (`--teacher`, KD weight 0.5, temperature 2.0; the teacher is the
  classic 32k 150M). The HF card of the published 40M does not say whether it was
  distilled, so this is not recorded here.
- **Replaced by 150M as the next step** — Petal 1 starts with the 150M recipe; the
  future Petal 1 40M will move to the `digit32k` lineage and be distilled from Petal 1
  150M instead (a `digit32k` student cannot use the legacy 150M teacher).
- **Legacy recipe** — 2 SFT epochs, single-turn `User:` / `Assistant:`, no format
  stage, no system prompt, no decontamination filter (added 2026-11-14, after training).

## Continued training history

The docs keep two `--init` examples on the 40M: continuing from a 30,000-step base for
6,000 more steps (`mini-llm-base-40M-12000steps.pt`) and the `prep` mix change that
goes with it. The published 40M base is the 35,096-step run on the 4.6B-token mix.

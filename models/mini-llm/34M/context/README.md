# Context — Mini-LLM 34M

Mini-LLM 34M is where the lab's assistant line started: the first model trained
through the full `prep → pretrain → sft → chat` pipeline (2026-10-10 onward), before
the 70M and 150M cloud runs. The docs call it the 1.0 of the small-assistant family;
the 40M is its successor.

## Position in the family

- **1.0 architecture** — `dim=512, layers=8, heads=8, ffn=1408`, 16k vocabulary, ctx
  512, 34,087,424 parameters (25,698,816 non-embedding). The 40M keeps this
  non-embedding shape and only grows the embedding and context.
- **Continued run** — the published 34M base is a continuation (`--init` from a
  6,000-step checkpoint) to 12,000 steps on a new data mix. `prep` keeps the validation
  set stable only as long as the vocabulary, tokenizer and lineage do not change; its
  `val.bin` differs from the earlier runs, so the 34M base val loss (3.618) is not
  directly comparable across data mixes.
- **First measured model** — its protocol v1 `small_lm` run (2026-10-17) is the oldest
  result kept in `results/`; it is what the 70M and 150M were compared against first.
- **Dropped from the current line-up** — protocol v3 evaluates no 34M; its scores are
  history and the 16k lineage is no longer trained ("new runs are 40M or 150M").
- **Legacy recipe** — single-turn SFT, no format stage, no system prompt, no
  decontamination filter (added 2026-11-14, after training).

## Successor

The 40M (2026-10-19) reuses the 34M's non-embedding shape with a 32k vocabulary and a
1024-token context; see [Mini-LLM 40M](../../40M/context/README.md).

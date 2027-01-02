# Data — Mini-LLM 70M

Shared sources and filtering are described in the [Mini-LLM overview](../../README.md)
and in [Petal data](../../../../Petal/data.md).

## Pretraining

- **Sources**: FineWeb-Edu (`sample-10BT`) + Wikipedia (`20231101.en`), 70/30 by
  document.
- **Tokenized with**: 16k BPE (`models/16k/tok.json`).
- **Seen by the model**: 1,441,792,000 tokens — 22,000 steps × 65,536 tokens per step
  (~1.44B).
- **Decontamination**: none. Trained in October 2026, before the 13-gram filter against
  the `small_lm` test splits (added 2026-11-14). The prepared-token count and
  `data/meta.json` of that run are not preserved in the docs.

## SFT mix

Legacy single-turn recipe:

- Dolly-15k, without the context variant.
- No Robots.
- OpenAssistant oasst2 (single turn).
- alpaca-cleaned (AI-written), capped at 15% of supervised tokens.
- `identity.py`: identity, small talk, limits and plain arithmetic examples.

No GSM8K, no Dolly-with-context, no system-prompt variations, no date examples, no
synthetic instruction/honesty/language/maths generators, no multi-turn conversations,
no raw-text replay. The saved assistant is epoch 2 of a 3-epoch schedule (step 3,800),
val loss 2.718.

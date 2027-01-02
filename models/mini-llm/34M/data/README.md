# Data — Mini-LLM 34M

Shared sources and filtering are described in the [Mini-LLM overview](../../README.md)
and in [Petal data](../../../../Petal/data.md).

## Pretraining

- **Sources**: FineWeb-Edu (`sample-10BT`) + Wikipedia (`20231101.en`), 70/30 by
  document, mixed from the 2026-10-11 data change onward.
- **Tokenized with**: 16k BPE (`models/16k/tok.json`).
- **Seen by the model**: 196,608,000 tokens (~0.20B) over 12,000 steps, i.e. 16,384
  tokens per step.
- **Validation set**: the continuation has its own `val.bin` (new data mix); base val
  losses are not directly comparable across mixes.
- **Decontamination**: none. Trained in October 2026, before the 13-gram filter against
  the `small_lm` test splits (added 2026-11-14).

## SFT mix

Legacy single-turn recipe:

- Dolly-15k, without the context variant.
- No Robots.
- OpenAssistant oasst2 (single turn).
- alpaca-cleaned (AI-written), capped at 15% of supervised tokens.
- `identity.py`: identity, small talk, limits and plain arithmetic examples.

No GSM8K, no Dolly-with-context, no system-prompt variations, no date examples, no
synthetic instruction/honesty/language/maths generators, no multi-turn conversations,
no raw-text replay. The assistant was fine-tuned for 5,598 steps, val loss 3.194.

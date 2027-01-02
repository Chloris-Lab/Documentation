# Data — Mini-LLM 40M

Shared sources and filtering are described in the [Mini-LLM overview](../../README.md)
and in [Petal data](../../../../Petal/data.md).

## Pretraining

- **Sources**: FineWeb-Edu (`sample-10BT`) + Wikipedia (`20231101.en`), 70/30 by
  document.
- **Tokenized with**: classic 32k BPE (`models/32k/tok.json`).
- **Prepared tokens**: 4.6B (`PREP_MILLIONS=4600`).
- **Seen by the model**: 4,600,268,800 tokens — 35,096 steps × 131,072 tokens per step
  (~4.60B, ~108 tokens per parameter, ~115 per nominal 40M).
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
no raw-text replay. The assistant was fine-tuned for 2 epochs, val loss 3.058.

# Data — Mini-LLM 150M

Shared sources and filtering are described in the [Mini-LLM overview](../../README.md)
and in [Petal data](../../../../Petal/data.md).

## Pretraining

- **Sources**: FineWeb-Edu (`sample-10BT`) + Wikipedia (`20231101.en`), 70/30 by
  document.
- **Tokenized with**: classic 32k BPE (`models/32k/tok.json`), document-level mix.
- **Seen by the model**: 4,499,963,904 tokens — 34,332 steps × 131,072 tokens per step
  (~4.50B, ~29 tokens per parameter).
- **Decontamination**: none. This model was trained in October 2026, before the 13-gram
  filter against the `small_lm` test splits (added 2026-11-14). The prepared-token count
  and the `data/meta.json` of that run are not preserved in the docs.

## SFT mix

Legacy recipe (single-turn):

- Dolly-15k, without the context variant.
- No Robots.
- OpenAssistant oasst2 (single turn; whole-thread multi-turn came with Petal 1).
- alpaca-cleaned (AI-written), capped at 15% of supervised tokens.
- `identity.py`: identity, small talk, limits and plain arithmetic examples.

No GSM8K, no Dolly-with-context, no system-prompt variations, no date examples, no
synthetic instruction/honesty/language/maths generators, no multi-turn conversations,
no raw-text replay — all of these belong to the Petal 1 recipe. The SFT run used 2
epochs; the saved assistant is epoch 2/2 at step 3,880, val loss 2.780.

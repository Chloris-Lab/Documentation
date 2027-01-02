# Context — Mini-LLM 150M

Mini-LLM 150M was the largest model of the 1.0 generation, trained on 2026-10-16/17 on
a cloud GPU. It shares the shape of Petal 1 150M (18 layers, dim 768, 12 heads, FFN
2048) but was trained on the classic 32k tokenizer at ctx 512, with a single-turn SFT
and no format stage.

## Position in the family

- Third 1.0 model after 34M and 70M, and the only 1.0 size on the classic 32k
  tokenizer (34M and 70M use 16k); its 32k lineage was introduced for it.
- **Teacher for 40M** — the converted copy `models/32k/150M/teacher-150M-base.pt`
  (downloaded from `GautierP/MiniLLM-150M`, subfolder `base/`, checked against a pinned
  hash and verified against the HF logits) is the frozen teacher for the legacy
  distillation path (`--teacher`, KD weight 0.5, temperature 2.0). A `digit32k` student
  such as Petal 1 40M cannot use it: the tokenizer and context do not match, so Petal 1
  150M becomes the teacher for any future Petal 1 40M instead.
- **Replaced by Petal 1 150M** — see the [context of Petal 1 150M](../../../petal-1-150M/context/README.md#why-a-new-150m)
  for the side-by-side table. The main changes: `digit32k` tokenizer, 2048-token
  context, 7.0B pretraining tokens instead of 4.5B, 13-gram decontamination, a 600-step
  format stage, a `System:` prompt with date and persona, multi-turn SFT, GSM8K, and
  15% raw-text replay.

## Version details

- **SFT** — 2 epochs over the legacy mix (Dolly-15k without context, No Robots, oasst2,
  alpaca-cleaned ≤15%, identity/small-talk and arithmetic examples); the saved
  assistant is epoch 2/2, step 3,880, val loss 2.780.
- **Why it overfit at 2 epochs** — the later Petal 1 recipe notes that the 150M SFT run
  overfit at 2 epochs and lost 15–25 points on lambada/sciq/piqa without replay; Petal 1
  therefore uses 1 epoch and 15% raw-text replay.
- **Evaluation** — first evaluated as the native checkpoint
  `mini-llm-150M-34332steps` under protocol v2 (2026-10-22), then re-evaluated as
  `mini-llm-150M-base` from the Hugging Face repository under protocol v3 (2026-11-16)
  for the public/private comparison. Both give the same scores. Mini-LLM entries are
  excluded from the `public` report view.
- **Trained before the filter** — the 13-gram decontamination filter was added on
  2026-11-14, so the pretraining corpus of this model was not filtered against the
  benchmark test sets. Its protocol v3 score is still reported as the legacy reference.

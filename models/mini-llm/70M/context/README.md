# Context — Mini-LLM 70M

Mini-LLM 70M is the middle size of the 1.0 generation: trained on the cloud on
2026-10-16, it follows the 34M (the 1.0 of the family) and precedes the 150M. It stays
on the 16k tokenizer at ctx 512.

## Position in the family

- **Same lineage as the 34M** — both are 16k models with context 512, so their val
  losses are comparable (3.618 for the 34M, 3.030 for the 70M), unlike the 32k models.
- **Overtaken by the 40M** — the 40M, built on the classic 32k lineage with ctx 1024
  and ~4.6B tokens, reaches or exceeds the 70M's zero-shot scores with 40% fewer
  parameters. After the 40M, new runs target 40M or 150M only; the 70M and 34M presets
  are kept unchanged so their checkpoints still load.
- **No Petal 1 successor** — Petal 1 starts with the 150M recipe; there is no Petal 1
  70M. When Petal 1 moves to a smaller size it will be a 40M on the `digit32k` lineage,
  not a 70M.
- **Legacy recipe** — 2 SFT epochs, single-turn `User:` / `Assistant:`, no format
  stage, no system prompt, no decontamination filter (added 2026-11-14, after training).

## Why it was dropped from the eval line-up

Protocol v3 keeps a single native-equivalent legacy entry (`mini-llm-150M-base`) for
the comparison table and removes the other legacy native entries. The 70M's only
numbers are its protocol v2 run from 2026-10-22; they are kept as history on this page
and in the raw `results/` directory, not in the current reports.

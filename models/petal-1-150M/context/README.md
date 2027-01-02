# Context — Petal 1 150M

Petal 1 150M is the release that closes the Mini-LLM alpha and opens the Petal
generation. It is not a different size from the old 150M: it is the same 152M shape,
retrained on a new tokenizer lineage, a longer context and the Petal 1 post-training
recipe.

## Why a new 150M

Mini-LLM 150M (1.0) was trained in October 2026 on the classic 32k tokenizer at ctx
512, before the decontamination filter and with a single-turn `User:` / `Assistant:`
SFT. Petal 1 keeps the 152M architecture but changes everything around it:

| Aspect             | Mini-LLM 150M (1.0)                              | Petal 1 150M                                                    |
| ------------------ | ------------------------------------------------ | --------------------------------------------------------------- |
| Tokenizer          | classic 32k                                      | `digit32k` (digits split, one token per digit)                  |
| Context            | 512 tokens                                       | 2048 tokens                                                     |
| Pretraining        | 34,332 steps, ~4.5B tokens                        | 53,375 steps, ~7.0B tokens                                      |
| Data filter        | none (trained before the filter existed)          | 13-gram decontamination against every `small_lm` test split     |
| Format stage       | none                                              | `midtrain`, 600 steps, prompt tokens masked, 30% replay         |
| Prompt format      | `User: …\nAssistant:` single turn                 | `System:` with default persona + date, `User:`, `Assistant:`; up to four answered turns |
| SFT                | 2 epochs, single-turn chat sources                | 1 epoch, 15% raw-text replay, family caps, GSM8K, Dolly with context, multi-turn conversations, system-prompt variations, dates, deterministic synthetic generators |
| Evaluation         | re-run in v3 only as `mini-llm-150M-base` (HF)    | pinned in v3 as `petal-1-150M-base` and `petal-1-150M`, `public: true` |

## Timeline

- **2026-10-23** — the 150M Petal recipe is written in Petal: `digit32k` tokenizer
  lineage, ctx 2048, 53,375 steps (~7B tokens), GSM8K, Dolly with context, multi-turn,
  hybrid math, system-prompt obedience variations.
- **2026-11-03** — `midtrain` adds the format stage between pretraining and SFT.
- **2026-11-14** — rebrand to Chloris / Petal (`petal-*` release files, package 0.2.0,
  HF format `petal_llm`); 13-gram decontamination of the corpus and the SFT mix;
  protocol v3 (adds `gsm8k_cot_zeroshot`, private/public reports).
- **2026-11-16** — pretraining, format stage and first SFT complete; protocol v3
  `small_lm` runs for the base and the assistant, the references and Mini-LLM 150M.
- **2026-11-17** — the assistant is retrained (re-SFT: 15% replay, lr 1e-4, 1 epoch)
  after the first SFT showed regressions (identity leak, no replay, learning rate too
  high). The new checkpoint is re-pinned in `models.yaml` and the report regenerated.
- **2026-11-18** — reports are regenerated with Petal in the `public` view
  (`public: true`).

## Versions of the assistant

Two assistant checkpoints exist and both are documented:

- `petal-1-150M-before-retrain.pt` — the first SFT result: epoch 2/2, step 18,706,
  SFT val loss 3.210. Evaluated as `petal-1-150M-assistant` on 2026-11-16
  (`results/petal-1-150M/small_lm/20261116-151501/`). Exported locally as
  `Petal/exports/petal-1-150M-hf-before-retrain/`. Kept on disk, no longer pinned.
- `petal-1-150M.pt` — the current assistant: epoch 1/1, step 9,065, SFT val loss
  2.437. Evaluated on 2026-11-17 (`results/petal-1-150M/small_lm/20261117-163149/`)
  and pinned in `models.yaml`.

The base checkpoint did not change between the two: both assistants were trained from
`petal-1-150M-base-53375steps.pt` via the 600-step format stage.

## Naming

Petal 1 is the public release; Mini-LLM stays the private internal alpha. In the code,
`mini_llm` is still importable as an alias of `petal`, and legacy `mini-llm-*`
checkpoints remain loadable. "1.0" in the old docs refers to the Mini-LLM generation
(34M/70M/150M), not to Petal 1.

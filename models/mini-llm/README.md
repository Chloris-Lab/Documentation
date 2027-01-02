# Mini-LLM

**Mini-LLM** was the lab's internal alpha name before the rebrand to **Chloris /
Petal** (2026-11-14). Its models were trained between mid-October and late October
2026: the 1.0 generation (34M, 70M, 150M) and the 40M successor of 34M. They are kept
here as history — the code, the checkpoints and the Hugging Face repositories still
carry the `mini-llm` name, and `mini_llm` remains importable as an alias of `petal`.

## Sizes

| Folder                 | Model          | Context | Tokenizer            | Pretraining                  | Base val loss | Assistant val loss |
| ---------------------- | -------------- | ------- | -------------------- | ---------------------------- | ------------- | ------------------ |
| [34M](34M/README.md)   | Mini-LLM 34M   | 512     | 16k (16,384)         | 12,000 steps, ~0.20B tokens  | 3.618         | 3.194              |
| [40M](40M/README.md)   | Mini-LLM 40M   | 1024    | classic 32k (32,768) | 35,096 steps, ~4.60B tokens  | 3.202         | 3.058              |
| [70M](70M/README.md)   | Mini-LLM 70M   | 512     | 16k (16,384)         | 22,000 steps, ~1.44B tokens  | 3.030         | 2.718              |
| [150M](150M/README.md) | Mini-LLM 150M  | 512     | classic 32k (32,768) | 34,332 steps, ~4.50B tokens  | 2.941         | 2.780              |

All four share the same decoder-only architecture (RMSNorm, RoPE, causal attention,
SwiGLU, tied embedding) and are trained from scratch; they differ in width, depth,
vocabulary and context. Base val losses are only comparable across models that share
the same tokenizer lineage and validation set.

## What was shared

- **Pretraining data** — FineWeb-Edu + Wikipedia, 70/30 by document; no third source.
- **Token budget** — Mini-LLM 34M was a continued run (`--init` from a 6,000-step
  checkpoint) on a fresh data mix, so its `val.bin` is not the one of the other runs.
- **SFT** — Dolly-15k (without context), No Robots, OpenAssistant oasst2,
  alpaca-cleaned (AI-written, capped at 15% of supervised tokens), identity/small-talk
  and arithmetic examples. 2 epochs for 40M and 150M; the 70M assistant is the epoch
  2/3 checkpoint, and the 34M assistant is recorded by its step count (5,598 steps).
- **Prompt format** — single-turn `User: <question>\nAssistant:`, no system line.
- **Export** — Hugging Face format with `model_type: mini_llm` (`configuration_mini_llm.py`,
  `modeling_mini_llm.py`, `trust_remote_code`). Legacy assistant exports use the
  `User:` / `Assistant:` chat template with no default system prompt.

## What they do not have

Mini-LLM predates most of the Petal 1 recipe:

- **No decontamination filter** — the 13-gram filter against the `small_lm` test sets
  was added on 2026-11-14, after these models were trained.
- **No format stage** — `midtrain` (2026-11-03) was introduced for Petal 1.
- **No `System:` prompt, no default persona, no date injection, no GSM8K, no Dolly
  with context, no multi-turn conversations, no synthetic instruction/honesty/language
  generators, no raw-text replay in SFT.**
- **No protocol v3 numbers** for 34M, 40M and 70M: their only runs are protocol v1
  (34M) or v2 (40M, 70M, 150M) and are not in the current `reports/`. The one
  exception is Mini-LLM 150M: its base is re-evaluated in protocol v3 under the
  registry name `mini-llm-150M-base` (Hugging Face `GautierP/MiniLLM-150M`, `base/`),
  and it stays out of the `public` report view because it is the internal alpha.

## Naming on disk

Checkpoints keep their legacy names and lineage folders:

```
models/16k/mini-llm-base-34M-12000steps.pt      models/16k/mini-llm-assistant-34M.pt
models/16k/mini-llm-base-70M-22000steps.pt      models/16k/mini-llm-assistant-70M.pt
models/32k/40M/mini-llm-base-40M-35096steps.pt  models/32k/40M/mini-llm-assistant-40M.pt
models/32k/150M/mini-llm-base-150M-34332steps.pt models/32k/150M/mini-llm-assistant-150M.pt
```

The 34M and 70M checkpoints live directly under `models/16k/`; 40M and 150M have their
own subfolder under `models/32k/`. Tokenizers sit one level up (`models/16k/tok.json`,
`models/32k/tok.json`). Only the tokenizers are tracked in the Petal git repository;
the `.pt` files are local/cold-storage artifacts, and the Hugging Face repositories
named in the model cards are the published copies where one exists (34M has local
exports only, with no Hub repository named in the docs).

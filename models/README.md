# Models

A record of every model the lab has trained, what it saw, how it was trained and what
it scored. Each model has its own folder with the same five aspects, so nothing about
a past run is lost even when the code or the recipe moves on.

## Index

| Folder                                 | Model            | Family                       | Parameters (total / non-embedding) | Context | Tokenizer                  | Pretraining tokens | Status              |
| -------------------------------------- | ---------------- | ---------------------------- | ---------------------------------- | ------- | -------------------------- | ------------------ | ------------------- |
| [petal-1-150M](petal-1-150M/README.md) | Petal 1 150M     | Petal 1 (current release)    | 152.6M / 127.4M                    | 2048    | `digit32k` (32,768 tokens) | ~7.00B             | public release      |
| [mini-llm/150M](mini-llm/150M/README.md) | Mini-LLM 150M  | Mini-LLM (1.0, internal alpha) | 152.6M / 127.4M                  | 512     | classic 32k (32,768)       | ~4.50B             | legacy              |
| [mini-llm/70M](mini-llm/70M/README.md) | Mini-LLM 70M       | Mini-LLM (1.0)               | 70.0M / 59.5M                      | 512     | 16k (16,384)               | ~1.44B             | legacy              |
| [mini-llm/40M](mini-llm/40M/README.md) | Mini-LLM 40M       | Mini-LLM (successor of 34M)  | 42.5M / 25.7M                      | 1024    | classic 32k (32,768)       | ~4.60B             | legacy              |
| [mini-llm/34M](mini-llm/34M/README.md) | Mini-LLM 34M       | Mini-LLM (1.0)               | 34.1M / 25.7M                      | 512     | 16k (16,384)               | ~0.20B             | legacy              |

Non-embedding parameters are total parameters minus the tied `vocab × dim` embedding.
All models share the same decoder-only architecture (RMSNorm, RoPE, causal attention,
SwiGLU, tied embedding) and are trained from scratch — see the
[Petal architecture page](../Petal/architecture.md) for the schema.

## Tokenizer lineages

Checkpoints are grouped on disk by the tokenizer they were trained with, and scores are
only comparable inside a lineage (compare across lineages with bits per byte):

- **`16k`** — 16,384-token BPE, ctx 512: Mini-LLM 34M and 70M.
- **classic `32k`** — 32,768-token BPE, the 16k tokenizer with a larger vocabulary:
  Mini-LLM 40M (ctx 1024) and Mini-LLM 150M (ctx 512).
- **`digit32k`** — same 32,768-token vocabulary with a pre-tokenizer that splits every
  digit into its own token: Petal 1 150M (ctx 2048).

Mini-LLM 40M is the successor of 34M (same non-embedding shape, bigger vocabulary,
longer context). Petal 1 150M is the successor of Mini-LLM 150M: it keeps the size but
moves to the `digit32k` lineage, doubles the context, and adds the format stage and the
Petal 1 SFT recipe.

## Mini-LLM

[Mini-LLM](mini-llm/README.md) was the internal alpha name of the lab before the
rebrand to **Chloris / Petal**. Its four sizes (34M, 40M, 70M, 150M) and their
assistants were built between mid-October and late October 2026, before the 13-gram
decontamination filter and protocol v3 existed. They are kept here as history: the
`mini_llm` package name still works as an alias of `petal`, and legacy `mini-llm-*`
checkpoints stay loadable.

## Inside a model folder

Every model folder follows the same layout:

| Path                     | What it answers                                                                 |
| ------------------------ | ------------------------------------------------------------------------------- |
| `README.md`              | identity card: size, context, files, hashes, release status                     |
| `context/README.md`      | why the model exists, its history, what changed versus its predecessor          |
| `architecture/README.md` | shape, context window, tokenizer, prompt format, generation defaults            |
| `data/README.md`         | what it saw: pretraining corpus, token counts, SFT mix and caps                 |
| `training/README.md`     | recipe: steps, batch, learning rate, stages, seed, checkpoint metadata          |
| `benchmarks/README.md`   | which suites exist, whether they are comparable, and links to the raw runs      |
| `benchmarks/small_lm.md` | the `small_lm` scores for that model                                            |

## Where the numbers come from

- `Petal/models.yaml` — registry of evaluated models, pins and token counts.
- `Petal/results/<model>/<suite>/<timestamp>/` — raw runs (`results.json`, `meta.json`).
- `Petal/reports/` — generated `small_lm` reports (`private` and `public`, with and
  without the baseline).
- `Petal/cloud/run.sh` — the recipes per size.
- `Petal/src/petal/` — architecture, tokenizer, prompt format, data mix.

When a checkpoint, a result or a recipe changes, update the model's folder in the same
session. A fact that has no source on disk is written as "not recorded" rather than
guessed.

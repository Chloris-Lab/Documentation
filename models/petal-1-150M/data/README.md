# Data — Petal 1 150M

Sources and filtering are described once in [Petal data](../../../Petal/data.md). This
page records what this particular model saw.

## Pretraining corpus

Prepared by `prep` with the `digit32k` tokenizer (`data/meta.json` of the run):

| Field                       | Value                                              |
| --------------------------- | -------------------------------------------------- |
| `vocab` / `lineage`         | 32,768 / `digit32k`                                |
| `tokenizer_sha256`          | `32d8c68e…aaca99`                                  |
| `seed`                      | 1                                                  |
| `min_doc_tokens`            | 200                                                |
| `train_tokens`              | 7,300,071,949                                      |
| `val_tokens`                | 999,954                                            |
| `train_bytes`               | 31,447,591,926 (≈ 4.31 bytes/token)                |
| `skipped_short_docs`        | 1,167,470                                          |
| `skipped_contaminated_docs` | 971                                                |
| `complete`                  | true                                               |

| Source                                                              | Weight (by document) | Documents | Tokens        | Token share |
| ------------------------------------------------------------------- | -------------------- | --------- | ------------- | ----------- |
| [FineWeb-Edu](https://huggingface.co/datasets/HuggingFaceFW/fineweb-edu) `sample-10BT` | 70% | 4,907,672 | 5,614,262,773 | 76.9%       |
| [Wikipedia](https://huggingface.co/datasets/wikimedia/wikipedia) `20231101.en`         | 30% | 1,537,123 | 1,685,809,176 | 23.1%       |

- The 70/30 draw is by document; Wikipedia keeps fewer tokens per kept document, so the
  realized token share is 76.9% / 23.1%.
- Documents shorter than 200 tokens are dropped before the split.
- There is deliberately no third source: at 150M parameters, more encyclopedic text
  does not fit; the two sources teach the distribution of English.
- Both the corpus and the tokenizer training data are filtered against the 13-gram
  sets of every `small_lm` test split: a single shared 13-gram drops the document
  (971 documents dropped here).
- `val.bin` is written once and reused untouched; `data/val_docs.json` keeps the hashes
  of the validation documents and the tokenizer hash.

## What the model actually saw

- Pretraining: **6,995,968,000 tokens** — 53,375 steps × 131,072 tokens per step, about
  one pass over the 7.3B prepared tokens and ~46 tokens per parameter.
- The 600-step format stage and SFT see the SFT mix below (plus raw-text replay from
  `data/train.bin`).
- The reported `tokens_seen` in the registry is 6,995,968,000 for both the base and the
  assistant.

## SFT mix

All English. The human-written sources are downloaded from Hugging Face; the filter and
the filter is in `data/filters.py`, the mix in `data/mix/`, and the generators in `data/generators/`.

- **Dolly-15k** — questions and answers, with and without context (the context variant
  is Petal 1 only).
- **No Robots** — 10,000 instructions, including chat-style prompts and multi-turn
  exchanges (up to four turns).
- **OpenAssistant oasst2** — English, top-ranked answers, whole threads up to four
  turns.
- **alpaca-cleaned** — AI-written (OpenAI), capped at **15%** of supervised tokens.
- **GSM8K** — grade-school word problems filtered to at most 2 reasoning steps and 80
  words (~4k examples).
- **Synthetic generators** (`data/generators/`, deterministic by seed):
  arithmetic and short maths (tables 1–12 held to ~10% of the math mix, add/sub with
  rounding echo, products split by factor, exact divisions, narrative word problems,
  short logic, mini-skills), instructions (24,000), honesty/grounding (20,000),
  language (12,000), each drawn with fixed per-family quotas.
- **Identity and system prompts** — `data/identity.py` (identity, small talk, limits,
  plain arithmetic) and `data/system_prompts.py` (default system prompt with date,
  format variations, paraphrases, dates over 2024–2027).

Caps, all as shares of **supervised tokens**:

| Family                   | Cap   |
| ------------------------ | ----- |
| AI-written (alpaca)      | 15%   |
| maths (GSM8K + synthetic) | 20%  |
| instruction / style      | 12%   |
| honesty                  | 6%    |
| language                 | 8%    |
| raw-text replay          | 15% of microbatches |

Validation is 500 examples stratified across six families (chat, instruction, honesty,
language, maths, identity). The format stage uses a chat-only slice of the same recipe
(no GSM8K, no synthetic arithmetic/stories/logic/word problems), with 30% raw-text
replay and the same 15% AI cap.

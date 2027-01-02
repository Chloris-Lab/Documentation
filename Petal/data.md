# Data

## Pretraining

Streamed and shuffled, 70/30 by **document** count, which lands near 69/31 **by token**
with the 32k tokenizer (a FineWeb-Edu document averages ~990 tokens, a Wikipedia
article ~1 050, so the two sources weigh about the same per document). With the Petal 1
digit-split tokenizer the realized share measured in `data/meta.json` is 76.9 %
fineweb-edu / 23.1 % wikipedia by token — the 70/30 draw is correct per document, but
Wikipedia articles average fewer kept tokens in that corpus (see
`skipped_contaminated_docs` and `skipped_short_docs` in `data/meta.json`):

- [FineWeb-Edu](https://huggingface.co/datasets/HuggingFaceFW/fineweb-edu)
  (`sample-10BT`): educational web pages written by humans.
- [Wikipedia](https://huggingface.co/datasets/wikimedia/wikipedia) (`20231101.en`):
  encyclopedia articles written by humans, for factual knowledge.

Documents shorter than `MIN_DOC_TOKENS` (200 tokens) are dropped before the split:
Wikipedia has a long tail of stubs (median ~340 tokens) that spend tokens without
teaching much.

There is deliberately no third source. At 40M parameters the model can hold roughly
10 MB of facts, while the sources are gigabytes: more encyclopedic text does not fit.
What fits is the distribution of English, the conversation format, and narrow skills
(arithmetic, lists, dates) — the first comes from these two sources, the rest from the
SFT mix below.

## Decontamination

Both the pretraining corpus and the SFT mix are filtered against the evaluation suites
before any document is written:

- Normalization: lower case, punctuation folded to spaces, whitespace collapsed.
- Each document (and each SFT question, including multi-turn user turns and the GSM8K
  train questions) is checked against the **13-gram exact** sets of every test split in
  `small_lm`; a single shared 13-gram drops the document.
- The filter runs on tokenizer training data as well (`train_tokenizer`), and on the SFT
  mix via `prep`/`sft`; `--no-decontam` disables it explicitly and is not acceptable for
  reported runs. `data/meta.json` records `skipped_contaminated_docs`.
- The frozen `chat` evaluation suite (`suites/chat/*.jsonl`) and the frozen diagnostic
  set (`suites/diagnostics/behaviour.jsonl`) are held out by construction: their prompts
  are disjoint from the identity, format, arithmetic, word-problem, date, uncertainty,
  instruction, honesty, language and logic training generators, and the test suite
  verifies that disjointness; generated items sharing a 13-gram with the frozen `chat`
  files are also dropped at mix time. The 13-gram filter above applies to the
  `small_lm` benchmark sets.
- `prep` writes `skipped_contaminated_docs` into `data/meta.json` only since the filter
  exists, so its absence is a reliable signature of a pre-decontamination prep. When
  `prep` is asked to reuse a tokenizer that already exists, it warns — and refuses to
  proceed on top of such a `meta.json` (the tokenizer and `val.bin` would be reused
  unfiltered) unless `--allow-stale` is passed explicitly. It is never acceptable for
  reported runs.

The benchmark sets checked are HellaSwag, ARC-Easy, ARC-Challenge, PIQA, WinoGrande,
OpenBookQA, SciQ, lambada_openai, wikitext-103-raw-v1 (test) and GSM8K (test), each
loaded from Hugging Face at filter time.

## Mixture accounting and a stable validation set

`prep` counts what it wrote, per source, and stores it in `data/meta.json`:
`train_tokens`, `train_bytes`, `sources[].docs/tokens/bytes`, `seed`,
`min_doc_tokens` and `complete` (false when a source ran dry before the target).
`pretrain` reads it back to print the token share and the number of passes over each
source, `bytes/token`, and `bits/byte` next to every validation loss.

`val.bin` is written **once**. `prep` records the hash of every validation document in
`data/val_docs.json`, together with the vocabulary, the lineage and the tokenizer
`sha256`; later runs reuse `val.bin` untouched and keep those documents out of
`train.bin`. A later `prep` changes the training mix but never the validation set, so
validation losses stay comparable across `prep` runs — including the `--init`
continuation below — as long as the vocabulary, the tokenizer and the lineage do not
change. When any of the three differs, `prep` says so and rebuilds `val.bin`; a
`val_docs.json` written before the tokenizer hash was recorded keeps its `val.bin` and
gets the current hash. Moving `data/` aside starts a new validation set too.

## SFT

Sources (all English):

- [databricks-dolly-15k](https://huggingface.co/datasets/databricks/databricks-dolly-15k):
  questions and answers written by Databricks employees.
  - Without context: general instruction following.
  - **With context** (Petal 1 only): the provided passage is part of the user turn, so the
    model learns to answer from a text it is given (close to open-book QA). The
    legacy recipe drops these; Petal 1 keeps them.
- [No Robots](https://huggingface.co/datasets/HuggingFaceH4/no_robots): 10,000
  instructions written by professional annotators, including chat-style prompts.
  Petal 1 also keeps multi-turn exchanges (up to four turns) as full conversations.
- [OpenAssistant oasst2](https://huggingface.co/datasets/OpenAssistant/oasst2):
  volunteer-written conversations. Only English, top-ranked answers. Petal 1 follows
  whole threads (up to four turns: question → top answer → follow-up → top answer).
- [alpaca-cleaned](https://huggingface.co/datasets/yahma/alpaca-cleaned): **AI-written**
  (generated with an OpenAI model). It adds short, simple answers, but it is capped so
  that it never exceeds 15% of the **supervised tokens** of the chat mix
  (`AI_MAX_SHARE` in `data/mix/config.py`, `--ai-share`; `SFT_AI_SHARE` / `MID_AI_SHARE` in
  `cloud/run.sh`); human data always dominates. The cap shuffles candidates with a
  fixed seed before keeping a prefix, so the same sources always give the same mix.
- [gsm8k](https://huggingface.co/datasets/openai/gsm8k) (Petal 1 only): grade-school word
  problems, filtered to at most 2 reasoning steps and 80 words, ~4k examples. The
  real-language bridge between the synthetic arithmetic and ordinary chat.

### Response filtering

Downloaded pairs and conversations (Dolly, No Robots, oasst2, GSM8K and alpaca,
single-turn and multi-turn) pass `data/filters.py` before any tokenization. A response
is dropped when it is empty, contains a `User:` / `Assistant:` / `System:` role leak,
starts with a preamble ("Sure", "Here is", "Of course", "As an AI…"), ends with a
question, is repetitive (duplicated line, duplicated sentence or repeated 8-gram), or
is too long for a simple question (question of at most 25 words without an explicit
long-form request, answer over 60 words or 3 sentences). Within a normalized question
bucket, exact duplicates and near-duplicates (Jaccard ≥ 0.8 on answer words) are
dropped, for single pairs and whole conversations alike; a conversation with one bad
turn is dropped. GSM8K pairs skip the repetition and length rules — chain-of-thought
answers are legitimately long and repeat structural phrases — while keeping the
empty, role-leak, preamble, trailing-question and duplicate checks. Controlled
synthetic generators (identity, variations, dates, instructions, honesty, language,
maths) are not filtered. Each source prints
`<name> filter: kept/total dropped (reasons)` in the SFT and format-stage logs.

### Identity and instruction paraphrases

- [`data/identity.py`](https://github.com/Chloris-Lab/Petal/blob/main/src/petal/data/identity.py):
  identity, small-talk and limits, expanded with paraphrased questions and additional
  answer templates. `identity_pairs` samples unique `(question, answer)` pairs from
  each group without replacement (deterministic seed), up to
  `len(questions) * repeat` and the pool size — 585 unique pairs at
  `IDENTITY_REPEAT=15`, instead of repeating the same questions fifteen times. The
  version in "I'm Petal {version} {params}M." follows `PETAL_VERSION`
  (`identity_pairs(..., version=...)` overrides it explicitly).
- [`data/system_prompts.py`](https://github.com/Chloris-Lab/Petal/blob/main/src/petal/data/system_prompts.py)
  (Petal 1 only): the default system prompt plus hand-written variations
  ("Answer in one sentence.", "Answer with a numbered list.", …) whose answers match
  the instruction — this teaches system-prompt obedience and markdown output (lists
  only, on purpose — no headings or bold). `variation_pairs(repeat)` replaces exact
  repeats with `SYSTEM_ALIASES` paraphrases: each base instruction has five
  differently worded system lines, so `VARIATION_REPEAT=5` gives 85 unique
  `(system, question, answer)` triples instead of 22 repeated five times. The
  uncertainty pairs moved to the honesty generator below. The default persona is
  also written three ways in `SYSTEM_PARAPHRASES`, and one of them replaces the
  canonical text on ~15 % of examples.
- [`data/generators/`](https://github.com/Chloris-Lab/Petal/tree/main/src/petal/data/generators)
  (Petal 1 only) holds deterministic, seeded synthetic generators (`instructions.py`,
  `honesty.py`, `language.py`, `math.py`, `stories.py`, `logic.py`); every generated
  target is checked against its own scorer in the tests:
  - **Instructions** (`instruction_pairs`, 24,000 items, 4,000 per family via fixed
    per-family quotas): constraints in the system line — exact sentences, exact
    words, strict bullet or numbered lists of exact item counts, forbidden-word
    negations — and constraints in the user message (`Follow this instruction: …`),
    plus multiple constraints (two sentences and a forbidden word). The families are
    `sentences`, `words`, `format`, `negation`, `user_instruction` and `multiple`.
  - **Honesty / grounding** (`honesty_pairs`, 20,000 items, quotas: passage 8,750,
    future 2,500, private 2,500, premise 2,500, easy 2,500, unknown 1,250): future,
    private and unknown-count questions → `I don't know.`; passage QA with an
    extractable answer (place, object, count, city, job); passage questions whose
    information is missing → `The text does not say.`; absurd premises corrected in a
    short negative sentence ("X did not invent Y.", "A square cannot be round."); easy
    answerable facts and simple arithmetic paired with the unanswerable items so the
    model does not learn to refuse systematically.
  - **Language** (`language_pairs`, 12,000 items, quotas: paraphrase 3,000,
    correction 2,250, antonym 2,250, homophone 1,500, plural 1,500, completion
    1,500): irregular plurals and singulars, antonyms, homophones in controlled
    sentences, controlled grammar-error correction, simpler paraphrase and sentence
    completion.
- [`data/generators/math.py`](https://github.com/Chloris-Lab/Petal/blob/main/src/petal/data/generators/math.py),
  [`data/generators/stories.py`](https://github.com/Chloris-Lab/Petal/blob/main/src/petal/data/generators/stories.py)
  and [`data/generators/logic.py`](https://github.com/Chloris-Lab/Petal/blob/main/src/petal/data/generators/logic.py)
  (Petal 1 only): synthetic arithmetic and short maths/logic, deterministic by seed:
  - multiplication tables 1–12 and their inverse divisions, covered exhaustively but
    held to ~10 % of the math mix (`table_share`), so they stay a base and not a crutch;
  - additions/subtractions 1–6 digits, with ~10 % of subtractions landing on a
    negative result; 30 % of the 4–6-digit ones echo one rounding step:
    `3472 + 512 = 3472 + 500 = 3972, then 3972 + 12 = 3984.`;
  - products from 2×1 to 5×1 and 2×2 / 3×2 / 4×2 digits; half of the multi-digit ones
    split the second factor: `47 x 38 = 47 x 30 + 47 x 8 = 1410 + 376 = 1786.`;
  - divisions are always exact: divisor 2–99, quotient 2–4 digits;
  - narrative word problems (`story_pairs`), answered in the gsm8k shape
    (`18 + 7 = 25, then 25 - 4 = 21. The answer is 21.`): buys, finds, gifts,
    give-away / loses / uses / eats variants, boxes and equal shares, two-step
    problems, "all but k are eaten" problems, "how many more / what is the
    difference" comparisons and "d fewer / d more than" comparisons;
  - short logic (`logic_pairs`, 20,000 items with per-family quotas: compare 3,637,
    chain 5,455, implication 3,636, sequence 3,636, syllogism 3,636): next number in
    short arithmetic and doubling sequences, which number is larger/smaller,
    comparison chains ("A is taller than B…"), simple implications (including
    location, ownership, weather and room-light rules), and short "all X can Y, Z is
    an X" syllogisms;
  - answers are plain text, never LaTeX — one notation to learn, not two;
  - mini-skills: word counting, sorting small lists, reversing words/digit strings.
- Date examples (Petal 1 only): ~400 `What is today's date?` pairs whose answer is copied
  from the `Today is YYYY-MM-DD.` line of the system prompt, with dates spread over
  2024–2027, and ~90 % of the other system prompts carry such a line (`DATE_SHARE` in
  `data/encoding.py`). The point is to read the date, not to memorise one — see
  [Architecture](architecture.md#conversation-format).
- `chat.py` and prompts never format numbers with separators (3,472 is off-format for
  the digit-split lineage): every example inside numbers is a plain digit run.

### Mix, caps and validation

All caps are shares of **supervised tokens**, applied with `cap_family_share` (which
subtracts the family tokens already in the mix from the budget and shuffles with a
fixed seed): AI-written alpaca ≤ 15 %, maths family ≤ 20 % (GSM8K, arithmetic,
synthetic arithmetic/stories/skills/logic), instruction/style family ≤ 12 %
(variations, dates, instructions), honesty ≤ 6 %, language ≤ 8 %. Realized shares are
printed per group; humans stay dominant. The CLI exposes `--ai-share`,
`--math-share`, `--instruction-share`, `--honesty-share` and `--language-share`;
`cloud/run.sh` spells out the same values through `SFT_AI_SHARE`,
`SFT_MATH_SHARE`, `SFT_INSTRUCTION_SHARE`, `SFT_HONESTY_SHARE`,
`SFT_LANGUAGE_SHARE`. SFT checkpoints and resume state record all of them in `mix`;
`--resume` refuses a changed mix/replay setting.

Generated prompts are disjoint from the frozen `chat` suite and from the diagnostic
set by test (exact questions, pairs and 13-grams), and `data/mix/groups.py` additionally drops
any generated item whose question or answer shares a 13-gram with the frozen `chat`
files at mix time (`petal.data.contamination.chat_contamination_set`).

Examples that do not fit in the context window are dropped. Validation is
**stratified by family**: 500 examples are drawn deterministically across the six
families — chat, instruction, honesty, language, maths, identity — with at least one
example per family and proportional quotas; the run prints the validation family
counts. SFT runs 1 epoch over this mix (the 150M run overfit at 2), and a share of
microbatches (15 % by default, `SFT_REPLAY` in `sft.py`, `--replay` on the CLI) are
raw windows from `data/train.bin` as plain next-token batches — the same replay the
format stage uses — so the base distribution does not decay during SFT.
Identity-leaky assistant turns ("I'm OpenAssistant", …) are dropped in single pairs
and in multi-turn conversations alike. Each epoch shuffles training examples with
`seed + epoch` and draws replay with its own deterministic RNG; validation loss is
averaged per supervised token rather than per example, so answer length and batch
size do not skew it.

The format stage (`midtrain`, before SFT) uses a chat-only slice of the same recipe:
Dolly, No Robots, oasst2, alpaca (same 15 % cap via `--ai-share`), identity,
small-talk, arithmetic, system-prompt variations, dates, the instruction, honesty
and language generators (same default family caps via `format_example_groups`) — no
gsm8k, no synthetic arithmetic, stories, skills or logic, and no word
problems. It is not a second SFT: 600 steps where the prompt tokens are masked and
30 % of the batches replay raw text from `data/train.bin`, so the markup lands
without forgetting how to write English. `--seed` drives sampling and replay;
`midtrain` prints the realized format mix token shares and replay count. See
[Training](training.md#format-stage).

## Conversation format

Defined in [`prompt.py`](https://github.com/Chloris-Lab/Petal/blob/main/src/petal/prompt.py),
versioned per tokenizer lineage (see
[Architecture](architecture.md#conversation-format)):

- legacy: `User: <question>\nAssistant:` — prompt masked, loss on the answer.
- Petal 1 (`digit32k`): `System: ...\nUser: ...\nAssistant:` — the system header and the
  questions are masked; loss covers every assistant answer, in single-turn pairs and
  in two-turn conversations alike. Multi-turn sequences end each assistant turn with
  `<eos>`, exactly what generation emits.

## Tokenized files

`prep` writes `data/train.bin`, `data/val.bin`, `data/val_docs.json` (hashes of the
validation documents plus the tokenizer `sha256`, read back on later runs) and
`data/meta.json` (`vocab`, lineage, tokenizer hash, `train_tokens`, `val_tokens`,
`train_bytes`, the per-source counts above, `seed`, `min_doc_tokens`, `complete`). Token
ids are stored as `uint16`, so `Cfg.vocab` must stay at or below 65,536. Changing `vocab`
invalidates `tok.json` and the data: delete them and run `prep` again. `pretrain` aborts
if the vocab, the tokenizer hash or the `.bin` token counts in `meta.json` do not match
(a 16k-tokenized file next to a 32k `meta.json` passes the first two checks, so the
lengths are compared as well). A `meta.json` with `complete: false` means the run
stopped short and a source ran dry: the files are not the size the recipe expects.

## See also

- [Training](training.md) — the commands that use these sources.
- [Design notes](design-notes.md) — data constraints to keep in mind.

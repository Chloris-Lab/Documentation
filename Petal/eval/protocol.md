# Evaluation protocol v3

These choices are fixed so that every number in this repository is comparable with the others. Anything that changes a score changes the protocol version (`PROTOCOL_VERSION` in `src/petal/eval/__init__.py`), and every model, references included, is then evaluated again.

**What changed in v3:** the `small_lm` suite gains `gsm8k_cot_zeroshot` (0-shot GSM8K — `Q: …` / `A: Let's think step by step.` prompt, greedy until the next `Q:` marker, `exact_match,flexible-extract`), the Mini line-up is reduced to a single native-equivalent model (`mini-llm-150M-base`, `GautierP/MiniLLM-150M` under `base/`, pinned at `6c218a1`), the legacy native entries are removed, and the training corpus is decontaminated with an n-gram filter before any published number is produced (see [Data preparation](#data-preparation)). The report is generated in four variants — `private` and `public`, each with and without the baseline model — from the same runs, all committed in the repository. Protocol v3 also defines a frozen, held-out `chat` suite scored with deterministic greedy decoding in the exact training prompt format; it is an additional suite and does not change `small_lm`'s tasks or metrics.

## Fixed settings

| Setting   | Value                                               | Why                                                                                              |
| --------- | --------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| Harness   | `lm-eval` 0.4.13, pinned in `uv.lock`               | Tasks and prompts change between versions                                                        |
| Few-shot  | 0                                                   | Small models gain little from examples, and published zero-shot numbers exist for the references |
| Precision | float32                                             | No rounding differences between models                                                           |
| Examples  | Full test sets for reported numbers (`limit: null`) | A limit is only for smoke tests; the chat suite uses its frozen 198 items                        |
| Decoding  | Greedy, for the few generative uses                 | Deterministic; chat uses `do_sample=False`, `temperature=0.0`, `max_gen_toks=128`, with no repetition penalty and no n-gram blocking: the suite measures the raw model. The CLI/export defaults add a bounded repetition penalty, 4-gram blocking and stop markers; `petal-eval diagnose` compares both |
| Device    | `cuda`, on the Linux GPU server; recorded in every run | The code refuses to run on macOS, so no local numbers can enter the results                    |
| Context   | Model-native; optional `max_length` cap (ceiling 8192) | Every model runs at its native context; SmolLM2-135M's native 8192 is supported               |
| Batch     | 4 for `small_lm`, 8 for `chat`                      | Memory-safe at the suite context; batch size must not change scores (checked by `petal-eval check`) |

## Suite `small_lm`

The primary metric of each task is declared in `suites/small_lm.yaml` before any result is looked at:

| Task           | Primary metric | Chance                           |
| -------------- | -------------- | -------------------------------- |
| hellaswag      | acc_norm       | 0.25                             |
| arc_easy       | acc_norm       | 0.25                             |
| arc_challenge  | acc_norm       | 0.25                             |
| piqa           | acc_norm       | 0.50                             |
| winogrande     | acc            | 0.50                             |
| openbookqa     | acc_norm       | 0.25                             |
| sciq           | acc_norm       | 0.25                             |
| lambada_openai | acc            | 0                                |
| wikitext       | bits_per_byte  | not applicable (lower is better) |
| gsm8k_cot_zeroshot | exact_match,flexible-extract | 0.0                           |

`bits_per_byte` does not depend on the tokenizer, so it is the only language-modeling number that can be compared between models with different vocabularies. Perplexity per token must never be compared across tokenizers.

## Suite `chat`

`suites/chat.yaml` declares a **frozen held-out chat suite** (`kind: chat`, `data_dir: chat`, `max_gen_toks: 128`, `batch_size: 8`, 0-shot). The 198 prompts live in `suites/chat/*.jsonl` and are part of the protocol: changing any file changes `data_dir`'s hash in the suite metadata, and older runs are no longer selected for the suite.

| Task           | File                | Items | Primary metric | Chance |
| -------------- | ------------------- | ----- | -------------- | ------ |
| identity       | `identity.jsonl`    | 24    | acc            | null   |
| format         | `format.jsonl`      | 30    | acc            | null   |
| arithmetic     | `arithmetic.jsonl`  | 48    | acc            | 0.0    |
| word_problems  | `word_problems.jsonl` | 32  | acc            | 0.0    |
| dates          | `dates.jsonl`       | 24    | acc            | 0.0    |
| uncertainty    | `uncertainty.jsonl` | 20    | acc            | null   |
| conversation   | `conversation.jsonl` | 20   | acc            | null   |

- Each item is JSON with `id`, `system`, optional `history` (answered turns), `question`, `target` and a deterministic `check`. Prompts are rendered with `prompt.format_history` / `prompt.format_prompt`, the exact training format: the `System:` line first, then each `User:` / `Assistant:` turn, and finally `User: <question>\nAssistant:`.
- Generation is greedy (`do_sample: false`, temperature 0), stops at `\nUser:` or `\nSystem:`, and is limited to 128 new tokens; no repetition penalty and no n-gram blocking are applied, so loops and repetition are part of the measurement. Scoring is deterministic and extracts the answer rather than matching the target string blindly: `rules` (required/forbidden normalized patterns), `contains` (accepted strings), `format` (bullet, numbered, word, sentence or code-block shape), `numeric` (last number with comma/negative/decimal handling), `date` (ISO, slash and month-name formats) and `uncertainty` (explicit uncertainty phrases, including missing-text phrases such as "The text does not say.").
- The prompts are held out from the training generators (identity, format variations, arithmetic, word problems, dates, uncertainty, instructions, honesty, language and logic), and the test suite verifies the disjointness; generated training prompts are also checked against the chat suite with the 13-gram filter. Every target scores 1.0 under its own check.
- The suite signature used for run selection includes the kind, task list, max generation length and the SHA-256 of the frozen task files (`data_sha256` in the run metadata), so a modified prompt set cannot silently reuse old results.

## Behavioural diagnostics

`suites/diagnostics/behaviour.jsonl` is a frozen 60-item diagnostic set, separate from the scored protocol suites and held out from every training generator. It covers loops, short maths, language, logic, paired honesty and instruction following. `petal-eval diagnose MODEL` runs it with two decoding profiles — raw greedy (`top_k=1`, no penalties) and the CLI defaults (`temperature=0.7`, `top_k=40`, bounded repetition penalty, 4-gram blocking, stop markers) — and reports repetition metrics (token-limit hits, duplicated lines, repeated 4/5/8-grams, distinct-token ratio, absence of EOS), concision and preambles, instruction following by family, paired honesty (abstention on unanswerable items and accuracy on easy answerable items) and per-category accuracy. Diagnostics are not protocol scores; their outputs are stored under `results/<model>/diagnostics/<timestamp>/` and are never selected by the suite reports. The chat suite itself stays raw greedy; the CLI defaults it is compared with are documented in [Export to Hugging Face](../export-hf.md).

## Models

- **References** are four Hugging Face models pinned to a revision. Pythia publishes intermediate checkpoints (`step64`, `step128`, ...) at 2,097,152 tokens per step, which allows comparisons at an equal number of training tokens; v3 keeps `step143000` for both Pythia-70M and Pythia-160M. `SmolLM2-135M` is `HuggingFaceTB/SmolLM2-135M` at `93efa2f097d58c2a74874c7e644dbc9b0cee75a2`, run at its native 8192-token context. `gpt2-small` is `openai-community/gpt2` (GPT-2 small, 124M parameters), pinned at `607a30d783dfa663caf39e06633721c8d4cfcd7e`; its native context is 1024. WebText was 40 GB but the exact token count was never published, so `models.yaml` leaves `tokens_seen` unset: the table shows `unknown` and the tokens plots place it at a dedicated `unknown` tick.
- **Native models** are identified by the SHA-256 of the checkpoint and of `tok.json`, stored in `models.yaml`. A run is refused if the files on disk do not match. Without the pin, a native model can only be run with `--allow-unpinned` and its run is marked provisional.
- `mini-llm-150M-base` evaluates the repository's own 150M from the Hugging Face Hub (`GautierP/MiniLLM-150M`, `base/` subfolder, pinned at `6c218a122ce1a410bbe3cf5afe4b8504ae6e8684`, `trust_remote_code: true`) — legacy 1.0 model, kept for reference. The native Petal models are **`petal-1-150M-base`** (base, `digit32k/150M/petal-1-150M-base-53375steps.pt`) and **`petal-1-150M`** (SFT-final, `digit32k/150M/petal-1-150M.pt`), each pinned by the SHA-256 of the checkpoint and of `digit32k/tok.json` in `models.yaml` — the base model for comparison with the references, the assistant for the artifact actually shipped. `petal-1-150M-local` points at the same assistant checkpoint without a sha256 pin: it is for a freshly trained model, its runs are marked provisional, and `--all` excludes it unless `--allow-unpinned` is given. The native legacy Mini checkpoints are not evaluated anymore.
- Every model runs at its **native context length**, or at the optional `max_length` cap recorded in the registry (the current ceiling is 8192); the value is recorded in the run metadata.
- Size is described by **non-embedding parameters** as well as total parameters, because embeddings are a very different share of the total from one model to another.

The registry entries carry a `group`: `references` (the HF line-up) or `mini` (the lab's models), plus an optional `public: true` flag. Any entry can be marked `base: true` to declare the baseline row: it is the reference for paired differences and is removed from the `without_base` views. The current baseline is `petal-1-150M-base`; nothing in the report code depends on a model name. `report small_lm` writes four variants of the same runs, committed in the repository and overwritten on rerun:

- `reports/private/{with_base,without_base}/small_lm_private.md` (+ plots) — all registered models;
- `reports/public/{with_base,without_base}/small_lm_public.md` (+ plots) — references plus Petal (`public: true`; mini-llm, its internal alpha, is excluded).

The `with_base` variants carry the note "The assistant is evaluated in base format, not a verdict of chat quality." for `small_lm`; for `chat` the note is "Every checkpoint answers the same frozen chat prompts with greedy decoding." The `without_base` variants remove only entries with `base: true`.

## Selecting runs and provenance

- Every run directory contains `results.json`, `meta.json`, `samples/` (one JSONL line per item, ignored by Git) and `vectors.json` (the per-item primary-metric vector used for paired statistics). `meta.json` records the SHA-256 of each artifact, the suite and `suite_sha256`, model fingerprints, device, package versions, Python and platform, argv, start time, duration and the repository git state.
- `report` selects, per model and suite, the latest run of the current protocol version whose suite signature matches the current suite — including the frozen chat data hash. Among matching runs, a pinned run is preferred over a provisional run; the newest run of the preferred kind wins. Legacy `meta.json` files without explicit provisional metadata are interpreted from the model pin and `allow_unpinned`.
- A run is **provisional** when it evaluated an unpinned native checkpoint (or was invoked with an injected local model), not merely because `--allow-unpinned` was passed. Provisional runs are flagged in the report and in its warnings.
- Paired differences are computed from the stored per-item vectors: model minus the baseline on the same item keys, weighted by item weights (bits-per-byte counts for wikitext), with a paired standard error. Runs saved before vectors were recorded (the existing references and legacy results) have no `vectors.json`; their paired cells stay blank and they are not rerun for this.

## Reading results

- Every score comes with its standard error. A difference smaller than two standard errors is not a result.
- Two views are reported: score against tokens seen, and score against non-embedding parameters. Comparing a model trained on 0.2B tokens with a reference trained on 300B tokens says more about the data than about the model.
- A report warns when the runs in a table differ in harness version, protocol version, few-shot count, example limit or device, or come from a modified working tree, use a truncated example limit, or include provisional runs.

## Data preparation

The training corpus (`prep` in the training repository) and the SFT mix are
decontaminated against this suite before any model used for it is trained:

- Normalization: lower case, punctuation folded to spaces, whitespace collapsed.
- Every document or supervised example is checked against the **13-gram exact** sets of
  each `small_lm` test set above; a document sharing even one 13-gram is dropped. The same filter
  runs on tokenizer training data and on SFT examples (question side, including the
  multi-turn conversations).
- The number of skipped documents is recorded in `data/meta.json` (`skipped_contaminated_docs`).
- GSM8K `train` examples are filtered against `test` near-duplicates the same way.
- The `chat` prompts and the diagnostic set are frozen and held out from the training generators; the tests verify that no prompt comes from the identity, format, arithmetic, word-problem, date, instruction, honesty, language or logic generators. At mix time, generated prompts sharing a 13-gram with the frozen `chat` files are also dropped.

Auditing the corpus against the benchmark sets a second time, after the training run, is
not possible for a multi-hundred-billion-token ingest without saving a copy; the guarantee
comes from the filter at ingestion, not from a post-hoc scan.

## Before trusting a number

1. **Reproduce a published result** with the Hugging Face path (for example Pythia-70M on HellaSwag) and compare it with the values in the model card or paper. A mismatch points to a configuration error.
2. Run `petal-eval check MODEL --device cuda` on every native model: batch size must not change likelihood scores, cached/batched/single/uncached greedy generation must agree, cuda must agree with cpu within tolerance, and an untrained model must stay near chance.
3. Run reported numbers with `--require-clean`, from a committed working tree, on the server.

## Known gaps

- Contamination is mitigated at ingestion time (13-gram filter on the pretraining corpus and on the SFT mix, see [Data preparation](#data-preparation)). A separate whole-corpus post-hoc audit of the train/test overlap for the v3 `small_lm` suite has not been published; the guarantee comes from the drop-at-ingest rule.
- The `chat` suite is a fixed held-out prompt set for regression measurement, not an open-ended conversation or human-preference evaluation. Its prompts and checks are frozen by file hash.
- Benchmark datasets are downloaded from the Hugging Face Hub at run time and are not pinned beyond the `lm-eval` task version; the frozen `chat` files are in-repository.

## Maintaining this page

The master copy of this protocol lives in the source repository
(`Protocol.md`) so that a checkout of Petal alone is
self-contained. This page must be updated whenever that file changes.

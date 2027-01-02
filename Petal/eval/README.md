# Evaluation

Evaluation of the models trained in [Petal](../README.md) against reference
models (Pythia, SmolLM2, GPT-2) with
[lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness). It is
part of Petal, not a separate checkout: the code is `src/petal/eval/`, the
config is `models.yaml` and `suites/`, and the outputs are `results/` and `reports/`.
One `uv sync`, one environment, one CLI: `petal-eval`.

**Server only.** Protocol v3 numbers are produced on the Linux GPU server (CUDA).
The `petal-eval` CLI refuses to run elsewhere; the tests run anywhere.

## Pages

| Page                          | Content                                                          |
| ----------------------------- | ---------------------------------------------------------------- |
| [Protocol](protocol.md)       | The rules that make every number comparable (v3)                 |
| [Workflow](workflow.md)       | `list`, `fingerprint`, `check`, `run`, `report`; adding a model  |
| [Backend](backend.md)         | How native `.pt` models are evaluated without an export step     |
| [Results](results.md)         | Where runs are stored and what a report contains                 |

## Setup

On the server, clone Petal once and run `uv sync`. The native checkpoints are
read from `models/` by default. To point elsewhere, set `PETAL_EVAL_MODELS_DIR`
(legacy `MINI_EVAL_MODELS_DIR` still works) or create a gitignored `local.yaml`
from `local.example.yaml`.

There is no extra to install and no sibling repository to clone. Adding a model
only means adding an entry to `models.yaml`.

## Suites

- `small_lm` — the ten zero-shot benchmark tasks of protocol v3 (`hellaswag`,
  `arc_easy`, `arc_challenge`, `piqa`, `winogrande`, `openbookqa`, `sciq`,
  `lambada_openai`, `wikitext`, `gsm8k_cot_zeroshot`), scored through `lm-eval`.
- `chat` — a frozen held-out chat suite of 198 prompts in `suites/chat/*.jsonl`,
  across seven tasks (`identity`, `format`, `arithmetic`, `word_problems`,
  `dates`, `uncertainty`, `conversation`). Prompts use the exact training format,
  greedy decoding is deterministic and capped at 128 new tokens (raw greedy, no
  repetition penalties or n-gram blocking), and checks extract and verify answers
  robustly. Its files are frozen by `data_sha256` in the run metadata and suite
  signature. See [Protocol](protocol.md#suite-chat) for details.
- **Behavioural diagnostics** — a frozen held-out set in
  `suites/diagnostics/behaviour.jsonl` (60 items: loops, maths, language, logic,
  paired honesty, instructions) used by `petal-eval diagnose MODEL`, which compares
  raw greedy with the CLI default decoding and reports repetition, concision,
  instruction-following, honesty and basics metrics. See
  [Workflow](workflow.md) and [Results](results.md#diagnostics).

## Commands

```
cloud/run.sh eval
uv run petal-eval list
uv run petal-eval check petal-1-150M --device cuda
uv run petal-eval run smoke pythia-70m-step143000 --device cuda
uv run petal-eval run small_lm --all --device cuda
uv run petal-eval run chat --all --device cuda --allow-unpinned
uv run petal-eval report small_lm
uv run petal-eval report chat
uv run petal-eval diagnose petal-1-150M --device cuda
uv run pytest
```

`--all` excludes `petal-1-150M-local` unless `--allow-unpinned` is passed, so the
command above stays safe by default.

`cloud/run.sh eval` is the optional final step of a manual training session. It
runs `small_lm` on `petal-1-150M-local` plus the four references with
`--allow-unpinned`; nothing is committed or pulled first. Set `EVAL_CHECK` to run
`petal-eval check` on that model first, and `EVAL_MODELS` to change the line-up.

The line-up in `models.yaml` is four HF references (Pythia-70M and Pythia-160M at
`step143000`, `SmolLM2-135M` at its native 8192 context, and `gpt2-small`, whose
unknown `tokens_seen` is shown as `unknown` and placed at a dedicated `unknown`
tick on the tokens plot), the legacy 1.0 `mini-llm-150M-base`, the two pinned
native Petal checkpoints (`petal-1-150M-base` and `petal-1-150M`), and
`petal-1-150M-local`: the same checkpoint as `petal-1-150M`, but without a
sha256 pin, so a freshly trained assistant can be evaluated immediately. Runs
without a pin are marked **provisional** in the report; `--allow-unpinned` is
required to run them. To publish a number, copy the values from
`petal-eval fingerprint petal-1-150M` into `models.yaml` and re-run.

`petal-1-150M-base` carries `base: true` in the registry. That flag, not a
hardcoded name, marks the baseline used for paired differences and removed from
the `without_base` report views.

`run` always rebuilds **four report variants** from the latest runs: `private` and
`public`, each in a `with_base` and a `without_base` folder. The `with_base`
variants carry the note "The assistant is evaluated in base format, not a verdict
of chat quality." on `small_lm`, or "Every checkpoint answers the same frozen chat
prompts with greedy decoding." on `chat`; the `without_base` variants remove only
entries flagged `base: true`. Each rebuild overwrites the markdown files and
their plots. Use `--no-report` to skip it, and `report` alone to rebuild from
existing results.

Each run stores `samples/` (one line per item, ignored by Git) and
`vectors.json` (per-item primary values). Paired differences with a paired
standard error are computed from `vectors.json`; existing runs saved before
vectors were recorded simply leave those paired cells blank and are not rerun.

# Workflow

Protocol v3 runs on the Linux GPU server only: the `petal-eval` CLI refuses to run
elsewhere. `uv run pytest` works on any machine, with `--device cuda` for anything
that scores a model on the server.

Training stays a sequence of commands typed by hand. Once the assistant exists,
`cloud/run.sh eval` is the optional last step: it evaluates `petal-1-150M-local`
and the four references with `--allow-unpinned`, without committing, pulling or
cloning anything.

## Command reference

| Command                        | What it does                                                   |
| ------------------------------ | -------------------------------------------------------------- |
| `list`                         | Shows the registered models and suites                         |
| `fingerprint MODEL`            | Prints the SHA-256 values to copy into `models.yaml`           |
| `check MODEL [--device cuda]`  | Likelihood batch invariance, generation cache/batch invariance, device agreement, untrained control |
| `run SUITE MODEL... [--all]`   | Evaluates models, saves each run in `results/`, rebuilds reports |
| `report SUITE`                 | Rebuilds four report variants (`private`/`public` × `with_base`/`without_base`, + plots) from existing results |
| `diagnose MODEL`               | Runs the frozen behavioural diagnostic set with raw greedy and CLI-default decoding, saves metrics and a markdown report under `results/<model>/diagnostics/` |

Regular workflow: `run` always rebuilds the four report variants from the latest runs, so a
benchmark never ends without images:

- `reports/private/{with_base,without_base}/<suite>_private.md` (+ plots) — every
  registered model, including the mini 150M;
- `reports/public/{with_base,without_base}/<suite>_public.md` (+ plots) — references
  plus the models flagged `public: true` in the registry (the Petal release);
  mini-llm, its internal alpha, stays private.

Each rebuild overwrites the four markdown files and their eight plots. The `with_base` variants note that the assistant is evaluated in base format (for `small_lm`), or that every checkpoint answers the same frozen chat prompts with greedy decoding (for `chat`). Entries flagged `base: true` in the registry mark the baseline; `without_base` removes them and `with_base` uses them for paired differences. Use `--no-report` to skip it, and `report` alone to rebuild from existing results.

Useful options for `run`:

| Option             | Effect                                                                   |
| ------------------ | ------------------------------------------------------------------------ |
| `--device`         | `cuda` on the GPU server; `cpu` only for debugging (the device is recorded and the report flags mixed runs) |
| `--limit N`        | Truncates the number of examples (smoke tests only)                      |
| `--allow-unpinned` | Allows a checkpoint without a sha256 pin, for a local run; also includes `petal-1-150M-local` in `--all`. The report marks those numbers as provisional |
| `--require-clean`  | Optional: refuses to run unless the tree is committed (`results/`/`reports/` excluded) |
| `--no-report`      | Skips rebuilding the markdown reports and plots after the run            |

Typical sequence:

```
cloud/run.sh eval
uv run petal-eval list
uv run petal-eval check petal-1-150M --device cuda
uv run petal-eval run smoke pythia-70m-step143000 --device cuda
uv run petal-eval run small_lm --all --device cuda
uv run petal-eval run chat --all --device cuda --allow-unpinned
uv run petal-eval report small_lm
uv run petal-eval report chat
uv run pytest
```

To turn a local result into a published one:

```
uv run petal-eval fingerprint petal-1-150M
uv run petal-eval check petal-1-150M --device cuda
```

Copy the printed hashes into the `petal-1-150M` entry of `models.yaml`, then re-run
`small_lm` without `--allow-unpinned` (and optionally with `--require-clean`).
A run is provisional based on whether the evaluated checkpoint lacks a pin (or was
an injected local model), not on whether `--allow-unpinned` was passed; reports
prefer the latest pinned run over a provisional one for the same model and suite.

`chat` uses the frozen prompts in `suites/chat/*.jsonl`; modifying them changes
the suite's `data_sha256` and old runs stop matching the current suite signature.
`run chat` on `--all` excludes unpinned models unless `--allow-unpinned` is given,
like `small_lm`.

Behavioural diagnostics use the separate frozen set in
`suites/diagnostics/behaviour.jsonl` (60 items across loops, maths, language,
logic, honesty and instruction following, held out from training generators):

```
uv run petal-eval diagnose petal-1-150M --device cuda
uv run petal-eval diagnose petal-1-150M --device cuda --allow-unpinned --max-new-tokens 128
```

`diagnose` only applies to native models. It compares the `greedy` profile
(`top_k=1`, no repetition penalty, no n-gram blocking) with the `cli` profile
(`temperature=0.7`, `top_k=40`, repetition penalty 1.15 on a recent 128-token
window, no-repeat 4-grams on generated tokens, stop at `\nUser:` / `\nSystem:`),
both capped at `--max-new-tokens` (default 128) with a fixed per-item seed for
the sampled profile. The report covers repetition (token-limit hits, duplicated
lines, repeated 4/5/8-grams, distinct-token ratio, absence of EOS), concision and
preambles, accuracy by category, instruction following by family and paired
honesty (unanswerable abstention vs easy answerable accuracy). It writes
`diagnostics.json`, `meta.json` and `report.md` under
`results/<model>/diagnostics/<timestamp>/`; it does not touch suite reports.

## Adding a model

1. A **reference model**: add an entry with `kind: hf`, the Hub id and a `revision`
   plus the export selectors (`max_length`, `subfolder`, `trust_remote_code`), `group: references`,
   plus its parameter counts and the tokens it saw. Models run at their native
   context; a `max_length: N` cap is still supported (it is passed to lm-eval and
   recorded in the run metadata) and is used for a model whose native context is
   wider than 8192, the ceiling the suite batch is memory-safe at. A gated
   repository also needs its license accepted by the account that runs the eval.
   `subfolder: base` + `trust_remote_code: true` evaluates a base checkpoint shipped
   under `base/` in an existing repo (e.g. `GautierP/MiniLLM-150M`), without
   copying weights.
2. One of **your models**: add an entry with `group: mini`. Either the same HF path
   as above, or `kind: native` with `checkpoint: <file name>` relative to `models/`
   (or to `PETAL_EVAL_MODELS_DIR` / `local.yaml`). Run `petal-eval fingerprint NAME`
   and paste the two hashes into `models.yaml`. `petal-1-150M-local` is the
   unpinned entry used for freshly trained checkpoints. Set `base: true` on the
   baseline entry if it should be the reference for paired differences.

## See also

- [Protocol](protocol.md) — the fixed settings these commands enforce.
- [Results](results.md) — what a run writes to disk.
- [Backend](backend.md) — how native checkpoints are evaluated.

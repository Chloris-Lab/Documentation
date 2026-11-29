# Workflow

Protocol v3 runs on the Linux GPU server only: the `petal-eval` CLI refuses to run
elsewhere. `uv run pytest` works on any machine, with `--device cuda` for anything
that scores a model on the server.

Training stays a sequence of commands typed by hand. Once the assistant exists,
`cloud/run.sh eval` is the optional last step: it evaluates `petal-1-150M-local`
and the five references with `--allow-unpinned`, without committing, pulling or
cloning anything.

## Command reference

| Command                        | What it does                                                   |
| ------------------------------ | -------------------------------------------------------------- |
| `list`                         | Shows the registered models and suites                         |
| `fingerprint MODEL`            | Prints the SHA-256 values to copy into `models.yaml`           |
| `check MODEL [--device cuda]`  | Batch invariance, device agreement with cpu, untrained control |
| `run SUITE MODEL... [--all]`   | Evaluates models, saves each run in `results/`, rebuilds reports |
| `report SUITE`                 | Rebuilds four report variants (`private`/`public` × `with_base`/`without_base`, + plots) from existing results |

Regular workflow: `run` always rebuilds the four report variants from the latest runs, so a
benchmark never ends without images:

- `reports/private/{with_base,without_base}/<suite>_private.md` (+ plots) — every
  registered model, including the mini 150M;
- `reports/public/{with_base,without_base}/<suite>_public.md` (+ plots) — references
  plus the models flagged `public: true` in the registry (the Petal release);
  mini-llm, its internal alpha, stays private.

Each rebuild overwrites the four markdown files and their eight plots. The `with_base` variants note that the assistant is evaluated in base format, not as a verdict of chat quality.
Use `--no-report` to skip it, and `report` alone to rebuild from existing results.

Useful options for `run`:

| Option             | Effect                                                                   |
| ------------------ | ------------------------------------------------------------------------ |
| `--device`         | `cuda` on the GPU server; `cpu` only for debugging (the device is recorded and the report flags mixed runs) |
| `--limit N`        | Truncates the number of examples (smoke tests only)                      |
| `--allow-unpinned` | Allows a checkpoint without a sha256 pin, for a local run; also includes `petal-1-150M-local` in `--all`. The report marks those numbers as provisional |
| `--require-clean`  | Optional: refuses to run unless the tree is committed (`results/`/`reports/` excluded) |

Typical sequence:

```
cloud/run.sh eval
uv run petal-eval list
uv run petal-eval run smoke pythia-70m-step143000 --device cuda
uv run petal-eval run small_lm --all --device cuda
uv run petal-eval report small_lm
uv run pytest
```

To turn a local result into a published one:

```
uv run petal-eval fingerprint petal-1-150M
uv run petal-eval check petal-1-150M --device cuda
```

Copy the printed hashes into the `petal-1-150M` entry of `models.yaml`, then re-run
`small_lm` without `--allow-unpinned` (and optionally with `--require-clean`).

## Adding a model

1. A **reference model**: add an entry with `kind: hf`, the Hub id and a `revision`
   plus the export selectors (`max_length`, `subfolder`, `trust_remote_code`), `group: references`,
   plus its parameter counts and the tokens it saw. Models run at their native
   context; a `max_length: N` cap is still supported (it is passed to lm-eval and
   recorded in the run metadata) and is only used to keep a model whose native context
   is wider than 8192, the ceiling the suite batch size of 4 is memory-safe at, inside
   that envelope. A gated repository
   (`google/gemma-3-270m`, for example) also needs its license accepted by the account
   that runs the eval. `subfolder: base` + `trust_remote_code: true` evaluates a
   base checkpoint shipped under `base/` in an existing repo (e.g.
   `GautierP/MiniLLM-150M`), without copying weights.
2. One of **your models**: add an entry with `group: mini`. Either the same HF path
   as above, or `kind: native` with `checkpoint: <file name>` relative to `models/`
   (or to `PETAL_EVAL_MODELS_DIR` / `local.yaml`). Run `petal-eval fingerprint NAME`
   and paste the two hashes into `models.yaml`. `petal-1-150M-local` is the
   unpinned entry used for freshly trained checkpoints.

## See also

- [Protocol](protocol.md) — the fixed settings these commands enforce.
- [Results](results.md) — what a run writes to disk.
- [Backend](backend.md) — how native checkpoints are evaluated.

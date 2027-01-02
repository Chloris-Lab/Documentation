# Results

```
results/<model>/<suite>/<timestamp>/
    results.json    scores, standard errors, versions, sample counts
    meta.json       model entry, suite, device, versions, git state, fingerprints, provenance
    samples/<task>.jsonl  one line per question (ignored by Git)
    vectors.json    per-item primary metric vector used for paired statistics
```

Runs are never overwritten. `report` selects, per model and suite, the latest run
of the current protocol version whose suite signature matches the current suite
(including the frozen chat `data_sha256`); a pinned run is preferred over a
provisional one.

`meta.json` also records `suite_sha256`, artifact hashes (`results_sha256`,
`vectors_sha256` and per-task `samples_sha256`), the package and Python/platform
versions, `argv`, start time, duration and the repository git state. `provisional`
is true when an unpinned native checkpoint was evaluated (or a local model object
was injected), independent of the `--allow-unpinned` flag. Legacy run metadata
without these fields is read through its `mini_eval` / `mini_llm_eval` key and
the model registry pin.

The report is generated in **four variants**, from the same runs, all committed:

- `reports/private/{with_base,without_base}/<suite>_private.md` (+ plots) — every registered model, including the mini ones.
- `reports/public/{with_base,without_base}/<suite>_public.md` (+ plots) — references plus the models flagged `public: true` in the registry (the Petal release); mini-llm, its internal alpha, stays private.

Any registry entry with `base: true` is the baseline. The `without_base` variants
remove those entries; the `with_base` variants keep them and add a paired
differences table: each model minus the baseline on the same item keys from
`vectors.json`, weighted by item weight (bits-per-byte token counts for
`wikitext`), with a paired standard error. Runs without stored vectors — the
existing references and older results — leave those cells blank and are not
rerun. On `small_lm` the `with_base` variants carry the note "The assistant is
evaluated in base format, not a verdict of chat quality."; on `chat` they carry
"Every checkpoint answers the same frozen chat prompts with greedy decoding."
Each rebuild overwrites these files in place; the underlying runs in `results/` are
never overwritten, so any report can be reconstructed from them. Each plot has one
legend mapping colours to models; a model with no published token count sits at an
`unknown` tick. See [Workflow](workflow.md) for when they are rebuilt.

The `chat` suite additionally has frozen inputs in `suites/chat/*.jsonl` and its
`data_sha256` in `meta.json`; its per-item results are in the same
`results/<model>/chat/<timestamp>/` layout, including `samples/` and
`vectors.json`. The first run of a suite on a model creates the directory; no
chat results are required for a report of `small_lm`, and vice versa.

## Diagnostics

`petal-eval diagnose MODEL` writes a different layout, next to the suite runs
and never overwritten:

```
results/<model>/diagnostics/<timestamp>/
    diagnostics.json    meta + profiles (settings, summary, per-item records)
    meta.json           model entry, fingerprint, device, seed, max tokens, hashes
    report.md           metric table, accuracy by category, families, paired honesty
```

`diagnostics.json` keeps the generated text, the end reason (`eos`, `stop` or
`limit`), the score under the item's check and the per-item metrics. The default
profiles are `greedy` (raw greedy) and `cli` (the `chat.py` defaults); the
diagnostic set is frozen by `diagnostics_sha256` in `meta.json`.

## Tests

`uv run pytest` runs the adapter against hand computations, inside the real `lm-eval`
harness on a tiny local task, the chat suite scorer and end-to-end report pipeline,
and the registry, runner, provenance and report logic. These tests use fake or tiny
local models and need no network, and they run on any machine.
`tests/eval/test_native.py` is skipped unless PyTorch and `petal` are available.

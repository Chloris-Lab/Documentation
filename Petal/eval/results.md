# Results

```
results/<model>/<suite>/<timestamp>/
    results.json    scores, standard errors, versions, sample counts
    meta.json       model entry, suite, device, versions, git state, fingerprints
    samples/        one line per question (ignored by Git)
```

Runs are never overwritten. `report` uses the latest run of each model and suite.

The report is generated in **four variants**, from the same runs, all committed:

- `reports/private/{with_base,without_base}/<suite>_private.md` (+ plots) — every registered model, including the mini ones.
- `reports/public/{with_base,without_base}/<suite>_public.md` (+ plots) — references plus the models flagged `public: true` in the registry (the Petal release); mini-llm, its internal alpha, stays private.

The `without_base` variants remove only `petal-1-150M-base`; the `with_base` variants carry the note "The assistant is evaluated in base format, not a verdict of chat quality." Each rebuild overwrites these files in place; the underlying runs in `results/` are
never overwritten, so any report can be reconstructed from them. Each plot has one
legend mapping colours to models; a model with no published token count sits at an
`unknown` tick. See [Workflow](workflow.md) for when they are rebuilt.

## Tests

`uv run pytest` runs the adapter against hand computations, inside the real `lm-eval`
harness on a tiny local task, and the registry, runner and report logic. These tests
use fake models and need no network, and they run on any machine.
`tests/eval/test_native.py` is skipped unless PyTorch and `petal` are available.

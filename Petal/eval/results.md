# Results

```
results/<model>/<suite>/<timestamp>/
    results.json    scores, standard errors, versions, sample counts
    meta.json       model entry, suite, device, versions, git state, fingerprints
    samples/        one line per question (ignored by Git)
```

Runs are never overwritten. `report` uses the latest run of each model and suite.

The report is generated in **two renderings**, from the same runs, both committed:

- `reports/private/<suite>_private.md` (+ `<suite>_private_vs_tokens.png`, `<suite>_private_vs_params.png`) — every registered model, including the mini ones.
- `reports/public/<suite>_public.md` (+ `<suite>_public_vs_tokens.png`, `<suite>_public_vs_params.png`) — references plus the models flagged `public: true` in the registry (the Petal release); mini-llm, its internal alpha, stays private.

Each rebuild overwrites these files in place; the underlying runs in `results/` are
never overwritten, so any report can be reconstructed from them. Each plot has one
legend mapping colours to models; a model with no published token count sits at an
`unknown` tick. See [Workflow](workflow.md) for when they are rebuilt.

## Tests

`uv run pytest` runs the adapter against hand computations, inside the real `lm-eval`
harness on a tiny local task, and the registry, runner and report logic. These tests
use fake models and need no network, and they run on any machine.
`tests/eval/test_native.py` is skipped unless PyTorch and `petal` are available.

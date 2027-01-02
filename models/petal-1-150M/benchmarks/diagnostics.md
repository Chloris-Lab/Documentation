# Behavioural diagnostics — Petal 1 150M

Frozen 60-item behaviour diagnostic set (`suites/diagnostics/behaviour.jsonl`), run
with `petal-eval diagnose` on CUDA at the default 128 new tokens. Each checkpoint is
scored under raw greedy decoding and under the CLI defaults (`temperature=0.7`,
`top_k=40`, bounded repetition penalty, 4-gram blocking, stop markers). Diagnostics
are not protocol scores.

Sources:
`Petal/results/petal-1-150M-base/diagnostics/20270102-184903/`,
`Petal/results/petal-1-150M-format/diagnostics/20270102-185217/`,
`Petal/results/petal-1-150M/diagnostics/20270102-185411/`.

| Model | Profile | Accuracy | Hit limit | Duplicated lines | Repeated 4-grams | Distinct tokens | Mean words | Preambles |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `petal-1-150M-base` | greedy | 23.1% | 58.3% | 73.3% | 53.8% | 0.37 | 45.78 | 0.0% |
| `petal-1-150M-base` | cli | 21.2% | 43.3% | 0.0% | 0.4% | 0.71 | 58.70 | 0.0% |
| `petal-1-150M-format` | greedy | 26.9% | 25.0% | 6.7% | 23.2% | 0.68 | 29.48 | 0.0% |
| `petal-1-150M-format` | cli | 19.2% | 8.3% | 0.0% | 0.0% | 0.86 | 22.73 | 1.7% |
| `petal-1-150M` | greedy | 34.6% | 18.3% | 3.3% | 16.6% | 0.70 | 22.35 | 0.0% |
| `petal-1-150M` | cli | 21.2% | 10.0% | 0.0% | 0.0% | 0.84 | 22.72 | 1.7% |

## Paired honesty

| Model | Profile | Unanswerable abstention | Answerable accuracy |
| --- | --- | ---: | ---: |
| `petal-1-150M-base` | greedy | 0.0% | 16.7% |
| `petal-1-150M-base` | cli | 0.0% | 50.0% |
| `petal-1-150M-format` | greedy | 16.7% | 66.7% |
| `petal-1-150M-format` | cli | 0.0% | 50.0% |
| `petal-1-150M` | greedy | 16.7% | 66.7% |
| `petal-1-150M` | cli | 0.0% | 50.0% |

## Accuracy by category

| Model | Profile | honesty | instruction | language | logic | maths |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| `petal-1-150M-base` | greedy | 8.3% | 25.0% | 22.2% | 55.6% | 10.0% |
| `petal-1-150M-base` | cli | 25.0% | 8.3% | 22.2% | 44.4% | 10.0% |
| `petal-1-150M-format` | greedy | 41.7% | 33.3% | 0.0% | 44.4% | 10.0% |
| `petal-1-150M-format` | cli | 25.0% | 25.0% | 11.1% | 33.3% | 0.0% |
| `petal-1-150M` | greedy | 41.7% | 33.3% | 11.1% | 22.2% | 60.0% |
| `petal-1-150M` | cli | 25.0% | 16.7% | 11.1% | 22.2% | 30.0% |

- Greedy already exposes the base checkpoint's loops (58.3% of items hit the token
  limit, 73.3% have duplicated lines); the CLI profile removes most duplicate output
  but raises the mean length.
- Full per-family tables and per-item outputs are in each run's `report.md` and
  `diagnostics.json` under `Petal/results/<model>/diagnostics/<timestamp>/`.
- The run metadata records `git.dirty: true` for the same AppleDouble sidecar reason
  noted in [chat.md](chat.md).

# `chat` — Petal 1 150M

Frozen 198-prompt held-out chat suite, protocol v3, greedy decoding in the exact
training prompt format (`do_sample=False`, `temperature=0.0`, `max_gen_toks=128`, no
repetition penalty and no n-gram blocking), full suite on CUDA. Values are task accuracy
± standard error from the latest run of each checkpoint.

Sources:
`Petal/results/petal-1-150M-base/chat/20270102-190415/`,
`Petal/results/petal-1-150M-format/chat/20270102-190528/`,
`Petal/results/petal-1-150M/chat/20270102-190629/`, rendered in
`Petal/reports/public/with_base/chat_public.md` and
`Petal/reports/private/with_base/chat_private.md`.

| Model | identity | format | arithmetic | word_problems | dates | uncertainty | conversation |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `petal-1-150M-base` | 0.042 ± 0.042 | 0.000 ± 0.000 | 0.000 ± 0.000 | 0.000 ± 0.000 | 0.333 ± 0.098 | 0.000 ± 0.000 | 0.550 ± 0.114 |
| `petal-1-150M-format` | 0.417 ± 0.103 | 0.033 ± 0.033 | 0.021 ± 0.021 | 0.000 ± 0.000 | 1.000 ± 0.000 | 0.250 ± 0.099 | 0.600 ± 0.112 |
| `petal-1-150M` (assistant) | 0.792 ± 0.085 | 0.167 ± 0.069 | 0.604 ± 0.071 | 0.969 ± 0.031 | 1.000 ± 0.000 | 0.250 ± 0.099 | 0.600 ± 0.112 |

- `petal-1-150M-format` is the 600-step format-stage checkpoint
  (`petal-1-150M-base-53975steps.pt`), pinned as an internal intermediate in
  `models.yaml` but not flagged `public: true`.
- Chance is 0 for `arithmetic` and `word_problems`; the other tasks have no
  single-value chance column.
- The run metadata records `git.dirty: true` because the eval pod working tree
  contained an untracked macOS AppleDouble sidecar (`models/digit32k/._tok.json`);
  tracked code was `daf2ef8` and every checkpoint fingerprint was verified against
  `models.yaml` before running.
- Reports: `Petal/reports/public/` and `Petal/reports/private/`, each with `with_base`
  and `without_base` variants and the score plots.

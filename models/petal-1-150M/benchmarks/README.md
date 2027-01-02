# Benchmarks — Petal 1 150M

Evaluated under **protocol v3** (lm-eval 0.4.13, 0-shot, float32, CUDA, model-native
context) and pinned in
[`models.yaml`](https://github.com/Chloris-Lab/Petal/blob/main/models.yaml) as
`petal-1-150M-base` and `petal-1-150M`. The protocol is described in
[Evaluation protocol](../../../Petal/eval/protocol.md).

| Suite                                        | Status                                                |
| -------------------------------------------- | ----------------------------------------------------- |
| `small_lm` (ten zero-shot tasks)             | run — [scores](small_lm.md)                           |
| `chat` (frozen 198-prompt held-out suite)    | run — [scores](chat.md)                               |
| behavioural diagnostics (`petal-eval diagnose`) | run — [metrics](diagnostics.md)                    |

## Where the scores live

- Raw runs: `Petal/results/petal-1-150M-base/small_lm/20261117-195710/` and
  `Petal/results/petal-1-150M/small_lm/20261117-163149/`.
- Chat and diagnostics baselines (2027-01-02): `Petal/results/<model>/chat/` and
  `Petal/results/<model>/diagnostics/` for `petal-1-150M-base`,
  `petal-1-150M-format` and `petal-1-150M`.
- The earlier assistant run (before the re-SFT) is kept at
  `Petal/results/petal-1-150M/small_lm/20261116-151501/`.
- Reports: `Petal/reports/public/` and `Petal/reports/private/`, each with `with_base`
  and `without_base` variants. Petal 1 is `public: true`, so it appears in the public
  view; `petal-1-150M-base` is the declared baseline (`base: true`) and is removed from
  the `without_base` variants.
- References in the same table: Pythia-70M and Pythia-160M (`step143000`), SmolLM2-135M
  and GPT-2 small; Mini-LLM 150M appears only in the private view.

## Reading the numbers

The assistant is evaluated **in base format**, not with its chat template: `small_lm`
is a zero-shot completion suite and is not a verdict of chat quality. The assistant
trades some `small_lm` points for its chat behaviour; chat quality is measured by the
`chat` suite and the diagnostics.

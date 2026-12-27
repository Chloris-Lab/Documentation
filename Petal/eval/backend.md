# Native backend

`src/petal/eval/backend.py` implements the `lm-eval` model interface on top of
the checkpoints in `models/`: no export and no `config.json` are needed. Context and
continuation are encoded with the same rules as the Hugging Face backend of
`lm-eval` (trailing spaces move to the continuation, an empty context starts with
the end-of-text token, long inputs are truncated on the left, long texts use
disjoint rolling windows), so scores are computed the same way for references and
for your models.

## Likelihood scoring

Likelihood batches are padded and forwarded together over the padded window; the
causal mask and per-item tails are handled in the backend, so batch size does not
change the result. `loglikelihood` sorts requests by descending length, chunks by
the suite `batch_size`, and returns the exact sum of target log-probabilities plus
the greedy flag.

## Cached and batched generation

`NativeLM.generate_until` accelerates greedy generation without changing its
output:

- Seeded with each request's encoded prompt, a generation batch is left-padded
  with the `<eos>` id, with an explicit `attention_mask` and per-item positions so
  padding never affects attention or RoPE.
- Prefill runs through `LLM.forward_cached` (`model.py`), then each step feeds one
  token with a growing KV cache (`past_key_values`) and reads only the last
  position's logits. Finished items stop updating while others
  continue, and EOS / `until` strings stop each item independently.
- Requests whose prompt plus generation budget can overflow the model context
  (or with `use_cache = False`) fall back to the single-request uncached loop,
  which is the reference behavior. `check_generation_invariance` in
  `petal/eval/checks.py` compares cached, batched, single and uncached outputs,
  including a repeat run and an overflow request.

The default `use_cache = True` is only a generation strategy; it never changes
scores or sampled tokens.

## What it relies on from the training code

- `petal.checkpoints.load_model(path, device)` returns `(model, cfg)`, and
  `load_tokenizer(path)` reads the `tok.json` next to the checkpoint.
- `model(x)` returns `(logits, loss)`, `model.c` is the configuration with `ctx`.
- `model.forward_cached(x, past_key_values=..., attention_mask=..., position_ids=..., last_only=True)`
  returns `(logits, past)` for incremental generation.
- `tok.json` defines an `<eos>` token.

These entry points are also what the training code itself uses — see
[Petal architecture](../architecture.md#sizes). If one of them changes, the
native backend breaks: that is the coupling to watch.

`petal-eval check` runs batch invariance (`loglikelihood` batch 1 vs 8),
generation invariance (cached batch, repeat, batch 1 and uncached), device
agreement (cuda vs cpu) and an untrained control near chance.

`tests/eval/test_native.py` checks these assumptions against the real training package.

## See also

- [Workflow](workflow.md) — which command uses this backend and when.
- [Petal checkpoints](../checkpoints.md) — the files being loaded.

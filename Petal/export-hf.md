# Export to Hugging Face

Training checkpoints (`.pt`, pickle) stay as-is: they carry optimizer state for
`--resume`. `export` converts the finished weights to the deployable convention, with
zero logit difference (checked automatically, `max abs diff` must be `< 1e-5` before
and after a `from_pretrained` reload).

## Tests before export

Run the suites on the server before exporting, and before uploading to the Hub:

```
cloud/run.sh test
```

It runs `uv run pytest` for the whole repository, including the eval and HF export
tests. `cloud/run.sh eval`
then runs the protocol checks on the new checkpoint. To run the tests and export both
the base and the assistant of the configured `SIZE` in one command:

```
cloud/run.sh export-hf
```

The manual per-model commands:

```
uv run export models/32k/40M/mini-llm-base-40M-35096steps.pt --base
uv run export models/32k/40M/mini-llm-assistant-40M.pt
uv run export models/16k/mini-llm-base-34M-12000steps.pt --base
uv run export models/16k/mini-llm-assistant-34M.pt
uv run export models/16k/mini-llm-base-70M-22000steps.pt --base
uv run export models/16k/mini-llm-assistant-70M.pt
uv run export models/digit32k/150M/petal-1-150M-base-53975steps.pt --base
uv run export models/digit32k/150M/petal-1-150M.pt
```

`--base` is for base models: the tokenizer ships without the chat template and
`generation_config.json` keeps the model defaults instead of the assistant's sampling.
Output directories are `exports/<checkpoint stem>-hf` at the repository root
(`--out` overrides); `exports/` and `*.safetensors` are ignored by Git. A new
`petal-1-150M.pt` therefore exports to `exports/petal-1-150M-hf/`.
The HF format's `model_type` is `petal_llm` (was `mini_llm` for legacy exports).
Export refuses a native/HF weight mismatch (`missing`/`unexpected` keys must both be
empty).

## Output

Each output directory is self-contained and Hub-ready:

| File                        | Content                                                              |
| --------------------------- | -------------------------------------------------------------------- |
| `config.json`               | Model configuration (`model_type: petal_llm`)                        |
| `model.safetensors`         | Weights, tied `head` deduplicated (`emb.weight` saved once)          |
| `tokenizer.json` + `tokenizer_config.json` | Tokenizer with `model_max_length: 2048`; assistant includes `chat_template.jinja` |
| `chat_template.jinja`       | Assistant only: exact training prompt format                         |
| `generation_config.json`    | Assistant: same sampling as `chat.py`; base: model defaults          |
| `configuration_petal_llm.py` / `modeling_petal_llm.py` | For `trust_remote_code` (new exports; legacy exports ship `configuration_mini_llm.py` / `modeling_mini_llm.py`) |

### Tokenizer and chat template

The tokenizer is written with `model_max_length = 2048` (the Petal 1 context; the
config's `max_position_embeddings` is authoritative for a given model) and
`pad_token = eos_token = "<eos>"`.

For an assistant in the `digit32k` lineage (Petal 1), the chat template renders the
exact training format from `prompt.format_history`:

```
System: Today is YYYY-MM-DD.

<DEFAULT_SYSTEM_PROMPT>
User: <question>
Assistant: <answer>
User: <question>
Assistant:
```

- The date is computed at call time (`strftime_now('%Y-%m-%d')`), so a long-running
  process never serves yesterday's date; it matches `chat.current_date()`.
- If the first message has role `system`, its content is emitted as the `System:`
  line instead of the default date + persona header; otherwise the default header is
  prepended automatically.
- Roles render as `System: ...`, `User: ...`, `Assistant: ...` with `\n` between
  lines and a trailing newline after each complete message; `add_generation_prompt`
  appends `Assistant:`. Multi-turn histories keep every answered turn.
- Legacy lineages (`16k`, classic `32k`) keep the plain
  `User: <question>\nAssistant:` single-turn template with no `System:` line.
- Base exports (`--base`) ship **no** `chat_template.jinja` (and no template in
  `tokenizer_config.json`).

### Generation defaults

Assistant exports write `generation_config.json` aligned with `chat.py`:

```json
{
  "do_sample": true,
  "temperature": 0.7,
  "top_k": 40,
  "repetition_penalty": 1.15,
  "no_repeat_ngram_size": 4,
  "max_new_tokens": 256,
  "eos_token_id": 0,
  "pad_token_id": 0
}
```

The native `chat.py` applies `repetition_penalty` only to the recent window of
128 generated tokens (not the prompt or the whole history), blocks repeated
4-grams within generated tokens, and stops on `\nUser:` / `\nSystem:` or EOS;
its new-token cap is 256. Hugging Face `generate()` applies `repetition_penalty`
and `no_repeat_ngram_size` to the whole prompt-plus-generated sequence and has
no built-in stop strings, so the exported settings match the CLI defaults but
are not token-identical without the same stop handling in the client.

Base exports omit these assistant defaults and keep the model defaults.

### Model code and state

`modeling_petal_llm.py` implements the same math as `model.py` and supports standard
Hugging Face generation/inference:

- `forward(input_ids, attention_mask=..., position_ids=..., past_key_values=...,
  labels=..., use_cache=...)` returns a `CausalLMOutputWithPast`.
- `attention_mask` handles left padding with correct positions and causal masking.
- `past_key_values` accepts `DynamicCache` or a tuple of per-layer `(key, value)`
  pairs, and `use_cache` toggles cache creation; incremental cached decoding matches
  full forwards.
- `labels` are shifted next-token targets (`logits[..., :-1]` against
  `labels[..., 1:]`) with `ignore_index = -100`, matching native SFT masking.
- RoPE `cos`/`sin` buffers are non-persistent: they are not saved in
  `model.safetensors`, and `_init_weights` recomputes them after `from_pretrained` as
  well as at construction. The tied head is declared with
  `_tied_weights_keys = {"head.weight": "emb.weight"}`, so reload preserves
  `head.weight is emb.weight`.
- `GenerationMixin` provides `generate()` with the usual cache, `max_new_tokens`,
  `do_sample`, `temperature`, `top_k`, `repetition_penalty` and
  `no_repeat_ngram_size` controls.

```python
from transformers import AutoModelForCausalLM, AutoTokenizer
tok = AutoTokenizer.from_pretrained("exports/petal-1-150M-hf", trust_remote_code=True)
model = AutoModelForCausalLM.from_pretrained("exports/petal-1-150M-hf", trust_remote_code=True)
```

`tests/test_hf_export.py` covers logit parity, save/reload parity, tied weights,
non-persistent buffers, template rendering, attention masks, KV cache, shifted labels
and generation defaults; `cloud/run.sh test` runs the whole suite (training and eval)
before export.

## Model card

Each export needs a current model card in its directory. The local copies under
`hf/mini-llm-assistant-*/README.md` are **legacy 1.0 artifacts**: their names, 512
context, 2 SFT epochs, old sampling defaults and Mini-Eval links do not describe a
Petal 1 (or later) export. Do not reuse their numbers or template for a new release.

A Petal 1 (`petal-1-150M`) card should state:

- **Name/identity**: `Petal 1 150M` (`petal-1-150M`), an assistant built and trained
  by Chloris; repository hosts the assistant at the root and the base under `base/`.
- **Architecture**: 152,596,224 parameters total (127,430,400 non-embedding),
  decoder-only transformer (RMSNorm, RoPE, causal attention, SwiGLU), tied input/output
  embedding; 32,768-token `digit32k` BPE vocabulary (digits split); context length
  **2048 tokens**.
- **Training**: ~7.0B pretraining tokens on FineWeb-Edu + Wikipedia (53,375 steps),
  a 600-step format stage (`midtrain`), then 1-epoch SFT on Dolly-15k, No Robots,
  OpenAssistant oasst2, GSM8K, alpaca-cleaned (capped at 15% of supervised tokens),
  identity/small-talk, system-prompt variations, dates and synthetic arithmetic
  (math capped at 30% of supervised tokens) with 15% raw-text replay. Seeds are
  deterministic (`--seed 1234` / `PETAL_SEED`).
- **Prompt format**: the `System:` / `User:` / `Assistant:` template above with the
  default persona and injected current date; `chat_template.jinja` matches it.
- **Generation defaults**: `chat.py` values listed above (temperature 0.7, top-k 40,
  repetition penalty 1.15 over a recent 128-token window, no-repeat 4-grams,
  stop on `\nUser:` / `\nSystem:`, max 256 new tokens; the export's
  `generation_config.json` carries the same numbers except the native window) or
  the model's own `generation_config.json`.
- **The base model** (under `base/`): same architecture and pretraining, raw completion
  without a chat template or assistant sampling defaults; load with `subfolder="base"`.
- **Limitations**: limited factual recall at ~150M parameters, English only, basic
  arithmetic is approximate, can hallucinate details; verify important facts. Note
  that the frozen chat suite is a regression benchmark, not an open-ended chat rating.
- **Links**: Chloris-Lab/Petal source, Chloris-Lab/Documentation (training and eval
  protocol), and the release's evaluation report once published.

Copy the finished card into the export directory before uploading, so the Hub renders
details and cross-links. For releases with the base in the same repository, upload the
same card to the repository root alongside the assistant files.

## Upload

Legacy examples (40M separate base repo, 70M/150M base under `base/`):

```
hf upload GautierP/MiniLLM-40M-base exports/mini-llm-base-40M-35096steps-hf .
hf upload GautierP/MiniLLM-40M      exports/mini-llm-assistant-40M-hf .
hf upload GautierP/MiniLLM-150M exports/mini-llm-base-150M-34332steps-hf base
hf upload GautierP/MiniLLM-70M  exports/mini-llm-base-70M-22000steps-hf base
```

Load a base model from a subfolder with `subfolder="base"`:

```python
tok = AutoTokenizer.from_pretrained(repo, subfolder="base", trust_remote_code=True)
model = AutoModelForCausalLM.from_pretrained(repo, subfolder="base", trust_remote_code=True)
```

For the new Petal release, upload the assistant export at the repository root and the
`--base` export under `base/`, with the updated model card.

## See also

- [Design notes](design-notes.md) — `model.py` and `modeling_petal_llm.py` implement
  the same math and must change together.
- [Petal-CLI inference](../Petal-CLI/inference.md) — the exported directory is one of
  the two formats the CLI can load.

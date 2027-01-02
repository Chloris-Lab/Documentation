# Design notes

Things to keep in mind when changing the code:

- Token ids are stored as `uint16` in the `.bin` files, so `Cfg.vocab` must stay at or
  below 65,536. Changing `vocab` **or switching tokenizer lineage** invalidates
  `tok.json` and the data: delete them and run `prep` again (for the Petal 1 digit-split
  tokenizer, `prep --lineage digit32k` writes `models/digit32k/tok.json`; the legacy
  `models/32k/tok.json` is left untouched so the 40M keeps working). See
  [Data](data.md#tokenized-files).
- Naming: releases use `petal-<version>-<size>`, e.g. `petal-1-150M` — the
  version is a separate constant (`MODEL_VERSION = os.environ.get("PETAL_VERSION", "1")`
  in `config.py`, e.g. `PETAL_VERSION=1.1 cloud/run.sh train`). SFT identity pairs use
  that same configured version, so a release trains its own name. Files:
  `petal-1-150M-base-53375steps.pt` (base), `petal-1-150M-base-53975steps.pt`
  (after the format stage), `petal-1-150M.pt` (final assistant). Dotted versions like
  `petal-1.1-150M.pt` are accepted by the checkpoint resolver too. The `digit32k` and
  `150M` folder names stay as technical identifiers in code and checkpoints.
  `mini-llm-*` file names are legacy: the checkpoints still load and the resolution
  falls back to them, but new runs use the Petal names.
- The prompt format is defined once, in
  [`prompt.py`](https://github.com/Chloris-Lab/Petal/blob/main/src/petal/prompt.py),
  and is **versioned by tokenizer lineage** (`Cfg.lineage`): legacy lineages train and
  infer with `User:/Assistant:`, the `digit32k` lineage always sends a System line. A
  checkpoint carries its own configuration, so presets can change without breaking old
  models; do not change a lineage's format silently. See
  [Architecture](architecture.md#conversation-format).
- Checkpoints store the configuration as a plain dictionary. Adding a field with a
  default value to `Cfg` keeps old checkpoints loadable; renaming or removing a field
  does not. See [Checkpoints](checkpoints.md#compatibility-rules).
- Checkpoints are loaded with `weights_only=True`. Only legacy checkpoints that
  pickled the `Cfg` object itself fall back to unrestricted loading. Never load a
  `.pt` file from an untrusted source.
- The distillation teacher is a derived file (`teacher-150M-base.pt`). Do not
  overwrite `mini-llm-base-150M-34332steps.pt` with a converted copy: the eval registry pins
  its `sha256`, and re-saving changes the bytes even when the weights are identical.
- `prep.py` ends with `os._exit(0)` on purpose: the Hugging Face streaming workers can
  keep the interpreter from exiting after the data is written. The files are already
  closed at that point.
- The format stage (`midtrain.py`) is intentionally separate from both pretraining and
  SFT. It reads `data/train.bin` only for replay batches, never rewrites `train.bin` or
  `val.bin`, and saves a new base checkpoint whose step count is the pretrained count
  plus the stage length — so checkpoint selection needs no special case and the
  pretrained file stays on disk. Folding the markup into pretraining would make the base
  checkpoint chat-shaped and unrecoverable; leaving it to SFT spends supervised budget on
  `System:`/`User:`/`Assistant:` instead of on answers.
- SFT mix limits are shares of **supervised tokens**, not example counts:
  `--ai-share` (default `AI_MAX_SHARE` 0.15) caps alpaca; `--math-share` (default
  `MATH_MAX_SHARE` 0.2) caps the whole maths family (GSM8K, arithmetic, synthetic
  arithmetic, stories, skills and logic); `--instruction-share` (0.12) caps the
  instruction/style family (variations, dates, instructions);
  `--honesty-share` (0.06) and `--language-share` (0.08) cap the honesty and
  language generators. All must be in `[0, 1)`. `cap_family_share` subtracts the
  family tokens already in the mix from the budget and shuffles with a fixed seed
  before trimming, so the final share of the family is held and the same sources
  always produce the same mix. Every run prints the realized token shares by
  group instead of only the requested caps. Downloaded SFT pairs and
  conversations pass `data/filters.py` first (preambles, role leaks, trailing
  questions, repetition, over-long answers to simple questions, duplicates and
  near-duplicates); controlled synthetic generators are not filtered. See
  [Data](data.md#sft). Validation (500 examples) is stratified across the six
  families — chat, instruction, honesty, language, maths, identity — with at
  least one example per family and proportional quotas; `sft` prints the
  validation family counts. `sft` also draws `SFT_REPLAY` (0.15, `--replay`) of
  its microbatches as raw windows from `data/train.bin` with a separate
  seed-derived RNG stream, mirroring the format stage — this is what keeps the
  base distribution (and wikitext/lambada) from collapsing during SFT. Validation
  loss is weighted by supervised tokens, AdamW applies weight decay only to
  matrices (`ndim >= 2`), and both `pretrain`/`midtrain`/`sft` seed
  Python/NumPy/torch/CUDA with `seed_all` (default 1234, `--seed` / `PETAL_SEED`),
  saved in checkpoints and checked on `--resume`. Identity-leaky assistant turns
  are dropped everywhere, including inside multi-turn conversations.
- `chat.py` decoding defaults are bounded on purpose: `repetition_penalty` 1.15 is
  applied only to the last 128 generated tokens, repeated 4-grams are blocked
  within generated tokens, generation stops on `\nUser:` / `\nSystem:` or EOS, and
  the new-token cap is 256. The frozen `chat` suite deliberately runs raw greedy
  (no penalties) so its numbers measure the model; `petal-eval diagnose` compares
  both profiles. `export` writes the same numbers to `generation_config.json`
  (`no_repeat_ngram_size: 4`, `max_new_tokens: 256`); Hugging Face applies its
  penalty and n-gram blocking to the whole prompt-plus-generated sequence.
- SFT masks everything that is not an answer (system header, questions) with labels
  `-100` and pads with the `<eos>` id, because the tokenizer only defines `<eos>` as a
  special token. Multi-turn conversations supervise every assistant turn and close
  each one with `<eos>`, matching what generation would emit.
- `*.pt`, `*.safetensors`, `*.bin`, `data/` and `exports/` are ignored by Git, and
  the lineage `tok.json` files (`models/16k/tok.json`, `models/32k/tok.json`,
  `models/digit32k/tok.json`) are tracked. Do not `git add -f` model files.
- `model.py` (training) and `modeling_petal_llm.py` (HF deploy) implement the same
  math; `tests/test_hf_export.py` checks logit parity, attention masks, KV cache and
  shifted labels. Change both together. Both native and HF RoPE `cos`/`sin` buffers
  are non-persistent: the HF class recomputes them in `_init_weights` (including on
  `from_pretrained`), they are absent from `model.safetensors`, and tied weights are
  saved once (`emb.weight`, with `_tied_weights_keys = {"head.weight": "emb.weight"}`).
  The exported template must render the exact `prompt.format_history` header and
  generation defaults must match `chat.py`. See [Export](export-hf.md).

## See also

- [Architecture](architecture.md) — the model these constraints apply to.
- [Training](training.md) — the pipeline around them.

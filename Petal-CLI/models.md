# Models storage

Each installed model is a directory:

```
$PETAL_MODELS_DIR/mini-llm-70m/
  manifest.json
  model.safetensors / *.pt
  config.json / tok.json
  tokenizer.json
```

`manifest.json` is optional for local models (Petal checkpoints and HF exports never
have one). When present it lists `files[{path, sha256, size}]` and is verified by
`models list`/`info`; a failed check marks the model as not usable.

The previous `MINI_MODELS_DIR` is accepted as a fallback.

## Discovery

`petal-cli` looks for models in three places:

1. **installed** — directories under `$PETAL_MODELS_DIR` (created by `models pull`).
2. **registered** — `id -> path` entries in the config `models` map (created by
   `models add` or `models use <path>`).
3. **discovered** — usable model directories found under the search roots, at depth 0,
   1 or 2: `PETAL_MODELS_PATH`, config `search_paths`, then `../Petal/models`,
   `../Petal/exports`, `Petal/models`, `Petal/exports` and `models` relative to the
   binary and to the current directory. For example `../Petal/models/digit32k/150M`
   is discovered as `petal-1-150M` (the stem of the checkpoint that will be loaded),
   and `../Petal/exports/petal-1-150M-hf` as `petal-1-150M-hf`.

A directory is usable when it contains either a native checkpoint (`*.pt` other than
`*.state.pt`, with `tok.json` in the directory or its parent) or an HF export
(`config.json` + `model.safetensors`/shards + `tokenizer.json`/`tokenizer_config.json`).
Tokenizer-only directories such as `Petal/models/16k` are reported as
`no checkpoint (.pt) found here`, not as models.

Model resolution (`--model`, `models info/use/remove`, chat `/model`) accepts a path
(contains `/` or starts with `.`), an exact id, or a unique prefix/substring
(`petal-1-150M-h` resolves `petal-1-150M-hf`). Ambiguous prefixes list the matches;
unknown ids suggest the closest available name.

## `models list`, `info`, `add`, `use`, `remove`, `scan`

`models list` shows `ID, format (hf/native-pt/unknown), size, source
(installed/registered/discovered), status (ok or the reason), path`, with `*` marking
the model used by default (configured default, or the auto-picked one). `list` with no
argument to `petal-cli models` is the same.

`models info` works on an installed model id, a discovered model, or on a path, and
shows the selected checkpoint for native directories.

`models add <path> [--name <id>]` registers a local directory by absolute path (no copy,
no symlink). `models use <id|path>` sets `default_model`; a path is registered first.
`models remove <id>` drops a registered entry (and clears `default_model` if it pointed
to it); for installed models the files stay unless `--delete` is passed. Discovered
models are not owned by the CLI and cannot be removed. `models scan` prints the search
paths and every discovered model.

## `models pull`

Two sources:

- **Hugging Face** — any argument containing `/` (`owner/name`), for example
  `petal-cli models pull GautierP/Petal-1-150M`. The CLI lists files through
  `https://huggingface.co/api/models/<repo>?blobs=true`, downloads each from
  `/resolve/main/<file>` into `$PETAL_MODELS_DIR/<name>/`, verifies sizes and LFS
  sha256 when provided, writes a `manifest.json` with sha256 of every file, then does
  an atomic rename. `--hf-endpoint` or `HF_ENDPOINT` selects another endpoint;
  `HF_TOKEN` is sent when set (gated repos).
- **Registry** — a plain id with `registry_url` configured or `--registry <base-url>`:
  fetches `<base>/<id>/manifest.json` and the listed files, verifies sha256 + sizes,
  then renames atomically. No official download URL is bundled.

Both paths stream to `*.part` files and resume with HTTP `Range` when a partial file
exists, print progress on a terminal (one completion line per file otherwise), refuse
to overwrite an existing model unless `--force` is passed, and reject `..` / absolute
paths in manifests. The download timeout is 2 hours; files above 8 GiB are refused.

## See also

- [Inference](inference.md) — how these files are loaded at run time.
- [Petal checkpoints](../Petal/checkpoints.md) — the native layout these
  directories mirror.
- [Usage](usage.md) — commands and configuration.

# Petal-CLI

Go CLI (`petal-cli`) to download, manage and chat with Petal locally. No account, no API
key, no remote backend for inference.

Source repository: [github.com/Chloris-Lab/Petal-CLI](https://github.com/Chloris-Lab/Petal-CLI).

- `petal-cli chat` — interactive conversation (Bubble Tea). Works offline once the model is
  installed. Falls back to a plain line-mode REPL on non-terminals.
- `petal-cli run "prompt"` (or `petal-cli "prompt"`) — single prompt, streamed answer on
  stdout, diagnostics on stderr (scriptable; reads stdin when piped).
- `petal-cli models list | add | use | remove | scan | info | pull` — local models,
  auto-discovery, default selection, sha256 verification, atomic install, Hugging Face
  downloads.
- `petal-cli config ...`, `petal-cli doctor`, `petal-cli version`.

Real inference is done by `python/petal_engine.py` (PyTorch + `petal`), spawned as a
child process over JSON lines on stdio. The Go binary never reimplements the network and
never converts weights blindly — see [Inference](inference.md).

## Pages

| Page                        | Content                                                       |
| --------------------------- | ------------------------------------------------------------- |
| [Usage](usage.md)           | Commands, flags, chat commands, config file, env variables    |
| [Inference](inference.md)   | The Go → Python sidecar, JSONL protocol, streaming, devices   |
| [Models storage](models.md) | Discovery, listing, `models add/use/pull`, `manifest.json`    |

## Install

Prerequisites:

- Go >= 1.22 (tested with 1.27.4).
- Python 3.11+ with the `Petal` venv for real inference:
  ```
  cd ../Petal
  uv sync
  ```
  Needs `torch`, `tokenizers`, `transformers`, `safetensors` (already in
  `Petal/pyproject.toml`).
- Model files: either native `models/<dir>/` (`*.pt` + `tok.json`), or an HF export
  (`config.json` + `model.safetensors` + `tokenizer.json`) — both produced by
  [Petal](../Petal/README.md).

```
cd Petal-CLI
go build -o petal-cli ./cmd/petal
./petal-cli doctor
./petal-cli --help
```

Python, engine and `src` are auto-detected from the binary location and the current
directory (`../Petal/.venv/bin/python`, `../Petal/src`, `python/petal_engine.py`). Manual
override only if auto-detect fails:

```bash
export PETAL_ENGINE_PATH="$PWD/python/petal_engine.py"
export PETAL_PYTHON="$PWD/../Petal/.venv/bin/python"
```

The previous `MINI_ENGINE_PATH` and `MINI_PYTHON` are still accepted as a fallback.

`petal-cli chat --mock` / `petal-cli run --mock` work without any model (deterministic fake
replies, dev only).

When running next to the Petal repo, local models are discovered automatically from
`../Petal/models` and `../Petal/exports`, so no setup is needed:

```bash
./petal-cli run "What is 2+2?"
./petal-cli chat
```

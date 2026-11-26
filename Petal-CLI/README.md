# Petal-CLI

Go CLI (`petal`) to download, manage and chat with Petal locally. No account, no API
key, no remote backend for inference.

Source repository: [github.com/Chloris-Lab/Petal-CLI](https://github.com/Chloris-Lab/Petal-CLI).

- `petal chat` — interactive conversation (Bubble Tea). Works offline once the model is
  installed.
- `petal run "prompt"` — single prompt, stdout = answer, stderr = diagnostics
  (scriptable).
- `petal models list | info | pull` — local registry, sha256 verification, atomic
  install.

Real inference is done by `python/petal_engine.py` (PyTorch + `mini_llm`), spawned as a
child process over JSON lines on stdio. The Go binary never reimplements the network
and never converts weights blindly — see [Inference](inference.md).

## Pages

| Page                        | Content                                                     |
| --------------------------- | ----------------------------------------------------------- |
| [Usage](usage.md)           | Commands, chat keys, configuration file, env variables      |
| [Inference](inference.md)   | The Go → Python sidecar, the JSONL protocol, offline rules  |
| [Models storage](models.md) | Installed model layout, `manifest.json`, `models pull`      |

## Install

Prerequisites:

- Go >= 1.22 (tested with 1.27.1).
- Python 3.11+ with the `Mini-LLM` venv for real inference:
  ```
  cd ../Mini-LLM
  uv sync
  ```
  Needs `torch`, `tokenizers`, `transformers`, `safetensors` (already in
  `Mini-LLM/pyproject.toml`).
- Model files: either native `models/<dir>/` (`*.pt` + `tok.json`), or an HF export
  (`config.json` + `model.safetensors` + `tokenizer.json`) — both produced by
  [Mini-LLM](../Mini-LLM/README.md).

```
cd Petal-CLI
go build -o petal ./cmd/petal
./petal --help
```

Set the engine + python for real inference (auto-detected when you run from Petal-CLI
next to Mini-LLM):

```bash
# auto: finds ../Mini-LLM/.venv/bin/python and ../Mini-LLM/src + python/petal_engine.py
# manual override only if auto-detect fails:
export PETAL_ENGINE_PATH="$PWD/python/petal_engine.py"
export PETAL_PYTHON="$PWD/../Mini-LLM/.venv/bin/python"
```

The previous `MINI_ENGINE_PATH` and `MINI_PYTHON` are still accepted as a fallback.

`petal chat --mock` / `petal run --mock` work without any model (deterministic fake
replies, dev only).

Try Petal 1 150M (native `.pt`, no install needed):

```bash
./petal run --model ../Mini-LLM/models/digit32k/150M "What is 2+2?" --max-tokens 32
./petal chat --model ../Mini-LLM/models/digit32k/150M
```

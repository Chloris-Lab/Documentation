# Usage

```bash
# mock (no model needed)
./petal run --mock "Hello"
./petal chat --mock

# real local model (needs PETAL_PYTHON + PETAL_ENGINE_PATH)
./petal run --model ../Mini-LLM/models/digit32k/150M "Hello" --max-tokens 64
./petal run --model ../Mini-LLM/exports/petal-1-150M-hf "Hello" --max-tokens 64 --temperature 0.5
./petal run --model ../Mini-LLM/models/16k "Hello" --max-tokens 64   # legacy 1.0 assistant

# models
./petal models list
./petal models info ../Mini-LLM/models/digit32k/150M
./petal models info ../Mini-LLM/exports/petal-1-150M-hf
./petal models pull mini-llm-70m --registry https://example.com/models
```

Chat keys: `Enter` send, `/reset` clear the transcript, `/quit` or `Ctrl+C` exit. The
transcript is in-memory only, never written to disk. What reaches the model is
decided by the engine from the model's lineage (single-turn for 1.0, four answered
exchanges for Petal 1) — see below; the CLI itself always sends the transcript.

The format is exactly the training format (see `../Mini-LLM/src/mini_llm/prompt.py` and
[Mini-LLM architecture](../Mini-LLM/architecture.md#conversation-format)):

- **1.0 lineages** (`16k`, legacy `32k`, no system prompt): trained single-turn — only
  the current question is sent. History is kept for display and `/reset` clears it,
  but it is never fed back to the model.
- **Petal 1** (`digit32k`, `System: ...` format): the system line, the last four answered
  exchanges and the current question. The system line is the default persona prefixed
  with `Today is YYYY-MM-DD.`, recomputed on every request, so a session left open
  overnight picks up the new date instead of serving the one from startup. Long
  conversations are truncated from the front to fit the context window.

## Configuration file

JSON at `ConfigFilePath()` (see `internal/config` in the source repository). Example:

```json
{
  "default_model": "petal-1-150M",
  "models_dir": "/data/petal/models",
  "engine_path": "/opt/petal/petal_engine.py",
  "temperature": 0.5,
  "max_tokens": 256,
  "registry_url": "https://example.com/models"
}
```

If the Petal config file does not exist yet, the previous `mini/config.json` is read
instead. New writes go to the Petal path.

## Paths

Default paths per platform:

| Platform | Models                                                      | Config                                               |
| -------- | ----------------------------------------------------------- | ---------------------------------------------------- |
| macOS    | `~/Library/Application Support/petal/models`                | `~/Library/Application Support/petal/config.json`    |
| Linux    | `~/.local/share/petal/models`                               | `~/.config/petal/config.json`                        |
| Windows  | `%APPDATA%/petal/models`                                    | `%APPDATA%/petal/config.json`                        |

The previous `mini/` paths are still read as a fallback.

## Environment variables

| Variable              | Effect                                        |
| --------------------- | --------------------------------------------- |
| `PETAL_MODELS_DIR`    | Overrides the models directory                |
| `PETAL_DEFAULT_MODEL` | Overrides the default model                   |
| `PETAL_ENGINE_PATH`   | Path to `petal_engine.py`                     |
| `PETAL_CONFIG`        | Overrides the config file path                |

`PETAL_PYTHON` selects the Python interpreter that runs the engine (auto-detected,
see the [category overview](README.md#install)). Each `PETAL_*` variable falls back to
its `MINI_*` counterpart when unset.

## See also

- [Inference](inference.md) — what happens when you run a prompt.
- [Models storage](models.md) — what `models list/info/pull` operate on.

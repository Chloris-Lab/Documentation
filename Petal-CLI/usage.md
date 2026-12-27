# Usage

```bash
# mock (no model needed)
petal-cli run --mock "Hello"
petal-cli chat --mock

# real local model: auto-discovered from ../Petal/models or ../Petal/exports
petal-cli "What is 2+2?"                 # bare prompt = single run
petal-cli run "What is 2+2?"
petal-cli run "Hello" --model petal-1-150M --max-tokens 64
petal-cli run "Hello" --model petal-1-150M-hf --temperature 0.5 --device mps
echo "Hello" | petal-cli run --json

# conversation
petal-cli chat
petal-cli chat --model petal-1-150M-hf --temperature 0.7

# models
petal-cli models list
petal-cli models info petal-1-150M
petal-cli models add ../Petal/models/digit32k/150M --name my-model
petal-cli models use petal-1-150M
petal-cli models scan
petal-cli models remove my-model
petal-cli models pull GautierP/Petal-1-150M
petal-cli models pull mini-llm-70m --registry https://example.com/models

# setup and config
petal-cli doctor
petal-cli config list
petal-cli config set default_model petal-1-150M
petal-cli config set temperature 0
petal-cli config path
petal-cli version
```

Running `petal-cli` with no argument starts `chat` with the default model; when no default
is configured, the first usable discovered model is used (preferring `petal-1-150M`) and
the CLI prints how to pin it with `petal-cli models use <id>`. An unknown single word
that looks like a command gets a "Did you mean …?" suggestion; use
`petal-cli run "<text>"` to send arbitrary text.

## `run` / bare prompt flags

| Flag | Effect |
| --- | --- |
| `-m, --model <id\|path>` | model id, unique prefix, or directory |
| `--max-tokens <n>` | max new tokens (`0` = model default) |
| `--temperature <x>` | sampling temperature (`0` = greedy) |
| `--top-k <n>` / `--top-p <x>` | sampling filters |
| `--repetition-penalty <x>` | repetition penalty (`1` = off) |
| `--seed <n>` | reproducible generation |
| `--system <text>` | custom system prompt |
| `--device auto\|cpu\|cuda\|mps` | compute device (default `auto`) |
| `--json` | print `{text, model, model_path, format, device, duration_ms, ...}` on stdout |
| `--mock` | deterministic fake replies (dev only) |
| `-v, --verbose` | model, path, device, load and generation timings on stderr |
| `-q, --quiet` | suppress notices on stderr |

`--temperature 0`, `--max-tokens 0` and config `temperature: 0` are honoured explicitly
(they are not confused with "unset"). Without `--json`, tokens are streamed to stdout as
they are generated; diagnostics go to stderr.

## Chat

Interactive (TTY) mode is a Bubble Tea full-screen app. Keys: `Enter` send, `↑`/`↓` input
history, `Esc` clears the input or cancels the current generation, `Ctrl+C` or `/quit`
exit. Tokens are displayed as they stream in.

Slash commands:

| Command | Effect |
| --- | --- |
| `/help` | list commands |
| `/model <id\|path>` | switch model (reloads the engine, clears the conversation) |
| `/temp <x>` | change sampling temperature (`0` = greedy) |
| `/tokens <n>` | change max new tokens |
| `/system <text>` | set a system prompt (no text clears it) |
| `/clear` (or `/reset`) | clear the conversation |
| `/save [file]` | write the transcript as markdown (default `petal-chat.md`) |
| `/copy` | copy the last reply to the clipboard |
| `/quit` | exit |

When stdin or stdout is not a terminal, `chat` runs a plain line-mode REPL (`You> ` /
`Petal> `) supporting `/reset`, `/help` and `/quit`, streaming the reply on stdout.

The transcript is in-memory only unless `/save` is used. What reaches the model is
decided by the engine from the model's lineage (single-turn for 1.0, four answered
exchanges for Petal 1) — see below; the CLI itself always sends the transcript.

The format is exactly the training format (see `../Petal/src/petal/prompt.py` and
[Petal architecture](../Petal/architecture.md#conversation-format)):

- **1.0 lineages** (`16k`, legacy `32k`, no system prompt): trained single-turn — only
  the current question is sent. History is kept for display and `/reset` clears it,
  but it is never fed back to the model.
- **Petal 1** (`digit32k`, `System: ...` format): the system line, the last four answered
  exchanges and the current question. The system line is the default persona prefixed
  with `Today is YYYY-MM-DD.` unless `--system` or `/system` provides one; it is recomputed
  on every request. Long conversations are truncated from the front to fit the context
  window.

## Configuration file

JSON at `ConfigFilePath()`. Example:

```json
{
  "default_model": "petal-1-150M",
  "models_dir": "/data/petal/models",
  "search_paths": ["/data/petal/exports"],
  "engine_path": "/opt/petal/petal_engine.py",
  "temperature": 0.5,
  "max_tokens": 256,
  "registry_url": "https://example.com/models",
  "models": { "local-150M": "/data/petal/models/digit32k/150M" }
}
```

`petal-cli config path` prints the file path, `config list` the effective values,
`config get/set/unset <key>` edit one key, `config edit` opens it in `$EDITOR` and
`config reset` deletes it. Keys: `default_model`, `models_dir`, `search_paths`,
`engine_path`, `temperature`, `max_tokens`, `registry_url`, `models` (`id=path` pairs
separated by `:`). If the Petal config file does not exist yet, the previous
`mini/config.json` is read instead. New writes go to the Petal path.

## Paths

Default paths per platform:

| Platform | Models                                                      | Config                                               |
| -------- | ----------------------------------------------------------- | ---------------------------------------------------- |
| macOS    | `~/Library/Application Support/petal/models`                | `~/Library/Application Support/petal/config.json`    |
| Linux    | `~/.local/share/petal/models`                               | `~/.config/petal/config.json`                        |
| Windows  | `%APPDATA%/petal/models`                                    | `%APPDATA%/petal/config.json`                        |

The previous `mini/` paths are still read as a fallback.

Search roots for auto-discovery are, in order: `PETAL_MODELS_PATH`, config
`search_paths`, then `../Petal/models`, `../Petal/exports`, `Petal/models`,
`Petal/exports` and `models` relative to the binary directory and to the current
directory (only directories that exist are kept).

## Environment variables

| Variable              | Effect                                              |
| --------------------- | --------------------------------------------------- |
| `PETAL_MODELS_DIR`    | Overrides the models directory                      |
| `PETAL_MODELS_PATH`   | Extra discovery roots (path-list separated)         |
| `PETAL_DEFAULT_MODEL` | Overrides the default model                         |
| `PETAL_ENGINE_PATH`   | Path to `petal_engine.py`                           |
| `PETAL_SRC`           | Path to the Petal `src` directory (`petal` package) |
| `PETAL_CONFIG`        | Overrides the config file path                      |
| `PETAL_TEMPERATURE`   | Overrides the sampling temperature                  |
| `PETAL_MAX_TOKENS`    | Overrides the max new tokens                        |
| `PETAL_REGISTRY_URL`  | Overrides the registry used by `models pull`        |
| `PETAL_PYTHON`        | Python interpreter that runs the engine             |
| `HF_TOKEN`            | Token sent when pulling gated Hugging Face repos    |
| `HF_ENDPOINT`         | Hugging Face endpoint (default `https://huggingface.co`) |

Each `PETAL_*` variable falls back to its `MINI_*` counterpart when unset. Python,
engine and `src` are auto-detected (see the [overview](README.md#install)).

## See also

- [Inference](inference.md) — what happens when you run a prompt.
- [Models storage](models.md) — what `models ...` operates on.

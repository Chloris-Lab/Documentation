# Inference

## How it works

```
petal-cli (Go: Cobra + Bubble Tea)
  └─ LocalGenerator (internal/inference/local.go)
       └─ python3 python/petal_engine.py  (JSONL stdin/stdout, logs on stderr)
            ├─ native .pt via petal.checkpoints.load_model
            └─ HF dir via transformers AutoModelForCausalLM
```

- No TCP port, binds nowhere. The child is killed on `Close()`; no orphan process.
- The engine runs one request at a time. Go holds a mutex per request and reads engine
  responses in a helper goroutine so a cancelled generation (`Esc` in the TUI) can be
  interrupted with `SIGINT`; the engine catches it, answers
  `{"ok": false, "error": "cancelled"}` and keeps serving.
- Engine stderr is captured in a ring buffer (last 80 lines, tee'd to stderr only with
  `--verbose`) and appended to load/generation errors as `--- engine output ---`.
  The TUI therefore never gets engine logs painted over the alt-screen.

The engine reuses the training code directly: native checkpoints load through
`petal.checkpoints`, so the CLI never reimplements the network and never converts
weights blindly. The interface it relies on is the one described in
[Petal architecture](../Petal/architecture.md#sizes). HF directories are the
ones produced by [Petal export](../Petal/export-hf.md).

## JSONL protocol

Requests on stdin (one JSON object per line):

```json
{"cmd":"load","model_dir":"/path/to/model","device":"auto"}
{"cmd":"generate","messages":[{"role":"user","content":"hi"}],"max_tokens":256,"temperature":0.5,"top_k":40,"top_p":0,"repetition_penalty":1.15,"seed":null,"stream":true}
{"cmd":"quit"}
```

`load` responds once with `{"ok":true,"model":"…","ctx":2048,"kind":"hf","device":"mps","lineage":"digit32k"}`.
With `stream: true` a `generate` request responds with zero or more
`{"ok":true,"event":"token","text":"…"}` lines followed by
`{"ok":true,"event":"done","text":"<full reply>"}`; without streaming it responds with
`{"ok":true,"text":"<full reply>"}`. Errors are a single `{"ok":false,"error":"…"}`.
Decoding is incremental: a token piece is only emitted once it decodes without an
incomplete UTF-8 replacement character.

Sampling defaults come from the model lineage (`digit32k`: 512 tokens, repetition
penalty 1.1; other lineages: 256 tokens, 1.15). `temperature <= 0` is greedy decoding;
otherwise top-k, top-p and repetition penalty are applied, and `seed` seeds torch
before the loop. The prompt is trimmed to the context window; generated tokens never
exceed it (`max_tokens` is clipped to `context - prompt_length`).

## Devices

`--device auto|cpu|cuda|mps` (default `auto`) is passed to `load`. `auto` picks CUDA when
available, else Metal (`mps`) on Apple Silicon, else CPU. Native checkpoints and HF
exports use the same resolved device; requesting `cuda`/`mps` without that backend
fails with a clear error instead of silently falling back.

## Conversation format and history

The conversation format is the training format, handled on the Python side; what is
sent follows the lineage: 1.0 lineages are single-turn (current question only), Petal 1
(`digit32k`) gets the system line plus the last four answered exchanges. Long turns
are truncated to fit the context window. A `system` message supplied by `--system` or
`/system` replaces the default persona line. See
[Petal architecture](../Petal/architecture.md#conversation-format).

## Offline

Once the model directory is present, `petal-cli chat` / `petal-cli run` work offline (no
network). The first download obviously needs internet — see
[Models storage](models.md#models-pull).

## Limitations

- Real generation needs Python + torch (~600 MB for 150M fp32). `go build` alone does
  not bundle them.
- Petal hallucinations are possible; 1.0 lineages have no conversation memory.
- Native generation recomputes the full window every token (the checkpoint's
  `forward_cached` KV cache is not used by the engine yet).
- Pull needs a trusted registry or a public Hugging Face repo; no registry URL is
  hardcoded.

## Development

Go side:

```bash
go vet ./...
go test ./...
go build -o petal-cli ./cmd/petal
```

Python side:

```bash
cd ../Petal
uv run pytest -q
echo '{"cmd":"load","model_dir":"models/digit32k/150M"}...' | uv run python ../Petal-CLI/python/petal_engine.py
```

## Layout

```
cmd/petal/main.go
internal/cli/      Cobra commands (chat, run, models, config, doctor, version)
internal/chat/     Conversation + display transcript (uses Generator)
internal/inference/ Generator interface, Mock, Local (stdio sidecar, streaming)
internal/model/    Registry, discovery, manifest verify, pull (registry + HF)
internal/config/   OS paths, JSON config, env overrides, search roots
internal/tui/      Bubble Tea chat UI + Lip Gloss styles
python/petal_engine.py  sidecar
```

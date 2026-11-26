# Inference

## How it works

```
petal (Go: Cobra + Bubble Tea)
  └─ LocalGenerator (internal/inference/local.go)
       └─ python3 python/petal_engine.py  (JSONL stdin/stdout, logs on stderr)
            ├─ native .pt via mini_llm.checkpoints.load_model
            └─ HF dir via transformers AutoModelForCausalLM
```

- No TCP port, binds nowhere. The child is killed on `Close()`; no orphan process.
- Ready for streaming later: the protocol can add `{"token": ...}` messages.

The engine reuses the training code directly: native checkpoints load through
`mini_llm.checkpoints`, so the CLI never reimplements the network and never converts
weights blindly. The interface it relies on is the one described in
[Mini-LLM architecture](../Mini-LLM/architecture.md#sizes). HF directories are the
ones produced by [Mini-LLM export](../Mini-LLM/export-hf.md).

The conversation format is the training format, handled on the Python side; what is
sent follows the lineage: 1.0 lineages are single-turn (current question only), Petal 1
(`digit32k`) gets the system line plus the last four answered exchanges. Long turns
are truncated to fit the context window. See
[Mini-LLM architecture](../Mini-LLM/architecture.md#conversation-format).

## Offline

Once the model directory is present, `petal chat` / `petal run` work offline (no
network). The first download obviously needs internet — see
[Models storage](models.md#models-pull).

## Limitations

- Real generation needs Python + torch (~600 MB for 150M fp32). `go build` alone does
  not bundle them.
- Petal hallucinations are possible; 1.0 lineages have no conversation memory.
- `pull` needs a trusted registry; none is hardcoded.
- CPU is fine. Native checkpoints use the resolved device; HF exports are loaded on
  CPU unless the engine is given `cuda`.

## Development

Go side:

```bash
go vet ./...
go test ./...
go build -o petal ./cmd/petal
```

Python side:

```bash
cd ../Mini-LLM
uv run pytest -q
echo '{"cmd":"load","model_dir":"models/digit32k/150M"}...' | uv run python ../Petal-CLI/python/petal_engine.py
```

## Layout

```
cmd/petal/main.go
internal/cli/      Cobra commands (testable)
internal/chat/     Conversation + display transcript (uses Generator)
internal/inference/ Generator interface, Mock, Local (stdio sidecar)
internal/model/    Registry, manifest verify, pull
internal/config/   OS paths, JSON config, env overrides
internal/tui/      Bubble Tea chat UI + Lip Gloss styles
python/petal_engine.py  sidecar
```

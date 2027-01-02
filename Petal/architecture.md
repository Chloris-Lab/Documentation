# Architecture

A decoder-only transformer: RMSNorm, RoPE (rotary position embeddings), causal attention,
SwiGLU feed-forward, and an embedding matrix shared with the output head. Everything
lives in `Cfg` (`PRESETS` in
[`config.py`](https://github.com/Chloris-Lab/Petal/blob/main/src/petal/config.py)).

## Schéma

A Llama-style decoder-only transformer: one stack of `c.layers` identical pre-norm
blocks, with no bias anywhere and no dropout. `model.py` implements it,
`modeling_petal_llm.py` repeats the same math for Hugging Face. Read the diagram from
the bottom (input) to the top (output):

![Petal architecture: Llama-style decoder — Input → Embeddings → × N blocks (RMSNorm, causal multi-head self-attention with Q/K/V and RoPE, residual add, RMSNorm, SwiGLU feed-forward, residual add) → RMSNorm → Linear head tied to the embeddings → logits → Softmax (loss / sampling only)](assets/architecture.svg)

This is the Llama decoder layout (RMSNorm, RoPE, causal attention, SwiGLU, pre-norm
residuals). Compared with the generic Llama figure, this implementation differs on
four points: attention is plain multi-head (not GQA/MQA), the KV cache is only the
generation path (`forward_cached`, not a different attention), the output head is tied
to the embedding (`head.weight = emb.weight`, not a separate matrix), and the head
returns logits — the softmax is not a layer, it belongs to the cross-entropy during
training and to sampling during generation.

- **Embedding** — `nn.Embedding(vocab, dim)`; `head.weight` is the same tensor
  (`head.weight = emb.weight`), so the input embedding and the output projection are tied.
- **Attention** — `qkv = Linear(dim, 3 × dim, bias=False)` splits into `c.heads` heads of
  `dim / heads` dimensions. RoPE (base 10 000) is applied to `q` and `k` only, then
  `scaled_dot_product_attention` runs with a causal mask; `o = Linear(dim, dim, bias=False)`
  projects the concatenated heads back.
- **SwiGLU** — `w1`, `w3: dim → ffn`, `w2: ffn → dim`, all without bias:
  `w2(silu(w1(x)) * w3(x))`.
- **Pre-norm residuals** — `n1` and `n2` are `RMSNorm` applied to the block input;
  the attention and MLP outputs are added to the residual stream. The two `⊕ add` boxes
  above stand for these residual adds.
- **Head** — a final `RMSNorm`, then the tied linear head gives the logits. With
  `targets`, the loss is the mean cross-entropy over `logits.view(-1, vocab)`.
- **Generation** — `LLM.generate` samples from a growing sequence (temperature, top-k,
  optional repetition penalty, 4-gram blocking, stop strings) and `forward_cached`
  keeps a per-layer KV cache so each new token only runs the last position. Positions
  are capped at `c.ctx` (the RoPE table is built for `ctx` positions).
- **Initialisation** — normal(0, 0.02) on Linear and Embedding weights; the output
  projections (`attn.o`, `mlp.w2`) are scaled by `1 / sqrt(2 × layers)`.

Tensor shapes for the Petal 1 150M (`dim=768`, `layers=18`, `heads=12`, `ffn=2048`,
`vocab=32768`):

| Point in the graph          | Shape                       |
| --------------------------- | --------------------------- |
| `idx`                       | `(B, T)`                    |
| `x` after the embedding     | `(B, T, 768)`               |
| per-head `q`, `k`, `v`      | `(B, 12, T, 64)`            |
| `w1(x)` / `w3(x)`           | `(B, T, 2048)`              |
| logits                      | `(B, T, 32768)`             |
| parameters                  | 152,596,224 (127,430,400 without embeddings) |

## Pipeline

```
prep ──► pretrain ──► midtrain ──► sft ──► chat / export HF
 │          │             │          │          │
 │          │             │          │          ├─ export: config.json, model.safetensors,
 │          │             │          │          │          tokenizer.json, chat_template.jinja
 │          │             │          │          └─ chat: local generation through the same prompt
 │          │             │          └─ sft: supervised answers, prompt tokens masked
 │          │             └─ midtrain: 600-step format stage on the base (Petal 1 only)
 │          └─ pretrain: next-token prediction on FineWeb-Edu + Wikipedia
 └─ prep: BPE tokenizer, tokenized train.bin / val.bin, 13-gram decontamination

petal-eval: small_lm (zero-shot benchmarks) and chat (frozen held-out chat suite),
            run on a checkpoint directly, next to the training pipeline.
```

## Sizes

| Setting                   | 40M        | 70M        | 150M (Petal 1)   |
| ------------------------- | ---------- | ---------- | ----------- |
| Parameters                | 42,476,032 | 69,975,680 | 152,596,224 |
| `dim` (width)             | 512        | 640        | 768         |
| `layers` (depth)          | 8          | 12         | 18          |
| `heads` (attention heads) | 8          | 10         | 12          |
| `ffn` (feed-forward size) | 1408       | 1728       | 2048        |
| Vocabulary (BPE)          | 32,768     | 16,384     | 32,768      |
| Tokenizer lineage         | `32k`      | `16k`      | `digit32k`  |
| Context length            | 1024 tokens| 512 tokens | 2048 tokens |

The 150M Petal 1 runs on the `digit32k` lineage: same 32k-vocabulary BPE, but the
pre-tokenizer isolates every digit (one token per digit, like modern GPT/llama
tokenizers) so arithmetic never has to fight merged numbers. The `ctx` of the Petal 1 150M
preset is 2048 tokens. Older checkpoints keep their own stored configuration and stay
loadable: adding the `lineage` field or changing a preset never breaks them.

The 40M preset reuses the 1.0-era architecture (`dim=512`, 8 layers/heads, ffn 1408,
like the 34M base below) with a larger vocabulary: the only difference is the bigger
embedding, and it keeps the same 25,698,816 non-embedding parameters.

A single public interface exists for both the training code and the deployed model:

- `model(x)` returns `(logits, loss)`.
- `model.c` is the configuration (`model.c.ctx` is the context length).
- `petal.checkpoints.load_model(path, device)` returns `(model, cfg)`, and
  `load_tokenizer(path)` reads the `tok.json` next to the checkpoint.

The eval backend is built on exactly these entry points; see
[eval backend](eval/backend.md).

## Trained checkpoints

Trained checkpoints live in `models/`:

| Checkpoint                               | Steps | Tokens seen | Val loss |
| ---------------------------------------- | ----- | ----------- | -------- |
| `mini-llm-base-70M-22000steps.pt`        | 22000 | ~1.44B      | 3.030    |
| `mini-llm-base-150M-34332steps.pt`       | 34332 | ~4.50B      | 2.941    |
| `mini-llm-assistant-70M.pt` (epoch 2/3)  | 3800  | SFT         | 2.718    |
| `mini-llm-assistant-150M.pt` (epoch 2/2) | 3880  | SFT         | 2.780    |

The 150M Petal 1 recipe (`SIZE=150M` in `cloud/run.sh`: `STEPS=53375`, ctx 2048, ~7B tokens
on the `digit32k` lineage) is what produces the next model; the rows above list the
checkpoints of the earlier generations (the 34M model — the 1.0 of the family, the
40M its successor — has its own archive section below).

The 70M base was trained on the cloud (`cloud/run.sh`: `SIZE=70M`, `STEPS=22000`,
`PREP_MILLIONS=1500`, CUDA batch `32x4x512`, so `65536` tokens/step), and so was the
150M base (`SIZE=150M`, `STEPS=34332`, CUDA batch `64x4x512`, so `131072` tokens/step,
4.50B tokens over the 32k vocabulary). The 32k-lineage rows also predict
among 32k tokens instead of 16k: val losses are not comparable across tokenizers
either — compare lineages with bits per byte (see
[Training a 40M or 150M model](training.md#training-a-40m-or-150m-model)).

## Conversation format

The prompt format is defined once, in
[`prompt.py`](https://github.com/Chloris-Lab/Petal/blob/main/src/petal/prompt.py),
and shared by `sft` and `chat`. The format is **versioned per tokenizer lineage**:

| Lineage     | Format                                                       |
| ----------- | ------------------------------------------------------------ |
| legacy (`16k`, `32k`) | `User: <question>\nAssistant:`                     |
| Petal 1 (`digit32k`)       | `System: <system>\nUser: <question>\nAssistant:`   |

- Petal 1 models always train with a system prompt: ~90 % of examples carry the short
  default persona (`DEFAULT_SYSTEM_PROMPT`) prefixed with `Today is <date>.`, and on
  ~15 % of them one of three paraphrases of that persona (`SYSTEM_PARAPHRASES`)
  replaces the canonical text — same role, different wording, so the model follows
  the system line instead of memorising one string. The canonical wording stays
  dominant because it is what inference sends. A small share carries written variations
  ("Answer in one sentence.", "Answer with a numbered list.",
  "Answer with a markdown list of four items.", ...) with answers that
  match the instruction, and word-problem examples (GSM8K) carry a math system prompt.
  The default persona limits markdown to lists on purpose: one element trained hard is
  worth more than several learned halfway — no spontaneous headings or bold.
- Before SFT, a short **format stage** (`uv run midtrain`: 600 steps, 30 % replay of the
  pretraining text, prompt tokens masked) rehearses this markup on the base model, so
  SFT spends its budget on answers instead of on learning `System:`/`User:`/
  `Assistant:`. See [Training](training.md#format-stage).
- At inference, `chat` and the exported `chat_template.jinja` prepend the default
  system prompt plus today's date unless the caller supplies their own system message.
  The date is `YYYY-MM-DD` and is computed on **every call** (`current_date()` in
  `prompt.py`, `strftime_now('%Y-%m-%d')` in the template), so a long-running process
  never serves yesterday's date. Training shows the same line with dates spread over
  2024–2027: the model learns to copy the date it is given, not to remember one.
- Petal-CLI Petal 1 models get the same treatment in `python/petal_engine.py`; what you type
  in `petal-cli chat` matches what the model saw in training.
- Multi-turn: Petal 1 SFT includes conversations of up to four turns (every assistant
  answer is supervised), `chat` and Petal-CLI send the last four answered exchanges,
  and the `digit32k` lineage has room for it at ctx 2048. Legacy lineages keep the
  single-turn behaviour.

## Generation 1.0 (archive)

The first generation is separated from the current family: `34M` is the 1.0 of the
small-assistant family, `40M` its successor. Petal 1 starts with the 150M recipe.

| Checkpoint                        | Steps | Tokens seen | Val loss |
| --------------------------------- | ----- | ----------- | -------- |
| `mini-llm-base-34M-12000steps.pt` | 12000 | ~0.20B      | 3.618    |
| `mini-llm-assistant-34M.pt`       | 5598  | SFT         | 3.194    |

- The 34M base is a continued run (`--init` from 6000 steps), so its `val.bin`
  differs from earlier runs: base val losses are not directly comparable across data
  mixes (see [Training on more data](training.md#training-on-more-data)).
- The 1.0 preset is `dim=512, layers=8, heads=8, ffn=1408` over the 16k vocabulary at
  ctx 512, and the 40M keeps its non-embedding shape. The checkpoints still load and
  chat: old checkpoints carry their own stored configuration.

## See also

- [Checkpoints](checkpoints.md) — what each `.pt` file contains and how one is chosen.
- [Design notes](design-notes.md) — constraints to respect when changing the code.

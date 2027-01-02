# Architecture — Petal 1 150M

Decoder-only transformer, defined in `Cfg` / `PRESETS` (`src/petal/config.py`) and
implemented in `src/petal/model.py`. The block schema and tensor shapes are on the
[Petal architecture page](../../../Petal/architecture.md#schéma).

| Setting                | Value                                                     |
| ---------------------- | --------------------------------------------------------- |
| `dim` (width)          | 768                                                       |
| `layers` (depth)       | 18                                                        |
| `heads`                | 12 (head dimension 64)                                    |
| `ffn` (SwiGLU size)    | 2048                                                      |
| `vocab`                | 32,768                                                    |
| `ctx`                  | 2048 tokens                                               |
| Tokenizer lineage      | `digit32k`                                                |
| Parameters             | 152,596,224 total; 127,430,400 non-embedding              |
| Embedding              | tied with the output head (`head.weight = emb.weight`)    |
| Position encoding      | RoPE, base 10,000, on `q` and `k` of every layer          |
| Normalisation          | RMSNorm, `eps = 1e-5`, pre-norm on attention and MLP      |
| Biases / dropout       | none                                                      |
| Precision              | float32 weights and logits; bf16 autocast during training  |

## Tokenizer — `digit32k`

`models/digit32k/tok.json` is a 32,768-token BPE, same vocabulary size as the classic
32k, with a pre-tokenizer that isolates every digit: one token per digit, so numbers
are never merged into a single token and arithmetic is not split across merges. The
tokenizer hash pinned for the release is
`32d8c68e068683af042b9b3fb9de7df2a3e1ba2d4fde0d58b6eda59917aaca99`.
`tok.json` lives one folder above the checkpoints (`models/digit32k/`) and is read from
there when a checkpoint does not carry its own copy.

## Prompt format

Defined once in `src/petal/prompt.py`, shared by `midtrain`, `sft`, `chat` and
`petal-eval`:

```
System: Today is YYYY-MM-DD.

You are Petal, a small AI assistant. Answer briefly and directly. When a list helps,
write it as a short markdown list. You can do basic arithmetic.
User: <question>
Assistant: <answer>
```

- Single-turn and multi-turn: up to four answered exchanges, every assistant answer
  supervised, each assistant turn ending with `<eos>`.
- ~90% of SFT examples carry the default persona prefixed with `Today is <date>.`;
  ~15% of those use one of three paraphrases of the persona instead of the canonical
  text, so the model follows the system line rather than memorising one string.
- At inference, `chat` and the exported `chat_template.jinja` prepend the default system
  prompt plus today's date (`YYYY-MM-DD`, computed on every call) unless the caller
  supplies its own system message.
- Multi-turn inference keeps the last four answered exchanges.

Legacy models (Mini-LLM) instead use the single-turn `User: <question>\nAssistant:`
format with no `System:` line.

## Generation defaults

`chat.py` and the exported `generation_config.json` use temperature 0.7, top-k 40,
repetition penalty 1.15, 4-gram blocking, stop on `\nUser:` / `\nSystem:` or `<eos>`,
and at most 256 new tokens. Natively the repetition penalty only looks at the last 128
generated tokens; the Hugging Face export carries the same numbers but `generate()`
applies the penalty to the whole sequence (see [Export to Hugging Face](../../../Petal/export-hf.md)).

The frozen `chat` evaluation suite is deliberately different: raw greedy, no penalties,
128 new tokens, so it measures the model itself.

## Hugging Face format

`export` writes `model_type: petal_llm` with `trust_remote_code` files
(`configuration_petal_llm.py`, `modeling_petal_llm.py`), `model.safetensors`,
`tokenizer.json`, and — for the assistant only — `chat_template.jinja` and
`generation_config.json`. The base export ships neither template nor sampling defaults.

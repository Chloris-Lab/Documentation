# Architecture — Mini-LLM 34M

Decoder-only transformer (RMSNorm, RoPE, causal attention, SwiGLU, tied embedding);
the block schema is on the
[Petal architecture page](../../../../Petal/architecture.md#schéma).

| Setting             | Value                                               |
| ------------------- | --------------------------------------------------- |
| `dim`               | 512                                                 |
| `layers`            | 8                                                   |
| `heads`             | 8                                                   |
| `ffn`               | 1408                                                |
| `vocab`             | 16,384                                              |
| `ctx`               | 512 tokens                                          |
| Tokenizer lineage   | `16k` (`models/16k/tok.json`)                       |
| Parameters          | 34,087,424 total; 25,698,816 non-embedding          |
| Embedding           | tied with the output head                           |
| Position encoding   | RoPE on `q` and `k` of every layer                  |
| Normalisation       | RMSNorm, pre-norm                                   |
| Biases / dropout    | none                                                |

The non-embedding count is total parameters minus the tied embedding
(16,384 × 512 = 8,388,608).

## Tokenizer — 16k

`models/16k/tok.json`, 16,384-token BPE. Context is 512 tokens. Scores and losses are
not comparable with the 32k or `digit32k` models: use bits per byte.

## Prompt format

Legacy single-turn format:

```
User: <question>
Assistant: <answer>
```

No `System:` line, no default persona, no injected date, no multi-turn history. The
local assistant export ships a `chat_template.jinja` for this format; the base should
not have one.

## Hugging Face format

`model_type: mini_llm` with `configuration_mini_llm.py` / `modeling_mini_llm.py`
(`trust_remote_code`).

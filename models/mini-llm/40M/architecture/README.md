# Architecture — Mini-LLM 40M

Decoder-only transformer (RMSNorm, RoPE, causal attention, SwiGLU, tied embedding);
the block schema is on the
[Petal architecture page](../../../../Petal/architecture.md#schéma).

| Setting             | Value                                                |
| ------------------- | ---------------------------------------------------- |
| `dim`               | 512                                                  |
| `layers`            | 8                                                    |
| `heads`             | 8                                                    |
| `ffn`               | 1408                                                 |
| `vocab`             | 32,768                                               |
| `ctx`               | 1024 tokens                                          |
| Tokenizer lineage   | classic `32k` (`models/32k/tok.json`)                |
| Parameters          | 42,476,032 total; 25,698,816 non-embedding           |
| Embedding           | tied with the output head                            |
| Position encoding   | RoPE on `q` and `k` of every layer                   |
| Normalisation       | RMSNorm, pre-norm                                    |
| Biases / dropout    | none                                                 |

The 40M reuses the 34M's architecture (dim 512, 8 layers/heads, FFN 1408) and keeps
its 25,698,816 non-embedding parameters; the only difference is the larger embedding
(32,768 × 512 instead of 16,384 × 512). The context was raised from 512 to 1024 on
2026-10-22.

## Tokenizer — classic 32k

`models/32k/tok.json`, 32,768-token BPE, trained by `prep` (`--vocab 32768`, 300k
documents, same normalizer/pre-tokenizer/`<eos>` as 16k). It does not split digits.
Scores and losses are not comparable with the 16k or `digit32k` models: compare bits
per byte.

## Prompt format

Legacy single-turn format:

```
User: <question>
Assistant: <answer>
```

No `System:` line, no default persona, no injected date, no multi-turn history. The
assistant export ships a `chat_template.jinja` for this format; the base does not.

## Hugging Face format

`model_type: mini_llm` with `configuration_mini_llm.py` / `modeling_mini_llm.py`
(`trust_remote_code`). The base lives in its own repository
(`GautierP/MiniLLM-40M-base`) rather than under `base/` in the assistant repository.

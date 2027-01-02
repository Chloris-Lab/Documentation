# Architecture — Mini-LLM 150M

Same decoder-only transformer as every lab model (RMSNorm, RoPE, causal attention,
SwiGLU, tied embedding); the block schema is on the
[Petal architecture page](../../../../Petal/architecture.md#schéma).

| Setting             | Value                                                    |
| ------------------- | -------------------------------------------------------- |
| `dim`               | 768                                                      |
| `layers`            | 18                                                       |
| `heads`             | 12                                                       |
| `ffn`               | 2048                                                     |
| `vocab`             | 32,768                                                   |
| `ctx`               | 512 tokens                                               |
| Tokenizer lineage   | classic `32k` (`models/32k/tok.json`)                    |
| Parameters          | 152,596,224 total; 127,430,400 non-embedding             |
| Embedding           | tied with the output head                                |
| Position encoding   | RoPE on `q` and `k` of every layer                       |
| Normalisation       | RMSNorm, pre-norm                                        |
| Biases / dropout    | none                                                     |

## Tokenizer — classic 32k

`models/32k/tok.json` is the 32,768-token BPE trained by `prep` (`--vocab 32768`, 300k
documents, same normalizer/pre-tokenizer/`<eos>` as 16k). Unlike `digit32k`, it does not
split digits: numbers can be single tokens. Context is 512 tokens, not 2048.

## Prompt format

Legacy single-turn format, defined in `src/petal/prompt.py`:

```
User: <question>
Assistant: <answer>
```

No `System:` line, no default persona, no injected date, no multi-turn history. The
exported assistant ships a `chat_template.jinja` matching this format; the base export
ships no template.

## Hugging Face format

`export` writes `model_type: mini_llm` with `configuration_mini_llm.py` /
`modeling_mini_llm.py` for `trust_remote_code`. This is the legacy format; Petal 1
exports use `model_type: petal_llm`.

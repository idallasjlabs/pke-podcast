# Episode 5 Curriculum: Domain 4: Tokens & Context

## Learning Objectives
- Define each core term in this domain.
- Explain system-level tradeoffs each term influences.
- Apply these terms to production architecture choices.

## Domain Terms
1. **Token** — Atomic unit processed by the model.
2. **Tokenization** — Algorithm mapping text to model vocabulary pieces.
3. **Context Window** — Maximum token history available per request.
4. **Context Overflow** — Loss of earlier context when limits are exceeded.
5. **YaRN / RoPE** — Techniques that extend or stabilize long-context behavior.
6. **Needle In A Haystack** — Long-context benchmark for sparse fact retrieval.
7. **Sliding Window Attention** — Attention over recent chunks for linear scalability.
8. **Context Density** — Relevant signal per token in a prompt.

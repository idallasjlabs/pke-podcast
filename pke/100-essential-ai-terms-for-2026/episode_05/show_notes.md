# Show Notes — Episode 5: Domain 4: Tokens & Context

## Core Terms
- **Token:** Atomic unit processed by the model.
- **Tokenization:** Algorithm mapping text to model vocabulary pieces.
- **Context Window:** Maximum token history available per request.
- **Context Overflow:** Loss of earlier context when limits are exceeded.
- **YaRN / RoPE:** Techniques that extend or stabilize long-context behavior.
- **Needle In A Haystack:** Long-context benchmark for sparse fact retrieval.
- **Sliding Window Attention:** Attention over recent chunks for linear scalability.
- **Context Density:** Relevant signal per token in a prompt.

## Build Checklist
1. Define objective metrics tied to this domain.
2. Add evaluation gates before deployment.
3. Record cost, latency, and reliability changes for every iteration.

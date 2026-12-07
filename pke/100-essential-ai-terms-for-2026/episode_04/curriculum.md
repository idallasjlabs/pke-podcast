# Episode 4 Curriculum: Domain 3: Model Efficiency & Deployment

## Learning Objectives
- Define each core term in this domain.
- Explain system-level tradeoffs each term influences.
- Apply these terms to production architecture choices.

## Domain Terms
1. **Inference** — Runtime generation using trained weights.
2. **Quantization** — Reducing numeric precision to lower memory/compute costs.
3. **Distillation** — Training smaller student models from larger teacher outputs.
4. **Pruning** — Removing low-importance parameters or structures.
5. **FP16 / BF16 / INT8** — Numeric formats with different precision-performance tradeoffs.
6. **VRAM** — Video Random Access Memory capacity on graphics processors.
7. **Throughput** — Tokens generated per second under load.
8. **Latency** — Time to first token and full response completion.
9. **Speculative Decoding** — Draft-and-verify generation using small+large model pairing.
10. **KV Cache** — Stored key-value attention states for faster continuation.

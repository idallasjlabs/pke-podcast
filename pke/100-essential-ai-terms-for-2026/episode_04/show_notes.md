# Show Notes — Episode 4: Domain 3: Model Efficiency & Deployment

## Core Terms
- **Inference:** Runtime generation using trained weights.
- **Quantization:** Reducing numeric precision to lower memory/compute costs.
- **Distillation:** Training smaller student models from larger teacher outputs.
- **Pruning:** Removing low-importance parameters or structures.
- **FP16 / BF16 / INT8:** Numeric formats with different precision-performance tradeoffs.
- **VRAM:** Video Random Access Memory capacity on graphics processors.
- **Throughput:** Tokens generated per second under load.
- **Latency:** Time to first token and full response completion.
- **Speculative Decoding:** Draft-and-verify generation using small+large model pairing.
- **KV Cache:** Stored key-value attention states for faster continuation.

## Build Checklist
1. Define objective metrics tied to this domain.
2. Add evaluation gates before deployment.
3. Record cost, latency, and reliability changes for every iteration.

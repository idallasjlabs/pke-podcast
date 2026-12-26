# Show Notes — Episode 3: Domain 2: Training & Optimization

## Core Terms
- **Pre-training:** Large-scale unsupervised training on broad corpora.
- **Fine-tuning:** Task/domain adaptation with targeted datasets.
- **Instruction Tuning:** Supervised tuning for instruction-following behavior.
- **RLHF:** Reinforcement Learning from Human Feedback for preference alignment.
- **DPO:** Direct Preference Optimization without full reinforcement loops.
- **Gradient Descent:** Iterative loss minimization via gradient updates.
- **Learning Rate:** Step size controlling parameter update magnitude.
- **Epoch:** One full pass over training data.
- **Batch Size:** Samples processed per optimizer step.
- **Overfitting:** Memorization that harms out-of-sample performance.
- **Underfitting:** Insufficient model capacity or training to learn patterns.
- **Catastrophic Forgetting:** Loss of prior skills during new-task adaptation.
- **LoRA:** Low-Rank Adaptation updates compact adapter matrices.
- **QLoRA:** Quantized LoRA enabling memory-efficient fine-tuning.
- **Scaling Laws:** Empirical relations linking compute/data/model size to quality.

## Build Checklist
1. Define objective metrics tied to this domain.
2. Add evaluation gates before deployment.
3. Record cost, latency, and reliability changes for every iteration.

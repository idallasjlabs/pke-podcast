# Episode 3: Domain 2: Training & Optimization



[HOST]: I'm George, and today we're continuing our PKE 2026 AI terms deep dive with one full episode dedicated to a single domain. [pauses] Matilda, let's make this practical for builders.

[EXPERT]: Perfect. We'll define each term, then connect it to production decisions on performance, reliability, safety, and cost.

[HOST]: Let's rapid-fire through the terms first, then we'll discuss architecture implications.

[EXPERT]: **Pre-training** — Large-scale unsupervised training on broad corpora.

[EXPERT]: **Fine-tuning** — Task/domain adaptation with targeted datasets.

[EXPERT]: **Instruction Tuning** — Supervised tuning for instruction-following behavior.

[EXPERT]: **RLHF** — Reinforcement Learning from Human Feedback for preference alignment.

[EXPERT]: **DPO** — Direct Preference Optimization without full reinforcement loops.

[EXPERT]: **Gradient Descent** — Iterative loss minimization via gradient updates.

[EXPERT]: **Learning Rate** — Step size controlling parameter update magnitude.

[EXPERT]: **Epoch** — One full pass over training data.

[EXPERT]: **Batch Size** — Samples processed per optimizer step.

[EXPERT]: **Overfitting** — Memorization that harms out-of-sample performance.

[EXPERT]: **Underfitting** — Insufficient model capacity or training to learn patterns.

[EXPERT]: **Catastrophic Forgetting** — Loss of prior skills during new-task adaptation.

[EXPERT]: **LoRA** — Low-Rank Adaptation updates compact adapter matrices.

[EXPERT]: **QLoRA** — Quantized LoRA enabling memory-efficient fine-tuning.

[EXPERT]: **Scaling Laws** — Empirical relations linking compute/data/model size to quality.

[HOST]: Great. Now give us implementation guidance. If someone is building now, what should they prioritize?

[EXPERT]: First, define service-level objectives early: latency, throughput, quality, and safety. Second, instrument your pipeline so every term we discussed maps to a measurable metric. Third, avoid isolated optimization—model, retrieval, runtime, and policy controls must be tuned as one system.

[HOST]: What are the common failure modes in this domain?

[EXPERT]: Teams usually fail by optimizing one layer and ignoring dependencies. That creates brittle systems: fast but wrong, powerful but unsafe, or accurate but too expensive. The fix is disciplined evaluation loops with regression suites and operational guardrails.

[HOST]: Close us out with three actions listeners can take today.

[EXPERT]: Action one: map your current stack against these terms and mark unknowns. Action two: pick one term and run a measurable experiment this week. Action three: document findings in your internal playbook so improvements become organizational knowledge, not one-off wins.

[HOST]: I'm George, this is the PKE feed, and that was our dedicated domain episode. See you in the next one.

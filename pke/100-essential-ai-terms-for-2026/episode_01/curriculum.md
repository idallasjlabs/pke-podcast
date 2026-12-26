# Episode 1 Curriculum: Kickoff — The 100-Term AI Stack for 2026

## Episode Metadata
- **Series:** 100 Essential AI Terms for 2026, Categorized by Domain
- **Episode:** 1 of 1 (Kickoff Masterclass)
- **Target Audience:** Engineers, architects, and technical leaders building AI-enabled systems
- **Target Runtime:** 25-35 minutes

## Core Thesis
To reach expert-level fluency in 2026, you need a layered mental model from compute and model internals up through retrieval, tools, agents, safety, and market-level deployment realities.

## Learning Objectives (Bloom's Taxonomy)
1. **Remember:** Define all 100 terms and place each in the correct domain.
2. **Understand:** Explain causal links between architecture terms (e.g., attention, embeddings, context windows) and runtime behavior.
3. **Apply:** Choose optimization techniques (quantization, distillation, KV cache, speculative decoding) based on latency/throughput/cost constraints.
4. **Analyze:** Compare agent patterns (ReAct, plan-and-execute, orchestrator-worker, autonomous loops) and identify failure modes.
5. **Evaluate:** Critique AI systems using alignment, guardrails, benchmark coverage, and red-team readiness.
6. **Create:** Build a personal 30-day study roadmap that advances from foundations to production-safe agent orchestration.

## 5-Part Episode Arc
1. **Hook:** Why memorizing terms is insufficient without system-level causal understanding.
2. **Foundation Layer:** Terms 1-30 (architecture + training optimization).
3. **Runtime Layer:** Terms 31-60 (inference, tokens/context, advanced LLM controls).
4. **Agent + Safety Layer:** Terms 61-80 (orchestration, trust boundaries, evaluation).
5. **Frontier Layer:** Terms 81-100 (multimodal systems, compute economics, ecosystem trends).

## Must-Cover Technical Threads
- Transformer execution path: tokenization → embeddings → attention blocks → logits → decoding
- Training adaptation ladder: pre-training → instruction tuning → Reinforcement Learning from Human Feedback (RLHF) / Direct Preference Optimization (DPO) → Low-Rank Adaptation (LoRA) / Quantized Low-Rank Adaptation (QLoRA)
- Production optimization ladder: precision formats + memory controls + cache strategy + speculative decoding
- RAG architecture: retrieval quality, grounding controls, hallucination mitigation
- Agent runtime: tool contract schemas, memory tiers, orchestration policies, loop termination safeguards
- Safety/evaluation stack: prompt injection defense, benchmark limits, red-team process, explainability boundaries

## Key Concepts for This Episode
- **Transformer:** The architectural substrate that made long-range sequence modeling practical.
- **Self-attention:** Dynamic token-token relevance weighting, the engine of contextual reasoning.
- **Embeddings:** Vectorized semantic representation enabling similarity operations and retrieval.
- **Context Window:** Finite token memory budget that constrains planning and generation.
- **Retrieval-Augmented Generation (RAG):** External knowledge attachment pattern to improve factuality.
- **Model Context Protocol (MCP):** Tool/data interop standard for agent toolchains.
- **Guardrails:** Runtime safety controls that constrain unsafe instructions and actions.
- **Multimodal:** Unified modeling across text, image, audio, and video modalities.
- **Compute (FLOPs):** Core scaling currency behind training frontier systems.

## Output Requirements
- Two-speaker technical dialogue with `[HOST]:` and `[EXPERT]:` tags.
- Include category-by-category walkthrough across all 100 terms.
- Keep explanations implementation-oriented, not purely conceptual.
- End with a practical study path kickoff.

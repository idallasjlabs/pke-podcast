# Show Notes — Ep 1/1: Kickoff — The 100-Term AI Stack for 2026

## Executive Summary
This kickoff episode maps 100 essential AI terms into 9 engineering domains, from Transformer internals and training dynamics to agent orchestration, safety controls, multimodal systems, and ecosystem strategy. The focus is implementation fluency: what each term means, where it appears in production, and which system tradeoffs it controls.

## Domain Walkthrough

### 1) Foundations & Architecture (1–15)
Transformer, Self-Attention, Multi-Head Attention, Parameters, Weights & Biases, Layers, Encoder, Decoder, Feed-Forward Network, Activation Function, Backpropagation, Residual Connections, Latent Space, Embeddings, Positional Encoding.

### 2) Training & Optimization (16–30)
Pre-training, Fine-tuning, Instruction Tuning, RLHF, DPO, Gradient Descent, Learning Rate, Epoch, Batch Size, Overfitting, Underfitting, Catastrophic Forgetting, LoRA, QLoRA, Scaling Laws.

### 3) Model Efficiency & Deployment (31–40)
Inference, Quantization, Distillation, Pruning, FP16/BF16/INT8, VRAM, Throughput, Latency, Speculative Decoding, KV Cache.

### 4) Tokens & Context (41–48)
Token, Tokenization, Context Window, Context Overflow, YaRN/RoPE, Needle In A Haystack (NIAH), Sliding Window Attention, Context Density.

### 5) Advanced LLM Concepts (49–60)
Frontier Model, Mixture of Experts (MoE), Retrieval-Augmented Generation (RAG), Vector Database, Semantic Search, Hallucination, Grounding, Temperature, Top-P, Top-K, System Prompt, Chain-of-Thought.

### 6) Agents & Orchestration (61–70)
Agentic AI, Model Context Protocol (MCP), Tool Use/Function Calling, ReAct, Multi-Agent Systems, Agent Scaffolding, Plan-and-Execute, Orchestrator, Long-term Memory, Autonomous Loops.

### 7) Safety, Ethics & Evaluation (71–80)
Alignment, Constitutional AI, Guardrails, Red Teaming, Prompt Injection, Bias, Perplexity, MMLU/GSM8K/HumanEval, Elo Rating (LMSYS), Explainability (XAI).

### 8) Multi-modal & Emerging Tech (81–90)
Multimodal, Diffusion Model, Latent Diffusion, Vision-Language Model (VLM), Text-to-Speech (TTS), Speech-to-Text (STT), World Model, Neural Radiance Fields (NeRF), Sora/Veo, Compute (FLOPs).

### 9) Industry & Trends (91–100)
Artificial General Intelligence (AGI), Artificial Superintelligence (ASI), AI Slop, Stochastic Parrot, GPU Cluster, Closed-Source/Proprietary, Open-Weights, Edge AI, Scaling Law Denier, The Year of the Agent.

## Practical Architecture Checklist
1. Confirm tokenizer/model compatibility and context budget limits.
2. Select adaptation strategy (prompting vs LoRA/QLoRA vs full fine-tune).
3. Define inference SLOs (service-level objectives): latency, throughput, cost.
4. Add grounding path (RAG + citations) before autonomous actions.
5. Enforce tool permission boundaries and prompt-injection controls.
6. Track benchmark + task metrics with red-team replay set.

## References
- Attention Is All You Need: https://arxiv.org/abs/1706.03762
- LoRA: https://arxiv.org/abs/2106.09685
- QLoRA: https://arxiv.org/abs/2305.14314
- ReAct: https://arxiv.org/abs/2210.03629
- Model Context Protocol: https://modelcontextprotocol.io/
- LMSYS Chatbot Arena: https://lmarena.ai/

## Next Step
If you want, the next production step is a 4-week “study path mini-series” where each week maps to one domain cluster with implementation labs and benchmark checkpoints.

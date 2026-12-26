# Episode 1: Kickoff — The 100-Term AI Stack for 2026

[HOST]: I’m George, and welcome to the PKE feed. Today we’re launching a deep technical conversational masterclass: **100 essential Artificial Intelligence terms for 2026, categorized by domain**. If you want expert status, you need layered understanding—from hardware and optimization math to agent orchestration and safety.

[EXPERT]: I’m Matilda. Think of this as a systems map, not a vocabulary quiz. We’ll cover all 100 terms, but we’ll tie each term to engineering decisions: latency, cost, reliability, and risk.

[HOST]: Let’s start with Domain 1, **Foundations and Architecture**—terms 1 to 15.

[EXPERT]: The core is the **Transformer**, powered by **Self-Attention** and **Multi-Head Attention**. These attention heads operate across token relationships in parallel, letting the model capture syntax, semantics, and long-range references at once. The model’s learned capacity lives in **Parameters**, implemented as **Weights and Biases**, arranged through stacked **Layers (Hidden Layers)**.

[HOST]: And we still need clear mental separation of **Encoder** and **Decoder**, even though many large language models are decoder-only in deployment.

[EXPERT]: Exactly. Encoders build representations; decoders generate autoregressive outputs. Inside each block, a **Feed-Forward Network** and an **Activation Function** like ReLU or Softmax transform and normalize signals. Training updates happen through **Backpropagation**, and **Residual Connections** keep gradient flow stable as depth increases. Meaning emerges in **Latent Space**, expressed via **Embeddings**, and sequence order is preserved through **Positional Encoding**.

[HOST]: Domain 2, **Training and Optimization**, terms 16 to 30.

[EXPERT]: The lifecycle begins with **Pre-training** on broad corpora, then **Fine-tuning** for domain-specific behavior, then **Instruction Tuning** for command-following. Alignment often uses **Reinforcement Learning from Human Feedback (RLHF)** or **Direct Preference Optimization (DPO)**.

[HOST]: Optimization math anchors this: **Gradient Descent**, tuned by **Learning Rate**, iterated over each **Epoch**, with updates on each **Batch Size**.

[EXPERT]: Right, and you watch pathologies: **Overfitting**, **Underfitting**, and **Catastrophic Forgetting**. Efficient adaptation methods include **Low-Rank Adaptation (LoRA)** and **Quantized Low-Rank Adaptation (QLoRA)**. And at macro scale, **Scaling Laws** predict capability gains as compute, data, and model size rise—up to bottlenecks in data quality, architecture, and training stability.

[HOST]: Domain 3 is **Model Efficiency and Deployment**, terms 31 to 40.

[EXPERT]: Production starts at **Inference**. We shrink memory with **Quantization**, compress knowledge via **Distillation**, and remove weak structure through **Pruning**. Numeric formats—**FP16**, **BF16**, **INT8**—directly impact performance and numerical robustness.

[HOST]: Hardware-side that translates to **Video RAM (VRAM)** constraints.

[EXPERT]: Exactly. Runtime service quality tracks **Throughput (tokens per second)** and **Latency** to first token. Advanced decoding systems add **Speculative Decoding**, where a small draft model proposes tokens and a larger model verifies. For long interactions, **Key-Value (KV) Cache** prevents recomputing prior attention states.

[HOST]: Domain 4: **Tokens and Context**, terms 41 to 48.

[EXPERT]: A **Token** is the processing atom; **Tokenization** methods like Byte-Pair Encoding (BPE) and WordPiece segment input. The **Context Window** is finite, so long sessions can hit **Context Overflow**. Extension methods like **YaRN** and **RoPE** variants improve long-context behavior.

[HOST]: And testing long-context claims requires hard probes.

[EXPERT]: Exactly—**Needle In A Haystack (NIAH)** evaluates retrieval of tiny facts buried in huge prompts. **Sliding Window Attention** trades global awareness for efficiency by focusing on recent spans. And **Context Density** matters: high-signal prompts beat bloated prompts every time.

[HOST]: Domain 5, **Advanced LLM Concepts**, terms 49 to 60.

[EXPERT]: A **Frontier Model** sits at top capability boundaries. Some systems use **Mixture of Experts (MoE)** to activate only relevant sub-networks. To reduce factual drift, we rely on **Retrieval-Augmented Generation (RAG)** backed by a **Vector Database** and **Semantic Search**.

[HOST]: That addresses **Hallucination**, especially when we enforce **Grounding** to cited sources.

[EXPERT]: Exactly. Output control parameters include **Temperature**, **Top-P (Nucleus Sampling)**, and **Top-K**. System behavior starts with the **System Prompt**. Reasoning prompts may ask for **Chain-of-Thought (CoT)**, but in production you often keep reasoning latent and evaluate outputs directly for correctness and safety.

[HOST]: Domain 6 is where execution meets autonomy: **Agents and Orchestration**, terms 61 to 70.

[EXPERT]: **Agentic AI** means goal-directed systems, not single-turn chat. A key interoperability standard is **Model Context Protocol (MCP)**, which supports standardized **Tool Use / Function Calling**. Planning frameworks include **ReAct** and **Plan-and-Execute**.

[HOST]: And coordination patterns scale from one loop to many roles.

[EXPERT]: Correct. **Multi-Agent Systems** split responsibilities across workers. **Agent Scaffolding** is the external runtime code managing memory, tools, retries, and policy. A central **Orchestrator** assigns subtasks. **Long-term Memory** stores durable context beyond current window limits. **Autonomous Loops** run until success or policy stop conditions are triggered.

[HOST]: Domain 7, **Safety, Ethics, and Evaluation**, terms 71 to 80.

[EXPERT]: **Alignment** is the umbrella objective: model behavior should match user and societal constraints. **Constitutional AI** encodes normative principles. Runtime **Guardrails** enforce limits in real time. **Red Teaming** stress-tests failure modes.

[HOST]: Security-specific threat: **Prompt Injection**.

[EXPERT]: Yes, plus structural bias. **Algorithmic Bias** audits identify unfair performance patterns. On model quality we use metrics like **Perplexity** and benchmark suites such as **MMLU**, **GSM8K**, and **HumanEval**. Leaderboards may use **Elo Rating** from blind preference votes, but this is only one signal. Finally, **Explainability (XAI)** remains limited for deep generative systems; interpretability tools are improving but not complete.

[HOST]: Domain 8: **Multimodal and Emerging Tech**, terms 81 to 90.

[EXPERT]: **Multimodal** models unify text, images, audio, and video. Image generation relies on **Diffusion Models**, often in compressed form through **Latent Diffusion**. **Vision-Language Models (VLMs)** combine visual encoders with language decoders.

[HOST]: Voice stack includes **Text-to-Speech (TTS)** and **Speech-to-Text (STT)**.

[EXPERT]: Correct. Frontier simulation work explores **World Models**. For 3D reconstruction, **Neural Radiance Fields (NeRF)** synthesize scenes from multi-view images. Video generators like **Sora** and **Veo** push temporal consistency and motion realism. Underneath all of it sits compute demand measured in **Floating Point Operations (FLOPs)**.

[HOST]: Domain 9, the industry “vibe” layer, terms 91 to 100.

[EXPERT]: Strategic discourse includes **Artificial General Intelligence (AGI)** and **Artificial Superintelligence (ASI)**. On content quality, teams now confront **AI Slop**. Critics use the term **Stochastic Parrot** to challenge claims of genuine understanding.

[HOST]: Infrastructure economics are anchored in **GPU Clusters**.

[EXPERT]: Right, and deployment choices split into **Closed-Source / Proprietary** versus **Open-Weights** ecosystems. Efficiency trends push **Edge AI** onto device hardware. Debate persists with the **Scaling Law Denier** position, which argues Transformers alone are insufficient. And culturally, 2025/2026 is widely described as **The Year of the Agent**.

[HOST]: Let’s tie it together. If I’m building an enterprise-grade AI stack, what’s the minimum layered checklist?

[EXPERT]: Five layers: 
1) model and tokenizer foundations, 
2) adaptation and optimization pipeline, 
3) retrieval and grounding controls, 
4) agent runtime with tool and memory governance, 
5) safety and evaluation with red-team feedback loops.

[HOST]: And where do teams fail most often?

[EXPERT]: Three places. First, they optimize prompts but ignore data and evaluation. Second, they build tool-calling agents without permission boundaries. Third, they track demo quality but not production observability: cost per task, completion rate, failure taxonomy, and rollback policies.

[HOST]: Before we close, give listeners the kickoff study path.

[EXPERT]: Week 1: Foundations and training (terms 1–30). Week 2: inference/runtime and context engineering (31–60). Week 3: agents and safety (61–80). Week 4: multimodal plus market strategy (81–100). For each term, add one concrete artifact: code snippet, system diagram, or benchmark result.

[HOST]: Perfect. Three action items:
1. Build your own 100-term glossary with one production example per term.
2. Map your current architecture against the 9 domains and identify blind spots.
3. Create your 30-day study board and schedule one implementation experiment per week.

[EXPERT]: Once you can explain these terms causally—not just define them—you move from consumer to builder.

[HOST]: I’m George, this is the PKE feed, and this was our kickoff episode: **100 Essential AI Terms for 2026, Categorized by Domain**. Next step: if you want, we can generate the expanded multi-episode study path and turn each domain into its own deep-dive sequence. See you next episode.

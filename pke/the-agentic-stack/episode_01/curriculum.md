# Episode 1 Curriculum: "What Is an LLM, Really?"

## Prerequisites
- Basic programming experience (any language)
- Familiarity with APIs and HTTP requests
- Understanding of software architecture concepts (client-server, APIs, databases)
- No machine learning or AI background required

## Learning Objectives

### Remember (Knowledge)
- **Define** what a token is in LLM context and recall the ~4 characters per token ratio
- **List** the major LLM families (GPT, Claude, Llama, Gemini, Mistral) and their key characteristics
- **Identify** the difference between open weights and closed models

### Understand (Comprehension)
- **Explain** how LLMs predict the next token using statistical patterns from training data
- **Describe** the transformer architecture using the "spotlight in a room" attention analogy
- **Summarize** why larger models exhibit emergent capabilities that smaller models lack

### Apply (Application)
- **Calculate** token usage for API cost estimation using the 4 characters per token rule
- **Configure** a simple API call to an LLM service with proper context window management
- **Implement** basic prompt engineering techniques based on understanding of token prediction

### Analyze (Analysis)
- **Compare** different model families using the Build-vs-Buy framework for specific use cases
- **Evaluate** when to choose smaller vs larger models based on task requirements and cost constraints
- **Examine** how context window size affects application architecture decisions

## Episode Arc (20-25 minutes)

### 1. Hook (3-4 minutes)
**"The $100 Million Autocomplete"**
- Open with a live demo: "I'm going to show you a $100 million autocomplete system"
- Feed GPT-4 the beginning of a complex code function and watch it complete it perfectly
- Reveal the paradox: "This 'autocomplete' can write poetry, debug code, and reason about complex problems. How?"
- Set up the central question: What's really happening under the hood?

### 2. Foundation Layer (5-6 minutes)
**"Tokens: The Currency of LLMs"**
- Concrete example: Break down "Hello, world!" into tokens
- Show tokenization in action using OpenAI's tokenizer tool
- Explain the 4 characters ≈ 1 token rule with cost implications
- Connect to the stack metaphor: "Tokens are the foundation layer everything else builds on"

**Code Example:**
```python
# Rough token estimation
text = "Hello, world! How are you today?"
estimated_tokens = len(text) / 4  # ≈ 7 tokens
cost_estimate = estimated_tokens * 0.00003  # GPT-4 pricing
```

### 3. Deep Dive (8-9 minutes)
**"The Transformer: A Spotlight in a Dark Room"**
- Attention mechanism analogy: Imagine a spotlight that can illuminate different parts of a room simultaneously
- Each word/token gets to "look at" and be influenced by every other word in the context
- Parameters as "learned associations" — 70B means 70 billion learned connections
- Scale and emergence: Why GPT-3 (175B) could suddenly do things GPT-2 (1.5B) couldn't

**Architecture Visualization:**
```
Input: "The cat sat on the"
↓
Tokenization: ["The", "cat", "sat", "on", "the"]
↓
Self-Attention: Each token "attends" to all others
↓
Prediction: "mat" (highest probability next token)
```

**"Context Windows: The LLM's Working Memory"**
- 4K vs 128K vs 1M tokens — what this means in practice
- Real example: Entire codebase analysis vs single function debugging
- Memory vs cost trade-offs

### 4. Application Layer (4-5 minutes)
**"Inference vs Training: Running vs Building"**
- Training: Teaching the model patterns ($100M+, months of compute)
- Inference: Using the trained model (cents per request, milliseconds)
- Why this matters for practitioners: You're almost always doing inference

**Build vs Buy Decision Framework:**
```
Closed Models (GPT-4, Claude):
✓ State-of-the-art performance
✓ No infrastructure overhead
✗ Ongoing API costs
✗ Data privacy concerns

Open Weights (Llama, Mistral):
✓ Full control and privacy
✓ No per-token costs after setup
✗ Infrastructure complexity
✗ Performance may lag frontier models
```

### 5. Synthesis (2-3 minutes)
**"The Stack Foundation"**
- Recap: LLMs are sophisticated next-token predictors with emergent capabilities
- Preview next episodes: "Now that we understand what LLMs are, we'll explore how to make them useful"
- Key insight: Understanding token prediction helps you prompt better, estimate costs, and choose the right model

## Key Concepts

- **Token**: The basic unit of text processing in LLMs; roughly 4 characters or 0.75 words
- **Transformer**: The neural network architecture that enables LLMs to process and relate all parts of input text simultaneously
- **Parameters**: Learned weights in the model; more parameters generally mean more capability (7B to 1.8T range)
- **Context Window**: The maximum amount of text an LLM can consider at once (4K to 1M+ tokens)
- **Attention Mechanism**: How transformers allow each token to "look at" and be influenced by other tokens in the input
- **Inference**: Running a trained model to generate predictions (vs training, which creates the model)
- **Emergent Capabilities**: Complex behaviors that appear in large models but not smaller ones, despite similar architecture
- **Open Weights**: Models where the parameters are publicly available for download and self-hosting

## Free Reference Resources

1. **[OpenAI Tokenizer Tool](https://platform.openai.com/tokenizer)** — Interactive tool to see how text gets broken into tokens
2. **[Hugging Face Transformers Documentation](https://huggingface.co/docs/transformers/index)** — Comprehensive guide to transformer models and implementations
3. **[Attention Is All You Need Paper (Simplified)](https://jalammar.github.io/illustrated-transformer/)** — Jay Alammar's visual explanation of the transformer architecture
4. **[LLaMA Model Cards](https://huggingface.co/meta-llama)** — Technical specifications and performance benchmarks for open-weight models
5. **[Anthropic's Model Documentation](https://docs.anthropic.com/claude/docs/models-overview)** — Official specs for Claude model family

## Assessment Checkpoints

**Mid-Episode Check (After Foundation Layer):**
"Can you estimate how many tokens are in this function signature and what it might cost to process?"

**End-of-Episode Check:**
"Given a choice between GPT-4 and Llama 70B for a code review tool, what factors would influence your decision?"

## Connection to Future Episodes

This foundation layer enables understanding of:
- **Episode 2**: How prompt engineering leverages token prediction patterns
- **Episode 3**: Why retrieval-augmented generation (RAG) extends context windows
- **Episode 4**: How agents chain multiple LLM calls together
- **Episode 5**: Infrastructure considerations for hosting vs API usage

The token prediction model and context window concepts introduced here are the bedrock for every subsequent layer in the agentic stack.
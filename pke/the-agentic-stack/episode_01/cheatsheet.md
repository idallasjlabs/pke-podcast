# LLM Basics Cheat Sheet

## Key Concepts

- **Token**: Basic unit in LLMs; ~4 characters or 0.75 words.
- **Transformer**: Architecture enabling simultaneous text processing.
- **Parameters**: Model's learned weights; more parameters = more capability.
- **Context Window**: Max text LLM can process at once (4K to 1M+ tokens).
- **Attention Mechanism**: Allows tokens to influence each other in input.

## Practical Tips

- **Token Estimation**: Characters/4 ≈ Tokens; crucial for API cost.
- **Build vs Buy**:
  - **Closed Models**: API access, high performance, ongoing costs.
  - **Open Weights**: Self-hosting, no token costs, infrastructure needed.
- **Context Window**: Larger windows = more info, higher cost.

## Commands

- **Token Estimation**:
  ```python
  text = "Hello, world! How are you today?"
  estimated_tokens = len(text) / 4  # ≈ 7 tokens
  ```
- **Cost Calculation**:
  ```python
  cost_estimate = estimated_tokens * 0.00003  # GPT-4 pricing
  ```

## What to Remember

LLMs predict the next token using learned patterns, with their effectiveness and cost influenced by tokenization, model size, and context window management.

## Resources

- [OpenAI Tokenizer Tool](https://platform.openai.com/tokenizer)
- [Hugging Face Transformers Documentation](https://huggingface.co/docs/transformers/index)
- [Attention Is All You Need Paper (Simplified)](https://jalammar.github.io/illustrated-transformer/)
- [LLaMA Model Cards](https://huggingface.co/meta-llama)
- [Anthropic's Model Documentation](https://docs.anthropic.com/claude/docs/models-overview)
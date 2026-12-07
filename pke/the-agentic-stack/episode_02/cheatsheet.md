# Prompt Engineering and In-Context Learning Cheat Sheet

## Core Components of Effective Prompts
- **Role**: Define the AI's persona (e.g., "You are a senior software engineer...")
- **Task**: Specify the task (e.g., "Extract action items from meeting notes...")
- **Context**: Provide relevant background (e.g., "The meeting was about sprint planning...")
- **Constraints**: Set limits (e.g., "Return exactly 3-5 items, each under 20 words...")
- **Format**: Define output structure (e.g., "Output as JSON array with 'task' and 'owner' fields...")

## Prompting Techniques
- **Zero-shot**: Task without examples; relies on LLM's training.
- **Few-shot**: Include 3-5 examples to establish a pattern.
- **Chain-of-Thought**: Use step-by-step reasoning for complex tasks.

## System vs User Prompts
- **System Prompt**: Sets AI's role and behavior for the conversation.
- **User Prompt**: Specific tasks within the conversation.

## Structured Output
- Ensure responses follow specific formats (e.g., JSON, YAML).
- Use few-shot examples to demonstrate desired output format.

## Token Economics
- **Zero-shot**: Lower token cost, less context.
- **Few-shot**: Higher token cost, better pattern establishment.
- **Chain-of-Thought**: More tokens for complex reasoning.

## Temperature Parameter
- **0.0**: Deterministic, consistent output.
- **1.0**: Creative, varied output.

## When to Move Beyond Prompting
- When structured prompts and examples fail to yield reliable results.
- When needing new facts or specific writing styles not in training data.

## Resources
- [OpenAI Prompt Engineering Guide](https://platform.openai.com/docs/guides/prompt-engineering)
- [Anthropic's Prompt Engineering Interactive Tutorial](https://docs.anthropic.com/claude/docs/prompt-engineering)
- [Google's Prompt Design Strategies](https://ai.google.dev/docs/prompt_best_practices)

Pin this cheat sheet to your desk for quick reference while crafting and optimizing prompts!
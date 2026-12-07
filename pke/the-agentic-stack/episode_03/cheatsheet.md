# Tool Use, Function Calling, and the Action Layer

## Key Concepts

- **Function Calling**: LLMs generate JSON to invoke APIs.
- **Tool-Use Loop**: Generation → Execution → Feedback → Response.
- **JSON Schema**: Defines tool parameters and structure.
- **Parallel Tool Calls**: Reduce latency by executing simultaneously.
- **MCP**: Standardizes tool connectivity across providers.

## Commands & Patterns

- **Tool Definition Example**:
  ```json
  {
    "name": "get_weather",
    "description": "Get current weather for a specific location",
    "parameters": {
      "type": "object",
      "properties": {
        "location": {
          "type": "string",
          "description": "City name or address"
        }
      },
      "required": ["location"]
    }
  }
  ```

- **Error Handling Pattern**:
  ```python
  def execute_tool_with_retry(tool_call, max_retries=3):
      for attempt in range(max_retries):
          try:
              return tool_registry[tool_call.name](**tool_call.args)
          except TemporaryError:
              if attempt == max_retries - 1:
                  return {"error": "Tool temporarily unavailable"}
              time.sleep(2 ** attempt)
  ```

## Security Tips

- **Prevent Tool Call Injection**: Validate parameters and use permission boundaries.
- **Sandboxing**: Isolate tool execution from core systems.
- **Rate Limiting**: Control API call frequency to manage costs.

## What to Remember

The action layer enables LLMs to perform real-world tasks by generating structured JSON for API calls, transforming them from chatbots into digital assistants.

## Resources

- [OpenAI Function Calling Documentation](https://platform.openai.com/docs/guides/function-calling)
- [Anthropic Tool Use Guide](https://docs.anthropic.com/en/docs/tool-use)
- [Model Context Protocol Specification](https://modelcontextprotocol.io/)
- [JSON Schema Documentation](https://json-schema.org/learn/getting-started-step-by-step)
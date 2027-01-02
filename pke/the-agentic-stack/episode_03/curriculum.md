# Episode 3 Curriculum: "Tool Use, Function Calling, and the Action Layer"

## Prerequisites
- Completion of Episodes 1-2: Understanding LLM fundamentals and prompt engineering
- Familiarity with JSON Schema and API design patterns
- Basic understanding of HTTP requests/responses and error handling
- Experience with CLI tools and configuration files
- Understanding of client-server architectures

## Learning Objectives

### Remember (Knowledge)
- **Define** function calling as the mechanism for LLMs to invoke external tools via structured JSON
- **List** the four components of the tool-use loop: generation, execution, feedback, response
- **Identify** the required fields in function calling schema: name, description, parameters
- **Recall** that Model Context Protocol (MCP) standardizes tool connectivity across providers

### Understand (Comprehension)
- **Explain** how tool use transforms LLMs from "text in, text out" to "thought in, action out"
- **Describe** why parallel tool calls reduce latency compared to sequential execution
- **Summarize** the security implications of giving LLMs access to external systems
- **Paraphrase** how tool descriptions act as "API documentation" for the LLM

### Apply (Application)
- **Implement** a basic weather tool with proper JSON Schema definition
- **Configure** error handling patterns for failed tool executions
- **Execute** multi-tool queries that require coordination between different APIs
- **Use** MCP client libraries to connect tools to LLM applications

### Analyze (Analysis)
- **Compare** function calling implementations across OpenAI, Anthropic, and Google
- **Examine** the trade-offs between tool granularity (many small tools vs few large tools)
- **Differentiate** between forced tool use and optional tool availability
- **Evaluate** when to use streaming vs batch tool execution

### Evaluate (Evaluation)
- **Assess** tool call injection risks and mitigation strategies
- **Justify** permission boundary decisions for production agent systems
- **Critique** tool descriptions for clarity and LLM comprehension

### Create (Synthesis)
- **Design** a multi-tool agent architecture for a specific business use case
- **Construct** error recovery flows for graceful degradation
- **Develop** tool orchestration patterns for complex workflows

## Episode Arc (20-25 minutes)

### Part 1: Hook - "The Moment Everything Changes" (3-4 minutes)
**Stack Connection**: "In Episodes 1-2, we built the foundation and reasoning layers. Now we add the action layer — where agents stop just talking and start doing."

**Opening Scenario**: Live demo of asking an agent "Do I need an umbrella for my 3pm meeting?" and watching it:
1. Check weather API for current conditions
2. Query calendar API for meeting location
3. Synthesize both into actionable advice

**Key Insight**: This isn't just a chatbot anymore — it's a digital assistant that can interact with your entire software ecosystem.

### Part 2: Foundation - "Anatomy of Tool Use" (5-6 minutes)
**The Tool-Use Loop Explained**:
```
User: "What's the weather in Seattle?"
LLM: Generates tool call JSON
Runtime: Executes get_weather(location="Seattle")
API: Returns {"temp": 72, "condition": "sunny"}
LLM: "It's 72°F and sunny in Seattle today"
```

**Function Calling Schema Deep Dive**:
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

**Why Descriptions Matter**: Show examples of vague vs precise tool descriptions and their impact on LLM decision-making.

### Part 3: Deep Dive - "Advanced Tool Patterns" (8-10 minutes)
**Parallel Tool Calls**:
- When models call multiple tools simultaneously
- Latency benefits: 3 sequential calls (3x latency) vs parallel (1x latency)
- Design implications: tools must be stateless and independent

**Error Handling Strategies**:
```python
# Retry pattern example
def execute_tool_with_retry(tool_call, max_retries=3):
    for attempt in range(max_retries):
        try:
            return tool_registry[tool_call.name](**tool_call.args)
        except TemporaryError:
            if attempt == max_retries - 1:
                return {"error": "Tool temporarily unavailable"}
            time.sleep(2 ** attempt)  # Exponential backoff
```

**Model Context Protocol (MCP)**:
- Emerging standard for tool connectivity
- Server/client architecture separates tool logic from LLM integration
- Enables tool sharing across different agent frameworks

**Provider Comparison Table** (as specified in content brief)

### Part 4: Application - "Building a Multi-Tool Agent" (6-7 minutes)
**Step-by-Step Implementation**:

1. **Define Tools**:
```python
tools = [
    {
        "name": "get_weather",
        "description": "Get current weather conditions",
        "parameters": {
            "type": "object",
            "properties": {
                "location": {"type": "string"}
            }
        }
    },
    {
        "name": "get_calendar",
        "description": "Get upcoming calendar events",
        "parameters": {
            "type": "object",
            "properties": {
                "timeframe": {"type": "string"}
            }
        }
    }
]
```

2. **Handle the Query**: "Do I need an umbrella for my 3pm meeting?"

3. **Show the JSON Exchange**:
```json
// LLM generates parallel tool calls
[
  {"name": "get_calendar", "args": {"timeframe": "today"}},
  {"name": "get_weather", "args": {"location": "user_location"}}
]
```

4. **Demonstrate Result Synthesis**: How the LLM combines weather data + meeting location to give actionable advice.

### Part 5: Synthesis - "Security and Production Considerations" (3-4 minutes)
**Security Threats**:
- Tool call injection: malicious prompts that trick the LLM into calling dangerous tools
- Permission boundaries: principle of least privilege for tool access
- Sandboxing: isolating tool execution from core systems

**Production Patterns**:
- Tool versioning and backward compatibility
- Monitoring and observability for tool usage
- Rate limiting and cost controls

**Stack Integration**: "The action layer sits on top of our reasoning layer (prompts) and foundation layer (LLMs). Next episode, we'll explore memory and state management — how agents remember what they've done."

## Key Concepts

- **Function Calling**: LLM capability to generate structured JSON that invokes external tools
- **Tool-Use Loop**: The cycle of generation → execution → feedback → response
- **Parallel Tool Calls**: Simultaneous execution of multiple tools to reduce latency
- **JSON Schema**: Standard format for defining tool parameters and validation rules
- **Model Context Protocol (MCP)**: Emerging standard for tool connectivity across LLM providers
- **Tool Call Injection**: Security vulnerability where malicious prompts manipulate tool execution
- **Forced Tool Use**: Configuration that requires the LLM to use specific tools for certain queries
- **Tool Orchestration**: Coordination of multiple tools to accomplish complex workflows

## Free Reference Resources

1. **OpenAI Function Calling Documentation**: https://platform.openai.com/docs/guides/function-calling
   - Official guide with examples and best practices for OpenAI's function calling API

2. **Anthropic Tool Use Guide**: https://docs.anthropic.com/en/docs/tool-use
   - Comprehensive documentation for Claude's tool use capabilities and patterns

3. **Model Context Protocol Specification**: https://modelcontextprotocol.io/
   - Open standard specification and reference implementations for tool connectivity

4. **JSON Schema Documentation**: https://json-schema.org/learn/getting-started-step-by-step
   - Complete guide to JSON Schema for defining tool parameters

5. **LangChain Tools Documentation**: https://python.langchain.com/docs/modules/tools/
   - Open-source examples of tool implementations and patterns

## Skill Progression Checkpoints

**After this episode, listeners should be able to**:

1. **Design** a function calling schema for any API they want to integrate
2. **Implement** basic error handling for tool execution failures
3. **Evaluate** the security implications of giving an LLM access to specific tools
4. **Build** a simple multi-tool agent that can coordinate between different APIs
5. **Debug** tool calling issues by examining the JSON exchange between LLM and runtime
6. **Choose** appropriate tools and granularity for their specific use case
7. **Configure** parallel vs sequential tool execution based on dependencies

## Connection to Previous Episodes

**Episode 1 Foundation**: Tool use leverages the LLM's next-token prediction to generate structured JSON instead of just natural language. The attention mechanism helps the LLM understand which tools are relevant for a given query.

**Episode 2 Reasoning**: Tool descriptions are essentially specialized prompts that teach the LLM when and how to use each tool. The prompt engineering principles (clarity, context, constraints) apply directly to writing effective tool descriptions.

**Stack Metaphor**: "We've built the foundation (LLMs) and reasoning layer (prompts). Now we're adding the action layer — the interface between thought and execution. This transforms our stack from a thinking system into an acting system."
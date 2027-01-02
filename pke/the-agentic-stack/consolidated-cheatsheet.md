---
title: "The Agentic Stack — Complete Reference Card"
type: consolidated-cheatsheet
episodes: 8
---

# The Agentic Stack — Complete Reference Card

## Quick Reference Glossary

| Term | Definition |
|------|------------|
| **Agentic Loop** | Core execution cycle: Observe → Think → Act → Observe → repeat |
| **Autonomous Agent** | AI system pursuing multi-step goals with minimal human intervention |
| **Chain-of-Thought (CoT)** | Prompting technique showing step-by-step reasoning |
| **Chunking** | Splitting documents into smaller segments for RAG retrieval |
| **Context Window** | Maximum tokens an LLM can process (4K to 1M+ tokens) |
| **Diff-Based Editing** | Making targeted line changes instead of full file rewrites |
| **Embedding** | Vector representation of text for semantic similarity |
| **Function Calling** | LLMs generating JSON to invoke APIs and tools |
| **Few-Shot Learning** | Providing 3-5 examples to establish patterns |
| **Hallucination** | LLM generating false or unsupported information |
| **MCP** | Model Context Protocol - standardizes tool connectivity |
| **Parameters** | Model's learned weights; more parameters = more capability |
| **RAG** | Retrieval-Augmented Generation - combining search with generation |
| **ReAct** | Reasoning and Acting architecture for autonomous agents |
| **Temperature** | Controls randomness: 0.0 = deterministic, 1.0 = creative |
| **Token** | Basic LLM unit; ~4 characters or 0.75 words |
| **Tool Use** | LLMs executing real-world actions via API calls |
| **Vector Database** | Storage system for embeddings and similarity search |
| **Zero-Shot** | Task execution without examples, relying on training |

## Architecture Patterns

### 1. RAG-Powered Q&A Bot
```
User Query → Embedding → Vector Search → Context Assembly → LLM → Response
```
- **Layers**: LLM + Prompt + RAG
- **Use Cases**: Documentation search, support bots
- **Key Components**: Vector DB, embedding model, chunking strategy

### 2. Tool-Using Assistant
```
User Request → LLM Planning → Tool Selection → Execution → Integration → Response
```
- **Layers**: LLM + Prompt + Tool
- **Use Cases**: Task automation, API integration
- **Key Components**: Function calling, tool registry, error handling

### 3. Autonomous Coding Agent
```
Task → Codebase Exploration → Planning → Editing → Testing → Verification Loop
```
- **Layers**: LLM + Tool + Agent
- **Use Cases**: Code generation, refactoring, debugging
- **Key Components**: Diff editing, test execution, context management

### 4. Multi-Agent Pipeline
```
Input → Research Agent → Analysis Agent → Review Agent → Synthesis → Output
```
- **Layers**: LLM + Tool + Agent
- **Use Cases**: Complex workflows, content generation
- **Key Components**: Orchestration, communication protocols, shared memory

## Decision Trees

### When to Use What Architecture

```
Start Here: What's your primary use case?

├─ Information Retrieval
│  ├─ Simple Q&A → RAG Pattern
│  └─ Complex Research → Multi-Agent Pipeline
│
├─ Task Automation
│  ├─ Single API calls → Tool-Using Assistant
│  └─ Multi-step workflows → Autonomous Agent
│
├─ Code Tasks
│  ├─ Simple edits → Coding Assistant (Chat)
│  └─ Complex refactoring → Autonomous Coding Agent
│
└─ Content Generation
   ├─ Single output → Prompt Engineering
   └─ Multi-stage process → Multi-Agent Pipeline
```

### Build vs Buy Decision Matrix

| Component | Build When | Buy When | Options |
|-----------|------------|----------|---------|
| **LLM** | On-premises required, specific fine-tuning | Most use cases | OpenAI, Anthropic, Llama |
| **Vector DB** | <100K docs, simple setup | Scale/performance needed | Chroma (local), Pinecone (managed) |
| **Orchestration** | Custom workflows, unique patterns | Standard agent patterns | LangGraph, CrewAI, custom |
| **Embeddings** | Domain-specific needs | General purpose | OpenAI, sentence-transformers |

### Memory Strategy Selection

```
Memory Needs Assessment:

├─ Session-only data → Conversation Context
├─ Temporary work files → Working Memory (file-based)
├─ Searchable knowledge → Vector Storage
├─ Historical patterns → Episodic Memory (database)
└─ Multi-agent coordination → Shared Memory (Redis/queue)
```

## Comparison Tables

### LLM Model Selection

| Model | Strengths | Best For | Cost | Context Window |
|-------|-----------|----------|------|----------------|
| **GPT-4** | Highest quality, reliable | Production systems | High | 128K |
| **Claude 3.5** | Strong reasoning, safety | Complex analysis | High | 200K |
| **Llama 3** | Open weights, customizable | Self-hosting | Infrastructure | 8K-128K |
| **GPT-3.5** | Fast, cost-effective | High-volume tasks | Low | 16K |

### Vector Database Comparison

| Database | Type | Best For | Pricing | Key Features |
|----------|------|----------|---------|--------------|
| **Chroma** | Local/Self-hosted | Development, small scale | Free | Simple setup, Python-native |
| **Pinecone** | Managed | Production, scale | Usage-based | High performance, managed |
| **Weaviate** | Self-hosted/Cloud | Hybrid search | Open source/SaaS | GraphQL, multi-modal |
| **pgvector** | PostgreSQL extension | Existing Postgres users | Infrastructure | SQL integration |

### Agent Framework Comparison

| Framework | Complexity | Best For | Learning Curve |
|-----------|------------|----------|----------------|
| **Custom** | High | Specific needs | Steep |
| **LangGraph** | Medium | Workflow automation | Moderate |
| **CrewAI** | Low | Multi-agent teams | Gentle |
| **AutoGen** | Medium | Conversational agents | Moderate |

## Core Implementation Patterns

### Prompt Engineering Template
```python
def create_prompt(role, task, context, constraints, format_spec):
    return f"""
Role: {role}
Task: {task}
Context: {context}
Constraints: {constraints}
Output Format: {format_spec}
"""
```

### Tool Definition Pattern
```json
{
  "name": "function_name",
  "description": "Clear description of what this tool does",
  "parameters": {
    "type": "object",
    "properties": {
      "param_name": {
        "type": "string",
        "description": "Parameter description"
      }
    },
    "required": ["param_name"]
  }
}
```

### RAG Pipeline Essentials
```python
# 1. Chunk documents (512-1024 tokens)
# 2. Generate embeddings
# 3. Store in vector database
# 4. Retrieve relevant chunks
# 5. Augment prompt with context
# 6. Generate response
```

### Error Handling Pattern
```python
def execute_with_retry(func, max_retries=3):
    for attempt in range(max_retries):
        try:
            return func()
        except TemporaryError:
            if attempt == max_retries - 1:
                return {"error": "Operation failed"}
            time.sleep(2 ** attempt)
```

## Production Hardening Checklist

### Security & Safety
- [ ] Input validation and sanitization
- [ ] Tool call parameter validation
- [ ] Rate limiting and cost controls
- [ ] Sandboxed tool execution
- [ ] Permission boundaries

### Reliability
- [ ] Circuit breakers for external services
- [ ] Fallback models for availability
- [ ] Retry logic with exponential backoff
- [ ] Health checks and monitoring
- [ ] Graceful degradation

### Observability
- [ ] Structured logging (prompts, responses, tool calls)
- [ ] Distributed tracing for agent flows
- [ ] Performance metrics (latency, cost, success rate)
- [ ] Error tracking and alerting
- [ ] Decision tree visualization

### Cost Management
- [ ] Token usage monitoring
- [ ] Model selection optimization
- [ ] Context window management
- [ ] Caching strategies
- [ ] Budget alerts

## Quick Commands & Code Snippets

### Token Estimation
```python
estimated_tokens = len(text) / 4  # Rough estimate
cost_estimate = estimated_tokens * model_price_per_token
```

### Simple RAG Setup
```python
from sentence_transformers import SentenceTransformer
import chromadb

model = SentenceTransformer('all-MiniLM-L6-v2')
client = chromadb.Client()
collection = client.create_collection("docs")

def retrieve(query, top_k=3):
    query_embedding = model.encode([query])
    results = collection.query(
        query_embeddings=query_embedding, 
        n_results=top_k
    )
    return results['documents'][0]
```

### Aider Coding Agent
```bash
pip install aider-chat
export OPENAI_API_KEY=your_key
aider src/main.py tests/test_main.py
# Then: "Refactor the User class to use dataclasses"
```

## Emerging Trends & Future Directions

- **Multi-Modal Agents**: Text + vision + audio capabilities
- **Computer Use**: Direct UI interaction and automation
- **Real-Time Voice**: Streaming audio conversations
- **Edge Deployment**: Smaller models for on-device agents
- **Specialized Models**: Domain-specific fine-tuned agents

## Key Resources

- [OpenAI Platform Documentation](https://platform.openai.com/docs)
- [Anthropic Claude Documentation](https://docs.anthropic.com)
- [LangChain Documentation](https://python.langchain.com)
- [Model Context Protocol](https://modelcontextprotocol.io)
- [Hugging Face Transformers](https://huggingface.co/docs/transformers)

---

**Remember**: Start simple with basic prompting, add complexity incrementally, and always apply robust engineering principles for production systems.
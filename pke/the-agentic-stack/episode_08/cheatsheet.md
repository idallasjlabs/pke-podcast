# Agentic Stack Architecture Patterns Cheat Sheet

## Core Patterns

### 1. RAG-Powered Q&A Bot
- **Use Case**: Documentation search, support bots
- **Flow**: User Query → Embedding Model → Vector Search → Context Assembly → LLM Generation → Response
- **Layers**: LLM, Prompt, RAG

### 2. Tool-Using Assistant
- **Use Case**: Task automation, API integration
- **Flow**: User Request → LLM Planning → Tool Selection → Tool Execution → Result Integration → Response
- **Layers**: LLM, Prompt, Tool

### 3. Autonomous Coding Agent
- **Use Case**: Code generation, refactoring
- **Flow**: Task Description → Codebase Exploration → Change Planning → File Editing → Test Execution → Verification Loop
- **Layers**: LLM, Tool, Agent

### 4. Multi-Agent Pipeline
- **Use Case**: Complex workflows, content generation
- **Flow**: Input → Research Agent → Analysis Agent → Review Agent → Synthesis Agent → Output
- **Layers**: LLM, Tool, Agent

## Build vs Buy Matrix

| Component | Build If... | Buy If... | Options |
|-----------|------------|-----------|---------|
| **LLM** | On-premises needed | Most use cases | OpenAI, Anthropic, Llama |
| **Vector DB** | <100K docs, simple | Scale needed | Pinecone, Weaviate, pgvector |
| **Orchestration** | Custom workflows | Standard patterns | LangGraph, CrewAI |

## Production Hardening Checklist
- **Rate Limiting**: Control request rates
- **Cost Controls**: Manage token usage
- **Fallback Models**: Ensure availability
- **Circuit Breakers**: Prevent failures
- **Monitoring**: Track performance and cost

## Emerging Trends
- **Multi-Modal Agents**: Text, vision, audio
- **Computer Use**: UI interaction
- **Real-Time Voice**: Streaming audio
- **Smaller Models**: Edge deployment
- **On-Device Agents**: Privacy-first systems

## Key Takeaway
Start simple, iterate, and apply robust engineering principles to build reliable agentic systems.
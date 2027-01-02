# Episode 7 Curriculum: "The Agent Runtime — Memory, Planning, and Evaluation"

## Prerequisites
- Completion of Episodes 1-6: LLM fundamentals, prompt engineering, function calling, RAG, coding agents, and autonomous agents
- Understanding of the three core agent architectures: ReAct, Plan-and-Execute, and hybrid approaches
- Experience with multi-agent patterns and the concept of "agent tax"
- Familiarity with system design concepts: state management, persistence, and observability
- Basic knowledge of database concepts (relational, NoSQL, vector databases)
- Understanding of software testing, metrics collection, and performance monitoring
- Experience with logging, debugging, and distributed system troubleshooting

## Learning Objectives

### Remember (Knowledge)
- **Define** the five types of agent memory: conversation context, working memory, long-term vector storage, episodic files, and shared multi-agent memory
- **List** the four planning strategies: task decomposition, tree-of-thought, plan-then-execute, and iterative refinement
- **Identify** the six core evaluation metrics: task completion rate, cost per task, latency, error recovery rate, safety violations, and human escalation rate
- **Recall** that the context window problem requires summarization, compression, or selective memory strategies

### Understand (Comprehension)
- **Explain** why memory persistence and planning separate production agents from toy demos
- **Describe** how state management enables agents to track progress, handle failures, and resume interrupted tasks
- **Summarize** why traditional debugging approaches fail for non-deterministic agent systems

### Apply (Application)
- **Implement** a memory hierarchy using file-based working memory and vector database long-term storage
- **Configure** observability tooling to trace agent decision-making across planning and execution phases
- **Execute** evaluation frameworks that measure both functional success and operational efficiency

### Analyze (Analysis)
- **Compare** upfront planning versus reactive execution strategies based on task complexity and uncertainty
- **Evaluate** memory system trade-offs: persistence vs speed, capacity vs cost, consistency vs availability
- **Examine** when to escalate to human oversight based on confidence scores and safety thresholds

### Evaluate (Evaluation)
- **Assess** agent runtime performance using production-grade metrics and SLA requirements
- **Justify** memory architecture decisions based on task patterns, user expectations, and cost constraints
- **Critique** planning strategies for specific use cases: coding tasks, research workflows, customer support

### Create (Synthesis)
- **Design** a comprehensive agent runtime that balances memory efficiency, planning effectiveness, and evaluation rigor
- **Construct** custom evaluation frameworks tailored to domain-specific agent applications
- **Develop** observability dashboards that provide actionable insights into agent behavior and performance

## Episode Arc (5 Parts)

### 1. Hook: The Production Reality Check (3 minutes)
**"Your demo agent works perfectly... until it doesn't."**

Open with a real scenario: An agent successfully completes 47 customer support tickets, then gets stuck in an infinite loop on ticket #48 because it forgot what it tried 20 steps ago. This illustrates why memory, planning, and evaluation aren't nice-to-haves—they're the difference between a demo and a production system.

Connect to the stack metaphor: "We've built the brain (LLM), the senses (RAG), the hands (tools), and the coordination (multi-agent). Now we need the nervous system—the runtime that makes it all work reliably."

### 2. Foundation: The Three Pillars of Agent Runtime (5 minutes)
**"Memory is what you know, planning is what you'll do, evaluation is how you know it worked."**

Establish the conceptual framework:
- **Memory**: The agent's ability to persist and recall information across different timescales
- **Planning**: The agent's approach to breaking down goals into executable steps
- **Evaluation**: The agent's capacity to measure success and learn from failures

Use the human analogy: Short-term memory (conversation context), working memory (scratchpad), long-term memory (vector DB), and episodic memory (logs/files). Connect each to specific agent use cases.

### 3. Deep Dive: Memory Hierarchies and Planning Strategies (10 minutes)
**"Not all memory is created equal, and not all plans survive first contact."**

#### Memory Systems Deep Dive:
- **Conversation Context**: Limited by context window, instant access, perfect for current task state
- **Working Memory (Scratchpad)**: Unlimited file-based storage for intermediate results and plans
- **Long-term Vector Storage**: Semantic search across historical knowledge and documentation
- **Episodic Files/DB**: Structured storage for task logs, user preferences, and audit trails
- **Shared Memory**: Multi-agent coordination and handoff mechanisms

#### Planning Strategy Analysis:
- **Task Decomposition**: Breaking complex goals into manageable subtasks
- **Tree-of-Thought**: Exploring multiple solution paths before committing
- **Plan-then-Execute**: Upfront planning with structured execution phases
- **Iterative Refinement**: Reactive planning that adapts based on intermediate results

Include concrete examples: A coding agent using working memory for file diffs, long-term memory for API documentation, and episodic memory for user coding patterns.

### 4. Application: Building Observable, Evaluable Agents (5 minutes)
**"If you can't measure it, you can't manage it—especially when it's non-deterministic."**

Focus on practical implementation:
- **State Management Patterns**: File-based vs in-memory vs database approaches
- **Observability Stack**: Structured logging, distributed tracing, and decision trees
- **Evaluation Frameworks**: Automated metrics collection and human feedback loops
- **Context Window Management**: Summarization strategies and selective memory retention

Provide CLI examples for setting up agent observability and evaluation pipelines using open-source tools.

### 5. Synthesis: The Production Agent Runtime (2 minutes)
**"The runtime is where agent theory meets engineering reality."**

Synthesize the concepts into a coherent production architecture. Address the key engineering trade-offs:
- Memory consistency vs performance
- Planning depth vs execution speed
- Evaluation rigor vs operational overhead

Connect back to the stack: "With runtime, our agent stack is complete—from tokens to production systems."

## Key Concepts

- **Memory Hierarchy**: Layered storage system optimizing for different access patterns and persistence requirements
- **Working Memory (Scratchpad)**: File-based temporary storage for intermediate results and planning artifacts
- **Context Window Problem**: Challenge of maintaining conversation state when exceeding LLM input limits
- **Planning Strategy**: Systematic approach to goal decomposition and execution sequencing
- **State Management**: Tracking agent progress, decisions, and environmental changes across task execution
- **Observability**: Comprehensive logging and tracing of agent decision-making for debugging and optimization
- **Evaluation Framework**: Systematic measurement of agent performance across functional and operational dimensions
- **Error Recovery**: Agent's ability to detect, diagnose, and correct failures during task execution
- **Human Escalation**: Structured handoff to human operators when agent confidence or safety thresholds are exceeded
- **Agent Tax**: Performance overhead of autonomous operation compared to direct LLM interaction

## Free Reference Resources

1. **LangChain Memory Documentation**: https://python.langchain.com/docs/modules/memory/
   - Comprehensive guide to implementing different memory types in agent systems
   - Examples of conversation buffers, summary memory, and vector store memory

2. **OpenAI Function Calling Best Practices**: https://platform.openai.com/docs/guides/function-calling
   - Official guidance on structured tool use and error handling patterns
   - Examples of planning and execution loops using function calls

3. **Weights & Biases Agent Evaluation Guide**: https://wandb.ai/site/articles/evaluating-llms
   - Open methodology for measuring LLM and agent performance
   - Frameworks for both automated metrics and human evaluation

4. **Vector Database Comparison (Pinecone Learning Center)**: https://www.pinecone.io/learn/vector-database/
   - Free educational content on vector storage and retrieval patterns
   - Performance characteristics of different vector database architectures

5. **OpenTelemetry Documentation**: https://opentelemetry.io/docs/
   - Industry-standard observability framework for distributed systems
   - Applicable to agent runtime tracing and performance monitoring

## Stack Connection

This episode completes the agentic stack by adding the runtime layer that makes all previous components work reliably in production:

**Episode 1 (LLM Foundation)** → **Episode 2 (Prompt Engineering)** → **Episode 3 (Tool Use)** → **Episode 4 (RAG)** → **Episode 5 (Coding Agents)** → **Episode 6 (Multi-Agent)** → **Episode 7 (Runtime)**

The runtime layer provides:
- Memory systems that persist knowledge from RAG (Episode 4)
- Planning capabilities that coordinate tool use (Episode 3) 
- Evaluation frameworks that measure multi-agent effectiveness (Episode 6)
- Observability that debugs prompt engineering issues (Episode 2)
- State management that enables coding agent workflows (Episode 5)

This sets up Episode 8 to focus on deployment, scaling, and production operations—taking the complete stack from development to production environments.
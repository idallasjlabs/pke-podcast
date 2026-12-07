# Agent Runtime Cheat Sheet

## Memory Types
- **Conversation Context**: Short-term, immediate task state.
- **Working Memory**: File-based, session-scoped intermediate results.
- **Long-term Vector Storage**: Permanent, searchable knowledge.
- **Episodic Memory**: Structured historical data.
- **Shared Memory**: Coordination for multi-agent systems.

## Planning Strategies
- **Task Decomposition**: Clear goals, well-understood domains.
- **Tree-of-Thought**: Explore multiple paths.
- **Plan-then-Execute**: Predictable environments.
- **Iterative Refinement**: Dynamic environments.

## Evaluation Metrics
- **Functional**: Task completion rate, accuracy, safety.
- **Operational**: Cost per task, latency, resource utilization.

## Observability
- **Log Everything**: Prompts, tool calls, reasoning steps.
- **Tracing**: Use distributed tracing for flow tracking.
- **Decision Trees**: Visualize reasoning paths.

## Context Management
- **Summarization**: Compress older conversation parts.
- **Compression**: Truncate or encode efficiently.
- **Selective Memory**: Retain relevant parts.

## State Management
- **File-based**: Simple JSON/YAML for progress tracking.
- **In-memory**: High-performance, non-persistent.
- **Database**: Complex, long-running tasks.

## Error Recovery
- **Detection**: Timeouts, output validation.
- **Escalation**: Confidence-based handoff to humans.

## Engineering Trade-offs
- **Consistency vs. Performance**: Memory systems.
- **Depth vs. Speed**: Planning strategies.
- **Rigor vs. Overhead**: Evaluation frameworks.

## What to Remember
- The runtime layer is essential for transforming agent demos into reliable production systems.

## Quick Commands
- **Set up Working Memory**: `echo "plan: ..." > agent_workspace.md`
- **Log Observability**: `echo "prompt: ..., response: ..." >> logs.txt`

## Resources
- [LangChain Memory Documentation](https://python.langchain.com/docs/modules/memory/)
- [OpenTelemetry Documentation](https://opentelemetry.io/docs/)
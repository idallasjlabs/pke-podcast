# Autonomous Agents and Multi-Agent Systems Cheat Sheet

## Key Concepts

- **Autonomous Agent**: Goal-pursuing system that decomposes tasks, selects tools, and self-corrects.
- **ReAct Architecture**: Interleaved reasoning and acting.
- **Plan-and-Execute**: Sequential execution of a pre-planned strategy.
- **Orchestrator-Worker Pattern**: Central coordinator delegates tasks to specialized agents.
- **Peer-to-Peer Pattern**: Agents collaborate without central control.
- **Agent Tax**: Overhead of using agents vs direct approaches.

## Architectures

- **ReAct**: 
  ```python
  def react_loop(goal: str):
      context = ""
      while not goal_achieved():
          thought = llm.complete(f"Goal: {goal}\nContext: {context}\nThought:")
          action = llm.complete(f"Thought: {thought}\nAction:")
          observation = execute_action(action)
          context += f"Thought: {thought}\nAction: {action}\nObservation: {observation}\n"
  ```
- **Plan-and-Execute**:
  ```python
  def plan_execute(goal: str):
      plan = llm.complete(f"Create step-by-step plan for: {goal}")
      for step in plan.steps:
          result = execute_step(step)
          if result.failed:
              plan = replan(goal, plan, result.error)
  ```

## Patterns

- **Orchestrator-Worker**:
  ```python
  class PodcastPipeline:
      def run_episode(self, topic: str):
          curriculum = self.atlas_agent.design_curriculum(topic)
          content = self.socrates_agent.generate_content(curriculum)
          audit = self.vulcan_agent.audit_content(content, curriculum)
          if audit.needs_revision:
              content = self.socrates_agent.revise(content, audit.feedback)
          audio = self.apollo_agent.produce_audio(content)
          return self.athena_agent.publish(audio, content.metadata)
  ```

## Communication Protocols

- **Shared Memory**: Central state store (e.g., Redis).
- **Message Passing**: Event queues (e.g., RabbitMQ).
- **Artifact Handoff**: File/object passing.

## Failure Modes and Recovery

- **Infinite Loops**: Prevent with iteration limits.
- **Goal Drift**: Use goal trackers.
- **Cascading Errors**: Implement circuit breakers.
- **Communication Deadlock**: Monitor and use timeouts.

## Decision Framework

```python
def should_use_agents(task):
    if task.is_simple_and_deterministic():
        return False
    if task.requires_goal_decomposition():
        return True
    if task.benefits_from_specialization():
        return True
    if task.has_strict_latency_requirements():
        return False
    return task.complexity > agent_overhead
```

## Monitoring

- Log interactions, track progress, and monitor health.
- Use structured logging and performance metrics.
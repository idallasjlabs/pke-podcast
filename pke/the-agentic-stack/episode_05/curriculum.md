# Episode 5 Curriculum: "Coding Agents — From Autocomplete to Autonomous"

## Prerequisites
- Completion of Episodes 1-4: LLM fundamentals, prompt engineering, function calling, and RAG
- Proficiency in at least one programming language and version control (Git)
- Experience with IDEs, text editors, and command-line tools
- Understanding of software testing concepts (unit tests, linting, type checking)
- Familiarity with file system operations and diff/patch concepts
- Basic knowledge of CI/CD pipelines and code review processes

## Learning Objectives

### Remember (Knowledge)
- **Define** the four evolutionary stages of coding agents: autocomplete, chat, edit, autonomous
- **List** the core components of the agentic coding loop: explore, plan, edit, verify, iterate
- **Identify** the key architectural patterns: diff-based editing, context management, verification loops
- **Recall** the trust spectrum from "suggest and approve" to "just do it" permission models

### Understand (Comprehension)
- **Explain** why diff-based editing is more reliable than full file rewrites for agent operations
- **Describe** how coding agents manage context windows when working with large codebases
- **Summarize** the trade-offs between different permission models in autonomous coding systems

### Apply (Application)
- **Configure** a basic coding agent using Aider CLI with proper Git integration
- **Implement** a verification loop that runs tests and handles failures in an agent workflow
- **Execute** multi-file refactoring tasks using agent-driven search-and-replace patterns

### Analyze (Analysis)
- **Compare** the architectural differences between Copilot, Cursor, and autonomous CLI agents
- **Evaluate** when to use autocomplete vs chat vs autonomous modes based on task complexity
- **Examine** how context management strategies affect agent performance and accuracy

### Evaluate (Evaluation)
- **Assess** the reliability of different verification strategies (tests, linting, type checking)
- **Critique** the security implications of autonomous code execution in production environments
- **Justify** the choice between IDE-integrated vs CLI-based coding agents for team workflows

### Create (Synthesis)
- **Design** a custom verification pipeline that combines multiple feedback mechanisms
- **Construct** a permission model that balances autonomy with safety for your development workflow
- **Develop** a context management strategy for agents working with large, multi-language codebases

## Episode Arc (5 Parts)

### Part 1: Hook - "The Evolution of Code Assistance" (4 minutes)
**Opening scenario**: A developer goes from manually writing a sorting function, to getting autocomplete suggestions, to having an agent refactor an entire module while they grab coffee.

**Key transition**: "We've moved from tools that help us type faster to agents that can think through complex coding problems. But how did we get here, and what makes coding agents work?"

### Part 2: Foundation - "The Four Stages of Coding Agents" (5 minutes)
**Core concepts**:
- **Stage 1: Autocomplete** (GitHub Copilot) - Predict next lines based on context
- **Stage 2: Chat** (ChatGPT Code Interpreter) - Answer questions and generate code snippets  
- **Stage 3: Edit** (Cursor, Claude Artifacts) - Make targeted changes to existing code
- **Stage 4: Autonomous** (Aider, Devin) - Plan and execute complex multi-file changes

**Stack connection**: "Each stage builds on the previous episodes' concepts - from basic LLM prediction (Episode 1) to tool use (Episode 3) to knowledge retrieval (Episode 4)."

### Part 3: Deep Dive - "The Agentic Coding Loop Architecture" (8 minutes)
**Technical breakdown**:
```
1. EXPLORE: Read files, understand codebase structure
   - Tools: glob patterns, grep, AST parsing
   - Context: Repository maps, dependency graphs

2. PLAN: Break down task into atomic changes
   - Strategy: Identify affected files, change sequence
   - Constraints: Maintain functionality, follow patterns

3. EDIT: Apply changes using diff-based operations
   - Pattern: Search-and-replace, not full rewrites
   - Safety: Atomic operations, rollback capability

4. VERIFY: Run tests, check types, lint code
   - Feedback: Parse error messages, identify failures
   - Iteration: Fix issues, re-run verification

5. REPORT: Summarize changes, commit to version control
```

**Key insight**: "This observe-think-act loop is the same pattern we'll see in all autonomous agents - coding agents just happen to be the most mature implementation."

### Part 4: Application - "Hands-On with Aider CLI" (5 minutes)
**Practical walkthrough**:
```bash
# Install and setup
pip install aider-chat
export OPENAI_API_KEY=your_key

# Basic usage - add files to context
aider src/main.py tests/test_main.py

# Request a change
> "Refactor the User class to use dataclasses and add type hints"

# Aider will:
# 1. Read both files to understand structure
# 2. Plan the refactoring steps
# 3. Show you the proposed changes
# 4. Apply them after confirmation
# 5. Run tests to verify nothing broke
```

**Permission models comparison**:
- **Manual approval**: Aider shows diffs, you approve each change
- **Auto-apply**: Agent makes changes directly, you review after
- **Tiered trust**: Auto-apply simple changes, ask for complex ones

### Part 5: Synthesis - "Building Reliable Coding Agents" (3 minutes)
**Design principles**:
- **Context management**: Use repository maps and relevance filtering for large codebases
- **Diff-based editing**: Minimize blast radius, enable easy rollback
- **Verification loops**: Always run tests, handle failures gracefully
- **Permission models**: Match trust level to task complexity and team culture

**Looking ahead**: "The patterns we've explored - autonomous planning, tool orchestration, verification loops - these are the building blocks for agents in any domain. Next episode, we'll see how these same concepts apply to agents that manage infrastructure and deploy applications."

## Key Concepts

- **Diff-based editing**: Making targeted changes to specific lines rather than rewriting entire files
- **Context window budgeting**: Strategically selecting which files to include in the agent's context
- **Repository map**: A high-level overview of codebase structure used for navigation and planning
- **Verification loop**: Automated testing and validation cycle that provides feedback to the agent
- **Permission model**: The trust and approval framework governing what agents can do autonomously
- **Atomic operations**: Changes that can be applied or rolled back as a single unit
- **Search-and-replace pattern**: The core editing primitive used by most coding agents
- **Tool orchestration**: Coordinating multiple tools (file readers, test runners, linters) in sequence
- **Error recovery**: The agent's ability to parse failure messages and attempt fixes

## Free Reference Resources

1. **Aider Documentation** - https://aider.chat/docs/
   Complete guide to the open-source autonomous coding agent, including setup, usage patterns, and architecture details

2. **GitHub Copilot Technical Blog** - https://github.blog/2021-06-29-introducing-github-copilot-ai-pair-programmer/
   Official introduction explaining the technical approach behind code completion and suggestion systems

3. **OpenAI Function Calling Guide** - https://platform.openai.com/docs/guides/function-calling
   Technical documentation for implementing tool use in coding agents, including JSON schema examples

4. **Git Diff Format Specification** - https://git-scm.com/docs/git-diff
   Official documentation of the unified diff format used by most coding agents for change representation

5. **Language Server Protocol (LSP) Specification** - https://microsoft.github.io/language-server-protocol/
   Standard protocol that many coding agents use to understand code structure and provide intelligent editing

## Stack Integration

This episode serves as the crucial bridge between **tools** (Episodes 1-4) and **agents** (Episodes 6-8). The agentic coding loop introduced here - observe, plan, act, verify - becomes the foundational pattern for all autonomous agents in the series.

**Previous layers**:
- Episode 1 (LLM Foundation): Provides the reasoning capability
- Episode 2 (Prompting): Enables task specification and chain-of-thought planning  
- Episode 3 (Tool Use): Powers file operations, test execution, and Git commands
- Episode 4 (RAG): Enables codebase understanding and context retrieval

**Next layers**: The autonomous patterns learned here will extend to infrastructure agents (Episode 6), workflow orchestration (Episode 7), and multi-agent systems (Episode 8).
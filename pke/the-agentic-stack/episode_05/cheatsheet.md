# Coding Agents Quick Reference

## Stages of Coding Agents
1. **Autocomplete**: Predicts next lines (e.g., GitHub Copilot).
2. **Chat**: Provides code snippets (e.g., ChatGPT).
3. **Edit**: Makes targeted changes (e.g., Cursor).
4. **Autonomous**: Executes complex tasks (e.g., Aider).

## Agentic Coding Loop
- **Explore**: Understand codebase using tools like glob and grep.
- **Plan**: Break down tasks into atomic changes.
- **Edit**: Use diff-based operations for changes.
- **Verify**: Run tests, lint, and type checks.
- **Iterate**: Fix issues based on verification feedback.

## Key Concepts
- **Diff-Based Editing**: Targeted line changes, not full rewrites.
- **Context Management**: Use repository maps and relevance filtering.
- **Verification Loop**: Automated testing and validation.
- **Permission Models**: Manual approval, auto-apply, tiered trust.

## Practical Commands
```bash
# Install Aider
pip install aider-chat
export OPENAI_API_KEY=your_key

# Add files to context
aider src/main.py tests/test_main.py

# Request a change
> "Refactor the User class to use dataclasses and add type hints"
```

## Trust Models
- **Manual Approval**: Review each change.
- **Auto-Apply**: Changes made directly, review after.
- **Tiered Trust**: Auto-apply simple, approve complex.

## Next Steps
- Try a coding agent on a real task.
- Compare tasks across different agents.
- Review code review processes for automation opportunities.
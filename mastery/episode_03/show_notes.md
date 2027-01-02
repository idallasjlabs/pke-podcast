# Mastery Plan, Episode 3: Agent Skills, Hooks and Subagents, and What Fails Open

## Summary
- A skill is a folder with SKILL.md; only name and description load at startup, the body loads when used, and custom commands are merged into skills.
- MCP loads tools on demand through tool search by default; skills teach workflows, MCP connects live systems (the keep/replace judgment in this episode is the host's opinion, not sourced).
- Hooks: exit 2 blocks, exit 1 and other codes do not, the default is fail-open, and `"onFailure": "block"` (v2.1.295) makes command, http and mcp_tool hooks fail closed, except on Stop-type events.
- Subagents run in their own context without your conversation, can be tool-restricted and worktree-isolated, and are a poor fit for iterative, shared-context work.
- Headless runs execute project hooks unless `--bare` is used, which skips them.

## Exercises (run on your Mac, in pke, llm_settings and agentshroud)

Block 1 tie-in: these produce (a) one skills/instructions layout that works in Claude Code and Antigravity CLI, (b) an audit of every MCP server (keep, replace by CLI plus skill, or drop) with context tokens at session start before and after, and cover knowledge-check points 1 (why the harness matters as much as the model) and 2 (loading tools on demand; when MCP is still right).

### 1. Move a repeated instruction from CLAUDE.md into a skill and measure it
1. In a fresh `claude` session in pke or llm_settings, run `/context` and note the total.
2. Pick a block that repeats, for example the graph workflow or ticket closeout steps. Create `.claude/skills/<name>/SKILL.md` with `name`, a sharp `description`, and the block as the body (under 500 lines). Add `disable-model-invocation: true` if it has side effects.
3. Delete the block from `CLAUDE.md`.
4. Start a fresh session, run `/context` again, and note the difference. Run `/skill-doctor` to see what each skill costs and how often it is used.
- Improvement: keep CLAUDE.md for rules needed every session; move occasional procedures to skills.

### 2. Prove a hook blocks (exit 2) and that exit 1 would not
1. Copy one commit-guard hook script into a scratch worktree (`claude --worktree guard-test`).
2. Make the script `exit 1` on a bad commit; show the commit still goes through.
3. Change it to `exit 2` with a reason on stderr; show it is blocked.
4. Add `"onFailure": "block"` to the hook, break the script so it cannot start, and confirm the action is now blocked.
5. List which of your guards would have failed open.
- Improvement: add `"onFailure": "block"` to every commit guard that is meant as a gate (not effective on Stop, SubagentStop, TaskCompleted, TeammateIdle or background hooks).

### 3. MCP audit
1. List every MCP server in use across pke, llm_settings and agentshroud (`claude mcp list`, and `/mcp` in a session).
2. For each, run `/context` at session start and record the total (before).
3. Decide keep (live, authenticated system), replace by CLI plus skill, or drop.
4. Apply the change, start a fresh session, record the total again (after).
5. Note whether tool search is on (default); `ENABLE_TOOL_SEARCH=false` loads tools up front.
- Improvement: one table in llm_settings with server, decision and before/after tokens.

### 4. One skills layout for both tools
1. Put one skill in `.claude/skills/<name>/SKILL.md` in llm_settings; keep shared instructions in `AGENTS.md` imported from `CLAUDE.md`.
2. Open the repo in Antigravity CLI and test by hand whether it finds the skill and the instructions. Record "found" or "not found" as your own observation.
- Improvement: a single documented layout, with the tool-specific adjustments only where your test showed a difference.

### 5. Subagent definition review
1. For each file in `.claude/agents/` (and `~/.claude/agents/`), check `tools`/`disallowedTools`, that rules the agent must follow are written into the definition (it does not see your conversation), and `isolation: worktree` if it edits files in parallel.
2. For each task you delegate, apply the documented test: verbose and self-contained with a summary back, or needs enforced tool limits; otherwise keep it in the main conversation.
- Improvement: one restated-rules block at the top of each agent definition.

### 6. Unattended jobs and guards
1. For each scheduled `claude -p` job, record whether it uses `--bare` (skips hooks) and whether its guards are expected to run.
2. Fix any mismatch.

## Sources (all fetched 2026-12-31; docs pages show no publish date)
- https://code.claude.com/docs/en/skills (seen 2026-12-31)
- https://code.claude.com/docs/en/slash-commands (seen 2026-12-31)
- https://code.claude.com/docs/en/hooks (seen 2026-12-31)
- https://code.claude.com/docs/en/sub-agents (seen 2026-12-31)
- https://code.claude.com/docs/en/mcp (seen 2026-12-31)
- https://code.claude.com/docs/en/headless (seen 2026-12-31)
- https://code.claude.com/docs/en/permissions (seen 2026-12-31)
- https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills (published 2025-10-16; update note 2025-12-18; seen 2026-12-31)
- https://github.com/anthropics/skills (seen 2026-12-31)
- https://github.com/anthropics/claude-code/releases and https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md (v2.1.295 released 2026-10-08, v2.1.349 2026-12-16, v2.1.353 2026-12-18; seen 2026-12-31)

## Not verified
- Anything about Antigravity CLI.
- Exact publish dates of docs pages.
- The Stop hook's repeat-protection field and the general exit-code-2 section of the hooks page (in unread parts).
- What `/context` breaks down per tool or per skill.
- Agent SDK package install names.
- The MCP-versus-skills comparison: the sources give no direct one; the keep/replace guidance is the host's judgment.
- Classifier accuracy (vendor-reported only).
- About 14K of the sub-agents page and the last ~10K of the skills page were not read.

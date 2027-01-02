# Mastery Plan, Episode 1: Claude Code, the Harness You Actually Configure

## Summary
- Settings come from user, shared project and local project files; permission lists merge, scalar keys follow precedence, and the local file lives at the repo root since v2.1.211.
- Permission rules are evaluated deny, then ask, then allow; a hook's allow cannot beat a deny, and an exit 2 blocks before rules are checked.
- Auto mode is classifier-based (vendor-reported safety), drops broad allow rules on entry, and cannot be set as the default from a committed project file.
- Worktrees, CLAUDE.md/AGENTS.md loading and headless `claude -p` (Manual by default since v2.1.302; `--bare` skips hooks) each have documented traps for unattended jobs.
- Current models per Anthropic's models page: Fable 5.2, Opus 5.6, Sonnet 5.6, Haiku 5.5, all listed at 1M context (vendor-reported).

## Exercises (run on your Mac, in pke, llm_settings and agentshroud)

Block 1 tie-in: these feed (a) one skills/instructions layout that works in Claude Code and Antigravity CLI, (b) the MCP audit baseline (context tokens at session start, before and after), and knowledge-check points 1 (why the harness matters as much as the model) and 2 (loading tools on demand; when MCP is still right).

### 1. Audit what each settings file contributes
1. `cd` into each repo in turn (pke, llm_settings, agentshroud) and start `claude`.
2. Run `/status` and read the "Setting sources" line. Note which of User, Project, Project local loaded.
3. Run `/permissions` and note which file each allow, ask and deny rule comes from.
4. Run `/context` and write down the total at session start (this is your baseline for exercise 5).
5. Open `.claude/settings.local.json` in each repo. Remove approvals you do not recognise (approvals made in a worktree land here too, because the file lives at the main checkout root).
6. Run `claude doctor` and note any rejected entries.
- Improvement: commit a short comment-free rule set in `.claude/settings.json` and keep only genuinely personal rules in the local file.

### 2. Find allow rules that auto mode drops
1. Run: `grep -n -E '"(Bash|PowerShell)\((\*|python\*|node\*|timeout \*)\)"|"Agent|"Monitor' ~/.claude/settings.json */.claude/settings*.json` from the folder holding your repos (adjust the glob to your layout).
2. For each hit, decide: replace with a narrow rule such as `Bash(npm test)`, or delete.
3. Run `claude auto-mode defaults` to see the built-in auto-mode rule lists.
- Improvement: delete dead wildcard allows so the file shows what is actually permitted.

### 3. Audit every scheduled `claude -p` job
1. List your scheduled jobs and open each command line.
2. For each, record: does it pass an MCP config file; does it set `--permission-mode` or have narrow allow rules (headless runs start in Manual and deny anything needing approval); does it use `--bare` (which skips hooks, including your commit guards)?
3. Run your own `llm-init doctor --mcp-jobs` check.
- Improvement: add the missing MCP config / permission mode to each job and write the per-job decision on bare or not bare next to the job definition.

### 4. One instructions layout
1. In llm_settings, make a single `AGENTS.md` the shared source and add `@AGENTS.md` to `CLAUDE.md`.
2. Do not leave a `CLAUDE.local.md` that would stop `AGENTS.md` loading on its own (the docs say it counts as a CLAUDE file).
3. In a fresh session run `/context all` and confirm both files appear under Memory files.
4. Open the same repo in Antigravity CLI and record by your own test whether it reads `AGENTS.md`. This is not verified from any source.
- Improvement: one shared instruction file, imported rather than duplicated.

### 5. Worktree hook check
1. Create a throwaway worktree: `claude --worktree scratch-guard`.
2. Trigger a commit guard inside it and confirm the guard reads the `cwd` field of its input JSON (not `${CLAUDE_PROJECT_DIR}`, which stays at the session start directory).
3. Exit and remove the worktree.
- Improvement: patch any guard that uses the project-directory variable to judge branches.

## Sources (all fetched 2026-12-31; docs pages show no publish date)
- https://code.claude.com/docs/en/settings (seen 2026-12-31)
- https://code.claude.com/docs/en/permissions (seen 2026-12-31)
- https://code.claude.com/docs/en/permission-modes (seen 2026-12-31)
- https://code.claude.com/docs/en/worktrees (seen 2026-12-31)
- https://code.claude.com/docs/en/memory (seen 2026-12-31)
- https://code.claude.com/docs/en/headless (seen 2026-12-31)
- https://code.claude.com/docs/en/agent-sdk/overview (seen 2026-12-31)
- https://code.claude.com/docs/en/model-config (seen 2026-12-31)
- https://platform.claude.com/docs/en/about-claude/models/overview (seen 2026-12-31)
- https://github.com/anthropics/claude-code/releases (v2.1.358, released 2026-12-24; version dates from the releases list)
- https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md (top entries, seen 2026-12-31)

## Not verified
- Anything about Antigravity CLI (discovery paths, AGENTS.md support).
- The `--strict-mcp-config` flag (taken from your own instructions, not found in the pages read).
- Exact publish dates of any docs page; release date of v2.1.211.
- Agent SDK package install names.
- Auto mode `soft_deny` / `hard_deny` configuration page.
- What `/context` breaks down beyond Memory files and totals.
- Classifier accuracy and all model figures (context, output, defaults) are vendor-reported; pricing not cross-checked.
- Tail ends (about 10K to 47K characters) of several long pages were not read.

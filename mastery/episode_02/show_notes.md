# Mastery Plan, Episode 2: Antigravity CLI (agy) next to Claude Code

## Summary

- Antigravity CLI (`agy`) is Google's terminal agent, one surface of the wider Antigravity platform, per the official docs.
- Per the official Gemini CLI readme, free and Google AI Pro/Ultra access moved to Antigravity CLI on June 18, 2026; Gemini CLI stays maintained for enterprise Code Assist.
- agy reads AGENTS.md and GEMINI.md, keeps skills in `.agents/skills/`, and supports MCP, hooks, subagents and Agent Skills.
- Hooks fail open for user and workspace hooks, which differs from a guard you may rely on today.
- The CLI sandbox setting defaults to off outside auto mode; check your mode before trusting it.

## Exercises (your Mac, personal Google account only)

Use your own repos: pke (podcast pipeline), llm_settings (harness), agentshroud (agent security). Finish each exercise with one setup improvement you keep and commit.

1. Install in a sandbox first. Download the installer to a file, read it, then run it in a scratch user, VM or container, not your main account.
   `curl -fsSL <installer-url-from-the-official-quickstart> -o /tmp/agy-install.sh && less /tmp/agy-install.sh`
   Confirm the binary lands at `~/.local/bin/agy` and run `agy --version`. Improvement: note the version and date in your harness notes.
2. Sign in with a personal Google account only. Run `agy login --status; echo $?` (expect 1), then `agy login`, then `agy login --status; echo $?` (expect 0). Improvement: add the status check to your tool-doctor script.
3. Read-only trial in pke. `cd ~/Development/pke && agy -p "List the instruction files you loaded for this repo. Do not edit anything."` Improvement: record what it loaded.
4. Shared skills layout in llm_settings. Create `.agents/skills/<name>/SKILL.md` (real copy of one skill you use daily), then link it: `mkdir -p .claude/skills && ln -s ../../.agents/skills/<name> .claude/skills/<name>` (or mirror with a copy script). In agy run `/skills reload`. Confirm both tools list and trigger the skill. Improvement: commit the layout plus a one-line check script.
5. Instruction check in pke. In each tool ask: "Quote the first line of the project rules you loaded." Then test: does Claude Code load AGENTS.md, and does agy load CLAUDE.md? Record yes or no for each. Improvement: make the single source of truth explicit (AGENTS.md or CLAUDE.md) and have the other file point to it only if the test passes.
6. Hook fail-open proof in llm_settings. Convert one real hook from `.claude/settings.json` into `.agents/hooks.json` (event `PreToolUse`, type `command`). Make it fail on purpose (non-zero exit, or a missing binary). Run the same action in agy and in Claude Code and write down whether each proceeds. Improvement: add a note or a wrapper so a failing guard is visible.
7. Permissions and sandbox in agentshroud. Run `/permissions`, check the mode, add one deny rule for something that must never run, then confirm it fires. Check whether the sandbox is on (`agy --sandbox` or `agy --mode=auto`) and test that a command is really confined. Improvement: commit the deny rule.
8. Measure startup context. Fresh session in the same repo in both tools; run `/context` in agy and use your usual context view in Claude Code. Write the two numbers side by side. Improvement: trim one oversized skill description or instruction block.

Block 1 exit criterion: one skills and instructions layout that works in both Claude Code and Antigravity CLI.

## Sources (all seen 2026-12-31 unless noted)

- https://antigravity.google/docs/getting-started/ (platform, surfaces, nav)
- https://antigravity.google/docs/cli/install (install, auth, login commands, flags)
- https://antigravity.google/docs/business/authentication/ (Workspace, Team, Enterprise, Cloud project; IDE personal only)
- https://antigravity.google/docs/cli/gcli-migration/ (Gemini CLI migration; no date on page)
- https://github.com/google-gemini/gemini-cli (readme notice, June 18, 2026)
- https://antigravity.google/docs/customization-discovery/ (AGENTS.md, GEMINI.md, `.agents/`, precedence)
- https://antigravity.google/docs/skills/ (SKILL.md, Agent Skills standard)
- https://antigravity.google/docs/subagents/
- https://antigravity.google/docs/mcp/
- https://antigravity.google/docs/hooks/ (six events, fail open)
- https://antigravity.google/docs/permissions/
- https://antigravity.google/docs/sandbox/
- https://antigravity.google/docs/models/
- https://antigravity.google/docs/plans/
- https://antigravity.google/docs/changelog/ (v1.6.7 dated December 31, 2026)

## Not verified

- The macOS/Linux install one-liner and any Homebrew, winget or Chocolatey package names (only third-party pages showed them).
- Prices and numeric rate limits (the plans page gives none; the separate pricing page was not read).
- A real launch date (the changelog's v1.0.0 entry dated January 1, 2026 is empty and conflicts with the June 2026 handover).
- Whether agy reads CLAUDE.md (not documented), and whether Claude Code reads AGENTS.md or follows symlinked skills (no source gathered; test it).
- Second half of the changelog page, the CLI reference page and the headless-mode page were not read.
- Nothing here was run; all statements are per the official docs. Third-party guides were not used.

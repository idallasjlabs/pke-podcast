# Mastery Plan, Episode 4: One Instructions File, and Loading Tools on Demand

## Summary
- AGENTS.md is an open, plain-Markdown format for agent instructions (site: agents.md; stewarded by the Agentic AI Foundation under the Linux Foundation, per the site). Claude Code reads it directly only when no CLAUDE.md exists in or above the working directory (v2.1.277+); otherwise put `@AGENTS.md` in CLAUDE.md.
- Antigravity CLI reads AGENTS.md and GEMINI.md, cumulatively, from the start folder up to the repository root, with a 24,000-byte per-file and 20,000-token shared budget (per its docs).
- Layering (docs plus host judgment): instructions for every-session facts (target under 200 lines), skills for occasional procedures, hooks for anything that must be enforced.
- Code execution with MCP (Anthropic, 2025-11-04) and Code Mode (Cloudflare, about 2025-09-26) present tools as code so definitions and intermediate results stay out of context; VENDOR-REPORTED example: 150,000 to 2,000 tokens (98.7%).
- Claude Code tool search defers MCP tool definitions by default (names only at start); it addresses definition bloat, not result bloat. When it beats a CLI plus skill is your measurement.

## Exercises (run on your Mac, in pke, llm_settings and agentshroud)

Block 1 tie-in: (a) one skills and instructions layout working in both Claude Code and Antigravity CLI; (b) an audit of every MCP server (keep, replace by CLI plus skill, or drop) with context tokens before and after. Knowledge-check point 1: the harness matters as much as the model. Point 2: load tools on demand, and know when MCP is still right.

### 1. One shared AGENTS.md, imported by CLAUDE.md
1. In llm_settings: `claude --version` (need 2.1.277 or later for direct AGENTS.md reading).
2. Move the shared rules into `AGENTS.md`. Make `CLAUDE.md` start with the line `@AGENTS.md`, then only Claude-specific lines.
3. Fresh `claude` session: ask "quote the first line of AGENTS.md without opening any file", then run `/context` and note the total.
4. Open the same repo with the Antigravity CLI (`agy`), ask the same question, and record what it loaded. If you also keep a GEMINI.md, check whether the text appears twice.
5. Check any `@` import you put in AGENTS.md: Antigravity's include syntax is `@[label](path)`, so test, do not assume.
- Improvement: delete duplicated rule text from every other instruction file; one source of truth.

### 2. Move a procedure from instructions into a skill, and measure
1. In pke, fresh session, `/context`, note total. Count lines: `wc -l CLAUDE.md` (target under 200).
2. Move one multi-step procedure into `.claude/skills/<name>/SKILL.md` with a sharp `description`; leave a one-line pointer.
3. Fresh session, `/context`, note total. Run `/doctor prompt-audit` (v2.1.283+) and read the findings without applying blindly.
- Improvement: one table of before/after totals in llm_settings.

### 3. MCP audit: CLI plus skill versus server
1. `claude mcp list`; mark servers exposing many tools.
2. Pick one with a CLI equivalent (ticket CLI, GitHub CLI, AWS CLI). Record `/context` total at session start (tool search on, the default).
3. Remove the server (`claude mcp remove <name>`), add a skill telling Claude which CLI commands to run, record the total again.
4. Once, run `ENABLE_TOOL_SEARCH=false claude`, record `/context`, to see what the default saves.
- Improvement: decide keep, replace or drop for every server; record three numbers per server you test.

### 4. A tiny code-mode style script
1. Pick one repeated task chaining several tools with bulky output (for example open tickets, matched to pull requests, mismatches flagged).
2. Write one script that calls your CLIs, filters in code, and prints at most 20 lines. Read-only, with a timeout, credentials only in your shell.
3. Run the task once through the script and once with direct tool calls; compare `/context` totals. Label both as your own measurements.
- Improvement: keep the script in llm_settings with a skill that calls it.

### 5. Does Antigravity find your skills folder?
1. Record one line describing your layout (AGENTS.md shared, CLAUDE.md importing it, skills folder).
2. In Antigravity CLI, test whether it finds the same skill. Log found or not found, by your own test.

## Sources (all seen 2026-12-31)
- https://agents.md/ (undated; stewardship statement and tool list are the site's own claims)
- https://code.claude.com/docs/en/memory (undated; AGENTS.md section, imports, size guidance, v2.1.277 / v2.1.281 / v2.1.283 notes)
- https://code.claude.com/docs/en/mcp (undated; "Scale with MCP tool search", `ENABLE_TOOL_SEARCH`, `alwaysLoad`)
- https://antigravity.google/docs/rules.md (undated; AGENTS.md, GEMINI.md, CLI rule resolution, size limits, `@[label](path)` include)
- https://www.anthropic.com/engineering/code-execution-with-mcp (published 2025-11-04)
- https://blog.cloudflare.com/code-mode/ (page structured data 2025-09-26; later modified date not reconciled)

## Not verified
- Whether Antigravity CLI finds skills in the same folder as Claude Code; how it treats a Claude-style `@` import in a shared file.
- Any AGENTS.md versus GEMINI.md precedence rule (only a third-party blog claimed one; not used).
- Which other tools read which file beyond the agents.md site's own list; the contents of the agents.md GitHub repository (not read).
- Methodology behind the 150,000 to 2,000 token example; any independent figure for either vendor; Cloudflare reported no token numbers.
- Exact Cloudflare publication date and current status of its loader beta.
- The comparison of tool search with code execution, and the keep/replace advice: host judgment, no vendor document compares them.
- What `/context` breaks down per tool or per skill.
- Pages were fetched through a summarizing tool; the memory page was read in full from a saved copy, the MCP page's tool-search section likewise, but the first 100,000 characters of the MCP page were only summarized.

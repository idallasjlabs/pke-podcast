# Mastery Plan, Episode 6: The MCP Audit, Keep, Replace with CLI Plus Skill, or Drop

## Summary
- Claude Code defers MCP tool definitions by default (tool names and server instructions only at session start), so the audit is about credentials, write power, duplicates and unattended jobs as much as tokens.
- Six groups audited from primary docs: Macuse (local macOS MCP server), the built-in Artifacts server, twg CLI vs Atlassian remote MCP server, AWS CLI vs the AWS API MCP server (README says it is superseded by the official AWS MCP Server), gh vs the GitHub MCP server, and the Easel chart plugin (no primary doc found).
- Comparison: MCP deferral, skills loaded by description, hooks; Anthropic's "Code execution with MCP" (2025-11-04) example 150,000 to 2,000 tokens (98.7%) is VENDOR-REPORTED.
- MCP stays right for authenticated live systems (OAuth), remote shared servers, and local capabilities with no CLI; for text from a CLI you trust, a skill is the cheaper default (host judgment).
- Unattended `claude -p` jobs should name their own servers with `--mcp-config` and `--strict-mcp-config` (the rule is from the engineer's own repo instructions, not verified in a vendor doc).

## Exercises (run on your Mac)

Block 1 tie-in: exit criterion "audit of every MCP server (keep, replace by CLI plus skill, or drop) with context tokens before and after". Knowledge-check point 1: the harness matters as much as the model. Point 2: load tools on demand, and know when MCP is still right.

### 1. Build the MCP audit table
1. `claude mcp list` and copy every server name and status.
2. Fresh session, no prompt, run `/context` and note the total.
3. Make a table: server | group | tools | auth method | write tools | tokens at start | verdict.
4. Repeat step 2 with `ENABLE_TOOL_SEARCH=false claude` and note the total (what the default saves). Record the total; the per-server breakdown of `/context` is not verified.
- Improvement: save the table in your settings repo and date it.

### 2. Decide keep, replace or drop for the six groups
1. For Macuse, Artifacts, Atlassian (twg and MCP), AWS (CLI and MCP), GitHub (gh and MCP), Easel chart plugin: write the verdict and one sentence of reason.
2. Use four questions: cost at start; what it can do (write tools); how it authenticates; is there a simpler path.
3. Suggested defaults from the episode (host judgment): Macuse keep with deny rules; Artifacts keep; one Atlassian path; deprecated AWS API server drop; GitHub reads to gh; chart plugin undecided until its manifest is read.
- Improvement: one documented path per system.

### 3. Replace one server with CLI plus skill
1. `/context`, note the total with the GitHub MCP server connected.
2. `claude mcp remove <github-server-name>`.
3. Create `.claude/skills/gh-read/SKILL.md`: a description that starts with the key use case ("read pull requests, issues and checks with gh"), five exact `gh` commands using `--json`, and the rule: never merge or delete without explicit instruction.
4. Fresh session, `/context`, note the total; ask for the status of an open pull request and confirm the skill was used.
5. Label both totals as your own measurements.
- Improvement: remove the deprecated AWS API server and any duplicate GitHub or Atlassian server in the same pass.

### 4. Scopes and least privilege
1. For each kept server write: credential, who issued it, scope, where stored.
2. GitHub: compare the token to the README's documented minimum scopes (repo, read:packages, read:org); where possible use read-only mode and a narrow toolset.
3. AWS: confirm the profile and that its policy does not allow deletes you do not need.
4. Atlassian: check which sites you selected at sign-in.
5. Macuse: System Settings, Privacy and Security: list apps with Accessibility and Full Disk Access; revoke unused ones. Deny unused Macuse tools in permission rules.
6. Where read-only mode exists, switch it on and confirm a write tool is skipped.
- Improvement: one line per server in the audit table naming its scope.

### 5. Unattended jobs name their own servers
1. List launchd jobs and cron lines that run `claude -p`.
2. Each should pass `--mcp-config <file>` naming only the servers it needs, plus `--strict-mcp-config`.
3. Run one by hand and check no other server connects. Note the documented exception: the built-in claude-artifacts server can still load unless artifacts are turned off.
- Improvement: fix the job's command line, not the global config.

## Sources (all seen 2026-12-31)
- https://code.claude.com/docs/en/mcp (undated; tool search, `ENABLE_TOOL_SEARCH`, scopes, OAuth, `claude mcp` commands, -p behaviour, security warning)
- https://code.claude.com/docs/en/cli-reference (undated; `--mcp-config`, `--strict-mcp-config`, built-in claude-artifacts server)
- https://code.claude.com/docs/en/skills (undated; descriptions load at start, body on invocation, 1,536-character cap)
- https://code.claude.com/docs/en/artifacts (undated; Artifact tool, privacy, limits, connectors, how to disable)
- https://code.claude.com/docs/en/plugins-reference (undated; plugin components, namespacing, name rules)
- https://code.claude.com/docs/en/plugins/mods/reference.md (undated; what a mod is)
- https://www.anthropic.com/engineering/code-execution-with-mcp (published 2025-11-04; 98.7% is vendor-reported)
- https://macuse.app/ and https://macuse.app/docs (undated; permissions, privacy statements)
- https://developer.atlassian.com/platform/teamwork-graph/twg-cli/ (undated)
- https://developer.atlassian.com/cloud/twg-cli/agents/skills/ (undated)
- https://support.atlassian.com/atlassian-rovo-mcp-server/docs/getting-started-with-the-atlassian-remote-mcp-server/ (undated)
- https://github.com/awslabs/mcp/tree/main/src/aws-api-mcp-server (README, undated; supersession notice, security notes, Apache-2.0)
- https://docs.aws.amazon.com/aws-mcp/latest/userguide/mcp-server.html and https://aws.amazon.com/about-aws/whats-new/2026/05/aws-mcp-server/ (seen only as search results, not read in full: GA 2026-05-06, IAM SigV4, AWS CLI 2.32.0 or later)
- https://cli.github.com/manual/ (undated)
- https://github.com/github/github-mcp-server (README, undated; first 100,000 of 146,331 characters read)

## Not verified
- Macuse: license terms, whether it is open source, how its access token works (the pages read did not say).
- Built-in claude-artifacts server: individual tool names and token cost (it timed out in the research session).
- twg: beta status (from a search snippet only) and authentication details (guide not read).
- Full tool lists of the Atlassian server and the AWS MCP Server; any token comparison of either with its CLI.
- GitHub MCP README beyond the first 100,000 characters (lockdown mode, dynamic toolsets); the `gh` manual page said nothing on token scopes.
- Easel chart plugin: no primary documentation found; the statement that it is registered by a plugin named cc-plugin-easel comes from the running session's own server instructions, not a document. How a plugin registers a tool (type declarations on GitHub not read). Not the website easel.sh.
- Methodology behind the 150,000 to 2,000 token example; any independent figure.
- What `/context` breaks down per server.
- The scheduled-job rule is from the engineer's own repository instructions, not a vendor document.
- All keep/replace/drop verdicts and the "CLI plus skill is the cheaper default" claim are host judgment; no vendor document compares them.
- Pages were fetched through a summarizing tool; the MCP and CLI reference pages were partly read from saved copies, and some figures (for example the AWS GA date) came through search summaries.

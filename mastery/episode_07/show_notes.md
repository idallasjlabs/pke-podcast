# Mastery Plan, Episode 7: The Agent Protocol Map (MCP, ACP, AG-UI, A2A) and Where Skills Sit

## Summary
- MCP (Model Context Protocol) is agent-to-tool: current spec version 2026-07-28, transports stdio and Streamable HTTP, optional OAuth 2.1 (draft) authorization for HTTP only; the spec says tool annotations are untrusted unless from a trusted server.
- ACP is two things: the Agent Client Protocol (editor to coding agent; JSON-RPC over stdio for local agents; stable protocol version 1; Hermes Agent and OpenClaw are on its agent list) and IBM's Agent Communication Protocol, which per the Linux Foundation post (2025-08-29) merged into A2A and is no longer a separate target.
- A2A (Agent2Agent) is agent-to-agent: spec 1.0.0, Linux Foundation project, Agent Card at a well-known path, security schemes declared in the card, optional signed cards.
- AG-UI (Agent-User Interaction) is agent-to-user-interface: created by CopilotKit, MIT, described as 1.0 stable with 31 events; no authentication guidance in the pages read. OpenBot's own pages mention AG-UI and MCP only.
- Skills are not a wire protocol (a folder with SKILL.md); an official MCP extension can serve them. A proxy can stand on HTTP-based MCP, A2A and AG-UI, but not on stdio MCP or local ACP at the network level (host judgment).

## One-minute map

| Layer | Protocol | Maintainer / governance (as stated) | Version seen | In your tools |
|---|---|---|---|---|
| Agent to tool | MCP | LF Projects series; lead and core maintainers; Apache-2.0 | 2026-07-28 (current) | Claude Code: yes (stdio, HTTP, SSE deprecated, WebSocket). Antigravity CLI: yes (stdio, Streamable HTTP only) |
| Editor to agent | ACP (Agent Client Protocol) | Governance and maintainer files exist, not read; Apache-2.0 | protocol version 1 | Hermes Agent and OpenClaw listed as ACP agents; Claude Code not listed by name; Antigravity CLI not confirmed |
| Agent to user interface | AG-UI | CopilotKit; MIT | 1.0 (per README) | OpenBot (own pages) |
| Agent to agent | A2A | Linux Foundation; banner says part of the Agentic AI Foundation; Apache-2.0 | 1.0.0 | Not confirmed in any of your tools |
| Agent to agent (old) | IBM Agent Communication Protocol | merged into A2A (2025-08-29) | n/a | n/a |
| Instructions, not wire | Agent Skills | originally Anthropic, released as open standard | n/a | Claude Code skills; MCP Skills extension (SEP-2640, Final, host support still being implemented) |

## Exercises (run on your Mac)

Block 1 tie-in: knowledge-check point 9 (protocol map: MCP, ACP, AG-UI, A2A and where skills sit) and point 7 (chokepoints a proxy must cover and what cannot be proxied).

### 1. Draw your own protocol map
1. `claude mcp list` and copy every server, transport and status.
2. `agy mcp list` and copy the same.
3. Read the config files: Claude Code project and user MCP config; Antigravity `~/.gemini/config/mcp_config.json` and the workspace `.agents/mcp_config.json`.
4. Make a table: tool | protocol | direction | transport | who launches it. Add your editor and the local agents (Hermes, OpenClaw, OpenBot). Mark each cell confirmed or unknown; mark ACP or A2A only if that tool's own documentation says so.
- Improvement: save the table in your settings repo and date it.

### 2. One page: what the proxy can see
1. Rows: MCP over stdio, MCP over HTTP, ACP (local), A2A, AG-UI, skills.
2. Columns: network-visible yes/no | what is visible | credentials that pass | what cannot be trusted.
3. Fill only from the sources below; write "guess" where you are guessing (episode judgment: stdio and local ACP have no network hop; HTTP-based MCP, A2A and AG-UI do).
4. Add the rule: never use a tool's own read-only or destructive annotation as a permission decision (the MCP tools page says annotations are untrusted unless the server is trusted).
- Improvement: put the rule in the proxy's design notes.

### 3. Record one MCP server's auth flow
1. Pick one remote MCP server you use. `claude mcp get <name>` for its transport and URL.
2. In a session run `/mcp` and note its status. Record: how you signed in, which authorization server issued the token, scopes granted, where the token is stored.
3. `claude mcp logout <name>`, confirm `/mcp` shows it needs authentication, then `claude mcp login <name>`.
4. Compare with the spec flow: 401 with resource metadata, authorization server discovery, client registration, PKCE, resource parameter, Bearer header on every request.
- Improvement: write one line per remote server in the audit table naming issuer, scope and token location.

### 4. Check agent cards and AG-UI endpoints
1. For Hermes, OpenClaw and OpenBot, search each project's own documentation for: agent card, A2A, AG-UI, ACP.
2. Record "found (page)" or "not documented" per protocol.
3. For anything found, fetch the card or endpoint on your own machine and save the response.
4. Do not infer one protocol from another.
- Improvement: add the result as a column in the protocol map before the March proxy work.

## Sources (all seen 2026-12-31)
- https://modelcontextprotocol.io/specification/latest (spec overview, security principles)
- https://modelcontextprotocol.io/specification/versioning (current version 2026-07-28)
- https://modelcontextprotocol.io/specification/2026-07-28/basic/transports.md (stdio, Streamable HTTP, header mirroring)
- https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization.md (optional; stdio should use environment; OAuth 2.1 draft, RFC 9728, PKCE, resource parameter, no token passthrough)
- https://modelcontextprotocol.io/specification/2026-07-28/server/tools.md (human in the loop; annotations untrusted; x-mcp-header warning)
- https://modelcontextprotocol.io/community/governance (LF Projects series, maintainers, Apache-2.0)
- https://modelcontextprotocol.io/extensions/skills/overview.md (Skills over MCP, SEP-2640 Final)
- https://agentclientprotocol.com/overview/introduction, /overview/clients, /overview/agents (editors and agents lists, transports)
- https://github.com/agentclientprotocol/agent-client-protocol (protocol version 1, Apache-2.0, SDKs; governance files linked, not read)
- https://hermes-agent.nousresearch.com/docs/user-guide/features/acp (seen only as a search result summary)
- https://docs.openclaw.ai/cli/acp.md (seen only as search results, partly mirrors)
- https://lfaidata.foundation/?p=7689 (2025-08-29: ACP merging with A2A)
- https://research.ibm.com/projects/agent-communication-protocol (banner: ACP now part of A2A)
- https://a2a-protocol.org/latest/ and https://a2a-protocol.org/latest/specification/ (1.0.0, bindings, Agent Card, security schemes, signed cards; first 200,000 of 257,811 characters read)
- https://a2a-protocol.org/latest/topics/a2a-and-mcp/ (A2A and MCP complementary)
- https://github.com/a2aproject/A2A (Linux Foundation, Apache-2.0, Agentic AI Foundation logo)
- https://docs.ag-ui.com/introduction and https://github.com/ag-ui-protocol/ag-ui (CopilotKit, MIT, 1.0, 31 events; adoption claim VENDOR-REPORTED)
- https://open.bot/ and https://raw.githubusercontent.com/CopilotKit/OpenBot/main/README.md (AG-UI, MCP, MIT code, gateway and policy claims VENDOR-REPORTED, local Intelligence setup is a preview)
- https://agentskills.io/home (skills format, progressive disclosure, originated at Anthropic)
- https://code.claude.com/docs/en/mcp (transports, OAuth, login and logout; first 100,000 of 196,000 characters read)
- https://code.claude.com/docs/en/skills (seen for episode 6; descriptions at start, body on invocation)
- https://www.antigravity.google/docs/cli/mcp (agy mcp subcommands, config paths, Streamable HTTP only, OAuth with PKCE; ACP not mentioned in the CLI section)

## Not verified
- Who maintains and governs the Agent Client Protocol (maintainer and governance files not read; the introduction names no maintainer).
- Whether Claude Code or Antigravity CLI speaks ACP (Claude Code is not listed by name; the Claude Agent SDK adapter is).
- A2A 1.0.0 release date; the last part of the A2A specification (including Appendix B on MCP, section 13 and section 14.3).
- Whether IBM's ACP repository is archived (only a third-party write-up said so).
- AG-UI 1.0 release date, any governance statement, and any authentication guidance; the adoption claim and the 1.0 "frozen" description are from the project's own README.
- OpenBot launch date and maturity label (only third-party pages gave them); OpenBot's security claims were not tested.
- Whether Hermes, OpenClaw or OpenBot expose an A2A agent card or an AG-UI endpoint.
- Whether Claude Code can act as an MCP server (not in the part of the page read).
- Hermes and OpenClaw ACP details came from search summaries and mirrors, not fetched pages.
- All statements about where a proxy can and cannot stand are host judgment built on the specs; none was tested.

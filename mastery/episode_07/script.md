[HOST]: Welcome to Mastery Plan. This is episode seven: The agent protocol map, MCP, ACP, AG-UI, A2A, and where skills sit. I'm your host, and with me again is the expert who does the reading. This episode is for an engineer who runs Claude Code daily on one Mac, also uses the Antigravity command line tool, and will put local agents behind his own security proxy in March. The job is to draw one map of which protocol connects what, and mark where a proxy can and cannot stand.

[EXPERT]: Same ground rules. Everything comes from primary sources: each protocol's own specification or documentation site, its own repository, and the Claude Code and Antigravity documentation, all read on December thirty-first, twenty twenty-six. When a project reports something about its own adoption, I say vendor-reported. Where I found no primary source, I leave it out and list it at the end as not verified. And one warning up front: the acronym ACP names two different things, and I will separate them first.

[HOST]: Start with the one that is not controversial. Model Context Protocol.

[EXPERT]: Model Context Protocol, MCP, is the layer between an agent and its tools and data. The specification's versioning page says the current protocol version is twenty twenty-six, July twenty-eighth. Versions are dates, and the date moves only when a backwards incompatible change lands. The specification says it uses JSON-RPC, JavaScript Object Notation remote procedure call, version two point zero, between hosts, clients and servers. Servers offer resources, prompts and tools; clients can offer elicitation, which is a server asking the user for more input. Optional extensions include tasks, MCP Apps, and a Skills extension, which I will come back to.

[HOST]: What changed in this revision that a person running servers would notice?

[EXPERT]: The transports page describes the new shape. The earlier revisions had a connection-scoped session with an initialize handshake, and servers could send their own requests. The current revision says requests are stateless and self-contained, every request carries its protocol version and client capabilities in the message body, and servers do not initiate requests. The versioning page describes a fallback for handshake-based revisions, twenty twenty-five, November twenty-fifth and earlier, so expect older servers to behave differently.

[HOST]: Transports?

[EXPERT]: Two standard ones. Stdio: newline-delimited messages over the standard streams of a subprocess the client launches. And Streamable HTTP, where each message is an HTTP POST to a single endpoint and the reply arrives as a JSON object or a request-scoped event stream. Custom transports are allowed. Claude Code's documentation adds its own list: HTTP is recommended for remote servers, the server-sent-events transport is deprecated, stdio is for local processes, and there is a WebSocket option with no OAuth. The Antigravity command line documentation is stricter: remote servers must use Streamable HTTP, and it says the legacy server-sent-events transport is not supported.

[HOST]: Auth?

[EXPERT]: The authorization section is optional, and it applies to HTTP transports. For stdio, the specification says implementations should not follow it and should take credentials from the environment instead. When an HTTP server does require authorization, the server is an OAuth two point one resource server, the client is an OAuth client, and a separate authorization server issues tokens. OAuth two point one is cited as an Internet draft, not a final standard. The flow: the client calls without a token, gets a four-oh-one with a header pointing at the server's protected resource metadata, discovers the authorization server, registers using a client identifier metadata document, pre-registration or dynamic client registration, which the spec now marks deprecated, then runs a browser authorization code flow with PKCE, Proof Key for Code Exchange, and a resource parameter naming the server. Tokens go in the Authorization header on every request, never in the query string. Servers must only accept tokens issued for them, and must not accept or transit any other tokens. Claude Code documents running that flow with the mcp command in a session or a login command from the shell; Antigravity documents the same automatic OAuth with PKCE and stores tokens in a file under its own config folder.

[HOST]: And the tools themselves, what does the spec say about trusting them?

[EXPERT]: Two statements matter for a proxy. First, the tools page says there should always be a human in the loop with the ability to deny tool invocations, and that clients must consider tool annotations, such as the read-only hint, to be untrusted unless they come from trusted servers. So a tool claiming it is read-only is not evidence. Second, the overview says MCP itself cannot enforce its security principles at the protocol level; it lists what implementors should build. Governance: the project is a series of LF Projects, with lead maintainers, core maintainers and a steering group; contributions are under Apache two point zero.

[HOST]: Now the confusing acronym. ACP number one.

[EXPERT]: The Agent Client Protocol connects a code editor to a coding agent. Its introduction says it is similar to what the Language Server Protocol did for language servers: an agent that implements it works with any compatible editor. Local agents run as subprocesses of the editor and speak JSON-RPC over stdio. Remote agents over HTTP or WebSocket are described as a work in progress. The repository says the current stable protocol version is one, the license is Apache two point zero, and it has official software development kits for Kotlin, Java, Python, Rust and TypeScript. The repository links governance and maintainer files, but I could not read their contents, so I cannot say who governs it. That is on the not verified list.

[HOST]: Which editors and agents?

[EXPERT]: The project's own client page lists editors including Zed, JetBrains, Visual Studio Code, Neovim, Emacs, Sublime Text and Visual Studio. Its agents page lists sixty-one agents, including Gemini CLI launched with an ACP flag, Codex CLI, GitHub Copilot CLI, Cursor, Goose, and two from your list: Hermes Agent and OpenClaw. For Claude, the page lists the Claude Agent SDK, linked to an adapter, not Claude Code by that name. For Antigravity, the CLI documentation I read never mentions ACP; the term appears only in the site navigation under editor extensions. So I cannot tell you either tool speaks ACP.

[HOST]: What do the local agents' own docs say?

[EXPERT]: Hermes' documentation, which I saw only through a search summary, says you start it in ACP mode with a command, that the editor setup covers Visual Studio Code and Zed, and that stdout must stay clean because the editor reads it as the transport. OpenClaw's documentation, seen through search results that included mirrors, describes an ACP bridge over stdio that forwards prompts to its Gateway over WebSocket, and says per-session MCP servers are not supported in bridge mode. Treat both as less certain than the project pages.

[HOST]: ACP number two.

[EXPERT]: IBM's Agent Communication Protocol was an agent-to-agent protocol. It is not the editor one. The Linux Foundation post, dated August twenty-ninth, twenty twenty-five, says it is merging with A2A, the ACP team will wind down active development and contribute to A2A, and migration paths will be provided. IBM's own research page now carries a banner saying ACP is now part of A2A under the Linux Foundation. So say it plainly: IBM's ACP is merged and no longer a separate target. Whether its repository is archived I only saw in a third-party write-up, so I leave that out.

[HOST]: A2A, then.

[EXPERT]: Agent2Agent, A2A, is the layer between agents, across team or organizational boundaries. The project's page describes it as an open protocol for communication and interoperability between opaque agentic applications: they collaborate without sharing internal memory, tools or logic. The specification page lists version one point zero point zero as the latest released version, and says clients must send a version header. I could not find a release date for it. Governance: the repository describes an open source project under the Linux Foundation, contributed by Google, Apache two point zero licensed; it also shows a banner saying it is part of the Agentic AI Foundation, and the documentation site footer credits the Linux Foundation.
[HOST]: How does it talk, and how does it authenticate?

[EXPERT]: The specification defines three bindings: JSON-RPC, gRPC, and HTTP plus JSON, with a Protocol Buffers file as the normative data model. The core object is the Agent Card, a JSON document published by an agent describing its identity, capabilities, skills, endpoint and authentication requirements. The spec says clients can fetch it from the well-known path ending in agent-card dot json on the server's domain. Security schemes in the card cover API key, HTTP authentication, OAuth two point zero, OpenID Connect and mutual TLS. Cards can be signed with JSON Web Signatures, and clients should verify a signature before trusting a card. Production use must be encrypted, the server must authenticate every request, and entering an auth-required task state does not itself authorize anything. Push notifications use plain HTTP webhooks. The A2A project's own page says MCP and A2A are complementary: MCP connects each agent to its tools, A2A connects agents to each other.

[HOST]: AG-UI.

[EXPERT]: The Agent-User Interaction protocol, AG-UI, is the layer between an agent backend and a user-facing application. Its documentation calls it an open, event-based protocol, built on HTTP and WebSockets, born from a partnership between CopilotKit and two agent frameworks. The repository lives in its own organization, is MIT licensed, and says AG-UI is created by CopilotKit and developed in the open. It describes version one point zero as stable, with thirty-one event types in eight families: runs and steps, text messages, tool calls, state, reasoning, activity, subagents, and passthrough. Its transports are HTTP with server-sent events, and a binary HTTP binding with Protocol Buffers. The same page says several large vendors have adopted it. VENDOR-REPORTED; I did not check any of them. And the documentation I read says nothing about authentication or authorization. I found no statement of independent governance, so assume CopilotKit steers it, unless you find otherwise.

[HOST]: And the OpenBot item in his plan?

[EXPERT]: Only what its own pages say. The site open dot bot describes a self-hostable or cloud platform for AI coworkers from CopilotKit, with MIT-licensed code, and says existing agents connect through AG-UI and internal tools through MCP. The repository readme says the same: any AG-UI endpoint can be a custom bot, MCP servers are supported, and it says nothing about A2A or ACP. On security the readme describes a gateway that is the only path for bot browser and file actions, with policy checks and audit records, policies that fail closed, containers bound to loopback with per-container tokens. VENDOR-REPORTED, I did not test it. It says a separate memory and governance service has its own license, and that the local setup of that service is a preview for macOS, not a production installation. I could not source a launch date or maturity label from the project itself.

[HOST]: Now skills. Are they a fifth protocol?

[EXPERT]: No. The Agent Skills site defines a skill as a folder with a SKILL dot md file holding a name, a description and instructions, optionally with scripts and reference files. Agents load only name and description at startup, the full instructions on activation, and bundled files as needed. It says the format was originally developed by Anthropic and released as an open standard. There is no wire format, no transport, no authentication: it is a file layout and a loading convention. The Claude Code documentation, as read for episode six, says skill descriptions load at start and the body only when invoked. So a skill tells an agent how to do something; MCP, A2A, AG-UI and ACP move messages between parties.

[HOST]: But they do touch.

[EXPERT]: There is an official MCP extension for skills. A server can list skills and serve them through the resources mechanism, and the extension's proposal is marked final, but its own page says software development kit and host support is still being implemented. It adds rules a proxy cares about: hosts must treat skill content as untrusted input, must verify each file's digest against a manifest, and must get explicit per-skill approval for permission grants such as allowed tools. That is a protocol carrying skills, not skills becoming a protocol.

[HOST]: Give me the one-minute map.

[EXPERT]: Four lines and a footnote. Agent to tool: MCP. Claude Code and Antigravity both speak it, over stdio or Streamable HTTP, with OAuth for remote servers. Editor to agent: ACP, the Agent Client Protocol; your local agents Hermes and OpenClaw are listed as ACP agents, and Claude Code and Antigravity are not confirmed. Agent to user interface: AG-UI, which OpenBot uses. Agent to agent: A2A, with IBM's ACP merged into it. Footnote: skills sit beside all of them as files that tell an agent how to behave. What each does not cover: MCP does not enforce its own safety rules; ACP does not do agent-to-agent or tool access; AG-UI says nothing about authentication in the pages I read; A2A does not expose a peer's internals by design, which means you cannot inspect what the other agent does, only what it sends.

[HOST]: The security note. Where can a proxy stand?

[EXPERT]: Only what the specifications document, plus clearly labeled judgment. MCP over Streamable HTTP: it is plain HTTP posts, so a proxy can sit in the path. The spec says the transport mirrors selected fields into headers so that intermediaries can route and inspect requests without parsing the body, but the body remains the source of truth, so a proxy that decides on headers alone is trusting a mirror. Tool arguments can be mirrored too, and the spec warns that those headers are visible to intermediaries, so sensitive values should not be put there. A proxy sees authorization headers on every request. Judgment: that makes it a token-holding position, and the spec says servers must accept only tokens issued for them and must not transit other tokens, so a proxy that swaps or forwards tokens needs care. MCP over stdio: there is no network hop; the client launches a subprocess and talks through its pipes. A network proxy cannot see it. You would have to wrap the launch command, and the spec has nothing on that. Judgment.

[HOST]: And what about the annotations caveat?

[EXPERT]: A proxy cannot trust a server's own read-only or destructive hint, because the spec says clients must treat annotations as untrusted. A policy that allows calls because the annotation says read-only is the exact mistake the spec warns about. Decide by tool name and arguments, from your own allow list. For A2A: it runs over HTTP, gRPC or JSON-RPC with TLS required in production, so a proxy can stand at the boundary and see the agent card fetch, the credentials declared in the card, and each task message. It can check a card's signature if keys are available. It cannot see inside the remote agent. And card contents are claims published by the remote party. For AG-UI: the documentation I read says events flow over HTTP with server-sent events or a binary form, so a proxy can see them, but I found no authentication model to enforce. For ACP: local ACP is stdio between the editor and a subprocess, so there is nothing to proxy at the network level; remote ACP is described as unfinished. For skills: they are files on disk, so a proxy sees nothing, except when served over the MCP extension.

[HOST]: Homework. Exercise one: draw your own map.

[EXPERT]: Run the Claude Code list command for MCP servers and the Antigravity equivalent, and copy every server with its transport. Then open the config files: the Claude Code project and user config, and for Antigravity the global file under its dot gemini config folder and the workspace file under its dot agents folder. Write one table: tool, protocol, direction, transport, who launches it. Add your editor and local agents, marking each cell confirmed or unknown. Only mark ACP or A2A if the tool's own documentation says so.

[HOST]: Exercise two: what can the proxy see?

[EXPERT]: Make a one-page table with protocol boundaries as rows: MCP over stdio, MCP over HTTP, ACP, A2A, AG-UI, skills. Columns: network visible yes or no, what is visible, what credentials pass, what cannot be trusted. Fill it only from this episode's sources. Where you are guessing, write guess. This is knowledge-check point seven: chokepoints a proxy must cover, and what cannot be proxied.

[HOST]: Exercise three: one auth flow.

[EXPERT]: Pick one remote MCP server you actually use. Record its transport, how you signed in, which authorization server issued the token, what scopes you granted, and where the token is stored. Use the sign-out command, confirm the server then shows as needing authentication, and sign back in. Compare what you see with the spec's flow: discovery, registration, PKCE, resource parameter.

[HOST]: Exercise four: agent cards and endpoints.

[EXPERT]: For each local agent, Hermes, OpenClaw and OpenBot, search its own documentation for the words agent card, A2A, AG-UI and ACP. Write found, with the page, or not documented. For anything found, fetch the card or endpoint on your own machine and save the response in your notes. Do not assume that a framework supporting one protocol supports another. OpenBot's own pages mention AG-UI and MCP; I found no mention there of A2A or ACP.

[HOST]: Recap, please. Exercise one: draw the protocol map from your real config, with confirmed and unknown marked. Exercise two: a one-page table of what the proxy can see at each boundary. Exercise three: record one MCP server's auth flow, including sign-out and sign-in. Exercise four: check each local agent's own documentation for an agent card or an AG-UI endpoint.

[EXPERT]: The one concrete setup improvement this week: save the protocol map and the proxy table in your settings repository, dated, and add one rule to your proxy plan: never use a tool's own read-only annotation as a permission decision. That serves knowledge-check point nine, the protocol map with skills placed, and point seven, the chokepoints.

[HOST]: Now the honesty segment. What could you not verify?

[EXPERT]: Who maintains and governs the Agent Client Protocol; the maintainer and governance files were not readable. Whether Claude Code or Antigravity speaks ACP. The release date of A2A one point zero, and the last part of the A2A specification, including its own appendix on MCP and its push-notification security section. Whether IBM's ACP repository is archived. The release date and any governance statement for AG-UI one point zero, and any authentication guidance for it. OpenBot's launch date and maturity label. Whether Hermes, OpenClaw or OpenBot expose an agent card or an AG-UI endpoint. Whether Claude Code can act as an MCP server. The Hermes and OpenClaw ACP details came from search summaries and mirrors. And every statement about where a proxy can stand is my judgment, built on the specifications, not a tested result. Everything else is in the show notes with dates.

[HOST]: That's Mastery Plan, episode seven. Draw the map, then guard the doors.

[HOST]: Welcome to Mastery Plan. This is episode zero, the trailer and overview. I'm your host, and with me is our expert.

[EXPERT]: Hello. Short version: this is a thirteen week series for one engineer on one Mac, running in the first quarter of 2027. The quarter runs from Monday the fourth of January to Friday the second of April.

[HOST]: Who is it for?

[EXPERT]: Someone who already uses Claude Code every day and wants to widen and harden their setup on purpose, not by accident. It is built around one person's real machine, one Mac, a handful of real repositories, and no company infrastructure. Every episode ends with exercises on your own setup, and each exercise ends with one concrete improvement you keep.

[HOST]: Before the plan, the ground rules. I think these matter more than the topics.

[EXPERT]: Two rules. First: if a tool has no primary source, we skip it, and we say so. Primary means the vendor's own documentation, the official repository, release notes, the official blog. A tool that I can only find in third-party blog posts does not get an episode; it gets a sentence saying I could not source it. Second: vendor benchmarks are labelled vendor reported, every time, because a number from the company that sells the product is a claim, not a measurement. And on any episode, anything I did not run myself, I will say was read from the docs, per the official docs, and I will list what I could not verify.

[HOST]: And dates?

[EXPERT]: No promises beyond one. Each episode lands before its study week. That is the whole commitment.

[HOST]: Right. Block one. Weeks one to four.

[EXPERT]: Block one is the agent harness and its interfaces. Claude Code, which you know; Antigravity CLI, the agy command from Google; herdr; Agent Skills, the open format for packaging instructions; hooks; subagents; the instruction files, AGENTS.md and CLAUDE.md; Code Mode; and MCP servers and command line tools, where MCP is the Model Context Protocol. Plus the protocols around them: MCP, ACP, AG-UI and A2A. We will expand and source each one when we reach it.

[HOST]: What does done look like for block one?

[EXPERT]: There is an exit criterion: one skills and instructions layout that works in both Claude Code and Antigravity CLI. One layout, two tools. Episode two builds the foundation for that.

[HOST]: Block two. Weeks five to eight.

[EXPERT]: Local inference. Running models on your own Mac. That means Apple's MLX framework and the servers built on top of it, custom runtimes, the models themselves, and decision models, meaning how you choose which model to run for which job. There will also be a short, honest mention of clustering several machines together. That is on hold, because of cost. It stays on the list as a watched topic, not a project.

[HOST]: So no buying hardware to follow along.

[EXPERT]: Correct. The plan assumes the Mac you have.

[HOST]: Block three. Weeks nine to twelve.

[EXPERT]: Agents behind a security proxy. Autonomous agents are useful and risky, so this block is about putting a control point between the agent and the world. We look at Hermes, OpenClaw and OpenBot, at sandboxing, at audit logging, so you can answer what did the agent actually do, and at hosted personal agents, but only as reference designs to learn from, not as things to adopt.

[HOST]: And week thirteen?

[EXPERT]: Review. Look back at the exercises, check the layout still works, and decide what to keep, drop or revisit.

[HOST]: There is also something running alongside all of this.

[EXPERT]: A weekly background track, small and steady. Obsidian for notes, DEVONthink for documents, Raycast for launching and automation, Hammerspoon for scripting the Mac, and Omarchy as a point of comparison. One small step a week, so the knowledge you collect is searchable when you need it.

[HOST]: What does an episode feel like?

[EXPERT]: A conversation like this one, for an engineer who already knows the basics. We say what the tool is, what the official sources say, where the sources stop, and then we give you exercises in order. Each exercise is a specific action on your own repositories, with a way to check that it worked, and one improvement to leave behind.

[HOST]: Why this order? Why harness first?

[EXPERT]: Because everything later depends on it. Local models are only useful if your agent tooling can call them cleanly. A security proxy is only useful if you know exactly what instructions, skills and hooks your agents are running with. So block one fixes the foundation: what the agent reads, what it may do, and what happens when a guard fails. Block two gives you a model you control. Block three wraps the whole thing in a control point you can audit. Each block uses the previous one.

[HOST]: And the first thing to do this week?

[EXPERT]: Pick your own repositories for the exercises. A pipeline repository, a settings or harness repository, and a project where security matters. Make sure your Claude Code settings and instruction files are committed, so changes are visible. And decide that you will use a personal account only for any new tool. Nothing from a work context.

[HOST]: Let me recap. Thirteen weeks, Monday the fourth of January to Friday the second of April, 2027. Block one, agent harness and interfaces. Block two, local inference. Block three, agents behind a security proxy. Week thirteen, review. A weekly background track alongside. Two rules: no primary source, we skip it and say so, and vendor benchmarks are labelled vendor reported. One promise: each episode lands before its study week.

[EXPERT]: And every episode ends with exercises on your own setup.

[HOST]: That was Mastery Plan, episode zero. See you in episode one.

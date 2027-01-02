[HOST]: Welcome to Mastery Plan. This is episode four: One instructions file, and loading tools on demand, covering AGENTS dot md versus CLAUDE dot md, and the idea called Code Mode. I'm your host, and with me again is the expert who does the reading. This episode is for an engineer who runs Claude Code daily on one Mac, with a podcast pipeline repo, a settings and harness repo, an agent security project, and a personal Google account for the Antigravity command line tool.

[EXPERT]: Same ground rules as before. Everything comes from primary sources: the Claude Code documentation, Anthropic's engineering blog, Cloudflare's engineering blog, the AGENTS dot md website, and Google's Antigravity documentation, all read on December thirty-first, twenty twenty-six. When a vendor reports a number about its own product, I'll say vendor-reported, and I'll treat it as a claim, not a measurement. I used no third-party blogs. At the end I'll list out loud what I could not verify.

[HOST]: Start with the problem. Why does the layout of instruction files matter?

[EXPERT]: Because it is part of the harness, which is knowledge-check point one: the harness matters as much as the model. Each coding tool wants a Markdown file of standing instructions, under its own name. With two tools you either maintain two drifting files or pick one shared file.

[HOST]: What is AGENTS dot md?

[EXPERT]: The AGENTS dot md website calls it a simple, open format for guiding coding agents, and describes it as a README for agents: a separate place for build steps, tests and conventions that would clutter a human-facing README. It is plain Markdown with no required fields. The site says a nested file in each package is fine, that agents read the nearest file in the directory tree so the closest one takes precedence, and that explicit instructions typed in chat override everything. It gives no size limit. It says the format is now stewarded by the Agentic AI Foundation under the Linux Foundation, and it lists dozens of supporting tools, including Codex, Gemini command line, Cursor, Zed, Aider, Devin and GitHub Copilot's coding agent. The list is the site's own claim; I checked other tools only where their own docs came up.

[HOST]: So how does Claude Code treat it?

[EXPERT]: The Claude Code memory page now has a section on it. Reading AGENTS dot md directly requires version two point one point two seven seven or later. By default, Claude reads AGENTS dot md only when you have no CLAUDE dot md in your working directory or any directory above it. If both exist, Claude reads your CLAUDE dot md files only. If your CLAUDE dot md imports AGENTS dot md, you get the CLAUDE dot md with the AGENTS dot md content included through the import.

[EXPERT]: Which files count matters. A CLAUDE dot md, a dot-claude slash CLAUDE dot md, or a CLAUDE dot local dot md in the working directory or above counts, so Claude reads those instead. Your personal file in your home dot-claude folder, a managed file and the rules folder do not count. The trap: adding a CLAUDE dot local dot md for your own notes stops Claude reading AGENTS dot md for you. A Project instructions setting can load both.

[HOST]: So what do the docs recommend if you want one shared file?

[EXPERT]: A heading called share one file with other coding tools. Put an at-sign AGENTS dot md import in a CLAUDE dot md next to it, and add any Claude-specific instructions below the import. If you need no Claude-specific content, a symlink also works. The docs say you do this when your project also has a CLAUDE dot md, or in sessions that cannot load AGENTS dot md directly. They list those: versions before two point one point two seven seven, and the case where you disabled the built-in plugin that reads it. Before two point one point two eight one, some sessions, for example on Amazon Bedrock or with telemetry disabled, read CLAUDE dot md files only.

[HOST]: How does the import syntax behave?

[EXPERT]: Relative paths resolve from the file containing the import. Imports nest to four hops. Code spans and fenced blocks are skipped, so backticks keep a path literal. One point matters for your budget: the docs say imports help organize a long file but do not reduce its context cost, because imported files load together with the file that imports them.

[HOST]: Now the other side. What does Antigravity command line read?

[EXPERT]: Google's Antigravity rules page says AGENTS dot md and GEMINI dot md do not require front matter, and that they stay continuously active. You can place AGENTS dot md, GEMINI dot md, or a dot-agents slash rules folder in your workspace folder. Global ones live in a dot-gemini folder in your home directory. For the command line specifically, the page says it evaluates directory-scoped, global and plugin rules during prompt expansion, resolved from the folder where you start it up to the repository root. And rules are cumulative: Antigravity combines every rule it finds into the agent's context, rather than one file replacing another.

[EXPERT]: The official page describes cumulative loading, not a winner. A third-party blog claimed GEMINI dot md wins on conflict; I could not confirm that in the official docs, so I'm not relying on it. If the same text sits in both files it may load twice; that is my inference, and exercise one tests it.

[EXPERT]: The official page describes a cumulative model, not a winner. A search turned up a third-party blog claiming GEMINI dot md wins on conflict. I could not confirm that in the official documentation, so I am not relying on it. The practical consequence of cumulative loading: if you keep the same text in both AGENTS dot md and GEMINI dot md, it may load twice. I am inferring that from the cumulative statement, and the exercise tests it.

[HOST]: Any size guidance from that side?

[EXPERT]: Yes. Antigravity truncates any single rule file over twenty-four thousand bytes, measured after includes are expanded, and all active global and always-on rules share a twenty-thousand-token budget; beyond that, the largest files are demoted to pointers. It has its own include syntax, an at-sign, a bracketed label and a path in parentheses. That differs from Claude Code's import, so a Claude-style import inside a shared file is something to test. I did not verify what Antigravity does with it.

[HOST]: And the Claude Code size guidance?

[EXPERT]: Target under two hundred lines per CLAUDE dot md file; longer files consume more context and reduce adherence. Move instructions that matter for only part of the codebase into path-scoped rules. Keep to build commands, conventions, layout and always-do-X rules. A multi-step procedure belongs in a skill. A prompt audit command in the doctor tool, from version two point one point two eight three, reviews your instruction files for conflicts.

[HOST]: So give me the layering rule: instructions, skills, hooks.

[EXPERT]: From the documentation, plus my own summary. Instructions are for what must be true every session. Skills are for procedures that matter sometimes; Antigravity's page makes the same distinction, saying skills package multi-step procedures that load on demand. Hooks are code the harness runs at fixed points, and from episode three, only exit code two or the fail-closed setting makes a hook a gate. The one-line rule is mine, not a quote: if breaking it is costly, enforce it in a hook, because instructions are advice. Claude Code's own docs say contradictory instructions may be picked between arbitrarily, which is why a duplicated rule in two files is a risk, not just a cost.

[HOST]: Alright. Part two. Code Mode. What problem is it solving?

[EXPERT]: Two sources of wasted context, both named in Anthropic's engineering post, published November fourth, twenty twenty-five, titled Code execution with MCP. First, tool definitions. Most clients load every tool definition up front, and the post says that with thousands of tools, agents must process hundreds of thousands of tokens before reading a request. Second, intermediate results. In its example, a meeting transcript fetched from one system and written into another flows through the model twice, and the post estimates about fifty thousand extra tokens for a two-hour meeting.

[HOST]: And how does code execution fix that?

[EXPERT]: Instead of exposing each tool directly, you present the MCP servers as code, for example a file tree of TypeScript modules, one per tool. The agent explores that tree, reads only the files it needs, and writes a script that calls them. The script runs in an execution environment, and only what it prints comes back to the model. So a ten-thousand-row spreadsheet is filtered in code and the model sees five rows. Loops, conditionals and error handling also run in code instead of through repeated model turns.

[HOST]: The number everyone quotes.

[EXPERT]: The post's example reduces a workflow from one hundred fifty thousand tokens to two thousand tokens, which it calls a ninety-eight point seven percent saving. VENDOR-REPORTED. It is a worked example in the vendor's own post, not a benchmark across tasks, and I found no methodology for it. Treat it as an illustration of the mechanism, not a prediction for your setup. That is exactly why your exercise measures your own.

[EXPERT]: The post also says running agent-generated code needs a secure execution environment with sandboxing, resource limits and monitoring, and that this adds operational overhead and security considerations that direct tool calls avoid. It says to weigh token savings and latency gains against those costs. It describes intermediate data staying in the execution environment, and agents saving working code as reusable skills, which ties to episode three.

[EXPERT]: Several benefits, all described rather than measured as far as I read. Progressive disclosure, meaning the model reads tool definitions on demand or through a search tool. Privacy: intermediate data stays in the execution environment by default, and a client can replace personal data with placeholders before the model sees it. State: the agent can write intermediate results to files and resume later. And skills: the agent can save working code as reusable functions in a skills folder, and add a SKILL dot md to make it a structured skill. That ties this episode to episode three.

[EXPERT]: It is direct. Running agent-generated code requires a secure execution environment with sandboxing, resource limits and monitoring. These infrastructure needs add operational overhead and security considerations that direct tool calls avoid. The post says to weigh the token savings, latency gains and better tool composition against those implementation costs. That is the sourced basis for when not to use it.

[HOST]: And Cloudflare's post?

[EXPERT]: It exists. Cloudflare's blog has a post called Code Mode, with a structured-data date of September twenty-sixth, twenty twenty-five, so earlier than Anthropic's. The fetch also showed a later modified date I cannot reconcile, so treat the date as approximate. Its argument: models handle writing code better than calling tools, the authors say, because they have seen far more real code than tool-calling examples, and every intermediate result passing through the model wastes time and tokens when calls are chained. In their approach, the agents software kit fetches an MCP server's schema, converts it to a TypeScript API with doc comments, and gives the agent one tool that executes code. The code's console log output is what returns.

[HOST]: Any numbers there?

[EXPERT]: None on token savings. The post calls the results striking but, as I read it, reports no benchmark figures for accuracy, latency, cost or tokens. The only quantitative claim is about the sandbox: isolates can start in a handful of milliseconds using only a few megabytes of memory. VENDOR-REPORTED. So the one big efficiency number in this episode comes from Anthropic, and Cloudflare's post gives the mechanism and the security design instead.

[HOST]: What is the security design?

[EXPERT]: Each snippet runs in a new V8 isolate, a lightweight sandbox, created per snippet and discarded, rather than a container. Outbound network access is blocked: the global fetch and connect functions throw errors. The sandbox reaches MCP servers only through bindings, and calls go back to the supervisor that holds the access tokens, so the generated code never handles keys. That design point is worth stealing for any code-mode script of your own: the model writes the code, but the credentials stay outside it. Caveats: production use needed a closed beta, the whole generated API was loaded into context at that time, and the authors promote their own platform with no independent evaluation.

[HOST]: Now bring it home. How does Claude Code's own tool search relate?

[EXPERT]: It attacks the first problem, tool definitions, and not the second, intermediate results. The Claude Code MCP page says tool search keeps context low by deferring tool definitions until Claude needs them. Only tool names and server instructions load at session start, so adding more MCP servers has minimal impact on your context window, and there is no fixed per-server tool cap. It is on by default on current models. The environment variable ENABLE underscore TOOL underscore SEARCH controls it: unset or true defers everything; auto defers only when definitions would exceed ten percent of the context window, and auto colon N sets your own percentage; false loads everything up front. A per-server always-load setting exempts a server so its tools are always visible, which the docs suggest for a small number of tools needed every turn. A per-server setting to force deferral needs version two point one point two eight seven.

[HOST]: So if tool search is already on, is Code Mode redundant for a Claude Code user?

[EXPERT]: Partly; this is my analysis. Tool search handles definition bloat, but each tool call's result still flows through the model. Code execution addresses that second problem, because a script filters data before anything returns. Anthropic's post itself uses a search function as part of its pattern, so the ideas overlap on discovery. I found no vendor document comparing the two directly.

[HOST]: When is Code Mode the right choice, and when not?

[EXPERT]: Sourced: right when many tools and large intermediate data move between systems, which is the post's scenario; not right when you cannot provide a secure sandbox. My judgment: for one engineer on one Mac, cheaper steps come first. Keep tool search on, replace a heavy server with a command line tool and a skill, and for one repeated chained task write a small script of your own. Reach for a full code-mode runtime only if measurement says so.

[HOST]: And when is MCP still right?

[EXPERT]: Same as episode three, still my judgment: when you need a live, authenticated connection where the server handles sign-in and data shape, and a plain command line tool would be fragile. Knowledge-check point two is load tools on demand, and when MCP is still right. Both halves are in that sentence.

[HOST]: Homework. Exercise one: one shared source file. In your settings repo, create AGENTS dot md holding the shared rules. Create or edit CLAUDE dot md to start with the at-sign AGENTS dot md import, followed by only Claude-specific lines. In a fresh session, ask Claude to quote the first line of AGENTS dot md without opening a file, then run the context command and note the total. Then open the same repo in Antigravity command line, ask the same question, and write down what it loaded and whether the text appeared twice if you also keep GEMINI dot md.

[EXPERT]: Exercise two: measure moving a procedure. In your pipeline repo, pick one multi-step procedure in its CLAUDE dot md. Record the context total in a fresh session. Move it into a skill with a sharp description, leave a one-line pointer, and record again. Also count lines in each CLAUDE dot md against the two-hundred target, and run the prompt audit, reading its findings without applying them blindly.

[HOST]: Exercise three: the MCP audit, continued. List your MCP servers and mark those that expose many tools. Pick one with a command line equivalent, such as your ticket tracker or GitHub. Record the context total at session start. Remove the server, add a skill naming the command line commands to run, and record again. Also record once with ENABLE underscore TOOL underscore SEARCH set to false, to see what the default saves. I could not verify the context command's breakdown, so use the total.

[EXPERT]: Exercise four: a tiny code-mode script. Choose one repeated task that chains several tools and returns bulky output, such as listing open tickets, matching them to pull requests and flagging mismatches. Write one script that calls your command line tools, filters in code, and prints at most twenty lines. Make it read-only with a timeout, credentials staying in your shell. Compare the context total against doing the task with direct tool calls, and label both as your own measurements.

[HOST]: Exercise five: write one line in your settings repo describing the layout, then test whether Antigravity command line finds the same skills folder. Log it as found or not found.

[EXPERT]: I read only its rules page, not anything on where it finds skills, so that test has no sourced answer from me.

[HOST]: Recap, please. Exercise one: make AGENTS dot md the shared source, import it from CLAUDE dot md, and confirm in fresh sessions in both tools what loaded. Exercise two: move one procedure from instructions to a skill, and record the context total before and after. Exercise three: audit your heavy MCP servers, replace one with a command line tool plus a skill, and record three numbers: default, replaced, and tool search off. Exercise four: write a tiny read-only script that does the multi-tool task and prints a summary. Exercise five: record whether Antigravity finds your skills folder.

[EXPERT]: The one concrete setup improvement for this week: put your shared rules in AGENTS dot md, import it from CLAUDE dot md, and delete any duplicate text from other instruction files. One source of truth, tested in both tools, is the Block One exit criterion for one layout working in Claude Code and Antigravity command line, and it directly serves knowledge-check point one, the harness matters as much as the model. The audit table of before and after context numbers serves the other exit criterion and point two.

[HOST]: Now the honesty segment. What could you not verify?

[EXPERT]: Whether Antigravity command line finds skills in the same folder as Claude Code. How Antigravity handles a Claude-style at-sign import inside a shared file. Any precedence rule between AGENTS dot md and GEMINI dot md, which only a third-party blog claimed. Which other tools read which file, beyond the AGENTS dot md site's own list, which I did not check against each tool's docs. The contents of the AGENTS dot md GitHub repository, which I did not read. The methodology behind Anthropic's ninety-eight point seven percent example, and any independent figure for either vendor. Cloudflare's exact publication date. Whether the context command breaks down tokens by tool. And the exact current availability of Cloudflare's loader beta. Everything else is in the show notes with dates.

[HOST]: That's Mastery Plan, episode four. Measure one number before you change anything, and again after.

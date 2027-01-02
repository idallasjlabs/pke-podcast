[HOST]: Welcome to Mastery Plan. This is episode three: Agent Skills, hooks and subagents, and what fails open. I'm your host, and with me again is the expert who does the reading. This episode is for an engineer who runs Claude Code daily on one Mac, with a podcast pipeline repo, a settings and harness repo, and an agent security project, plus commit-guard hooks and scheduled unattended jobs.

[EXPERT]: Same ground rules as before. Everything comes from Anthropic's documentation, its release notes, its engineering blog and its two GitHub repositories, read on December thirty-first, twenty twenty-six. When the vendor is describing its own product, I'll flag it as vendor-reported. I used no third-party blogs. And I'll close with what I could not verify, out loud.

[HOST]: Let's start with skills. What is a skill, mechanically?

[EXPERT]: A directory containing a file named SKILL dot md. It has YAML front matter, YAML being a simple key-value format, between triple dashes, then Markdown instructions. Anthropic's skills repository says the two fields are name and description. The Claude Code documentation is looser: all fields are optional and only the description is recommended, so Claude knows when to use it. Unknown fields are ignored without any error, so a misspelled field fails silently.

[HOST]: And the part everyone talks about: progressive disclosure.

[EXPERT]: Anthropic's engineering post from October sixteenth, twenty twenty-five, calls it the core design principle, in three levels. At startup the agent loads only each skill's name and description into the system prompt. If a skill looks relevant, Claude reads the full SKILL dot md. And any extra bundled files are read only when needed. Scripts can run without their contents ever entering context. The Claude Code docs say it this way: descriptions load into context so Claude knows what's available, but the body loads only when invoked. Contrast that with CLAUDE.md, which loads in full every session.

[HOST]: So a long instruction that's only sometimes relevant should be a skill, not a CLAUDE.md paragraph.

[EXPERT]: That's the practical consequence, and it's the basis of exercise one. The docs add: keep SKILL dot md under five hundred lines and move detail into separate files. Where do skills live? Personal ones in the dot-claude folder in your home directory, project ones in dot-claude slash skills in the repo, nested ones in subdirectories, plugin skills, enterprise skills in the managed settings directory, and skills synced from a claude dot ai account. Skills in a worktree: if the worktree has no dot-claude slash skills folder of its own, for example because yours is gitignored, Claude loads the main checkout's project skills. That read-through needs version two point one point two seven seven.

[HOST]: How do skills differ from slash commands?

[EXPERT]: They've merged. The docs say custom commands have been merged into skills, files in dot-claude slash commands keep working, and for new work you should prefer a skill because it supports supporting files. A command file converts to a skill folder and you still type the same slash name. Two front-matter switches control who can invoke. Disable-model-invocation true means only you can trigger it, which the docs recommend for workflows with side effects, like a deploy. User-invocable false means only Claude can, for background knowledge.

[HOST]: And MCP? Model Context Protocol. Where's the line?

[EXPERT]: Different jobs. MCP is a standard for connecting Claude Code to external tools, databases and APIs. The docs frame it as: connect a server when you'd otherwise copy data into chat from another system. A skill is instructions plus files that teach a workflow. The engineering post says skills could complement MCP servers by teaching workflows that use external tools, and offers no detailed comparison. So the comparison I'm about to give is partly my judgment, and I'll label it.

[HOST]: What's sourced about MCP's context cost?

[EXPERT]: Tool search is on by default. Instead of loading every MCP tool definition up front, Claude Code makes tools discoverable through a search call and loads them when needed. Setting the enable-tool-search environment variable to false loads them all up front. That's the documented lever behind knowledge-check point two, loading tools on demand. MCP servers can also supply skills themselves; that became generally available in version two point one point three five three on December eighteenth, though such skills ignore local features like allowed-tools and hooks, since the server supplies the content.

[HOST]: So when is MCP still right?

[EXPERT]: My judgment, not a sourced claim: when you need a live, authenticated connection to a system, with the server handling sign-in and the data shape, and a plain command line tool would be fragile. The docs support the sign-in part: HTTP servers, an OAuth sign-in command, and approval prompts for project servers. When a good command line tool already exists, a skill telling Claude how to use it, with the command line tool doing the work, costs one description line at startup rather than a set of tool definitions. That's the replace-by-command-line-plus-skill option in your audit. But measure it; don't take my word.

[HOST]: One security note on skills.

[EXPERT]: The engineering post warns skills can introduce vulnerabilities or lead Claude to exfiltrate data, so install only from trusted sources and audit dependencies, scripts and network connections in less trusted ones. The skills repository itself says its examples are for demonstration and educational purposes. Relevant for an agent security project. Also, the open standard: the engineering post carries an update dated December eighteenth, twenty twenty-five, saying Anthropic published Agent Skills as an open standard for cross-platform portability, with the specification at a site called agent skills dot io. That's the sourced basis for one skills layout across tools.

[HOST]: Which brings up the Antigravity command line tool.

[EXPERT]: And again I must say: I did not read any Antigravity documentation. I can tell you the Claude Code side, folder names and format. Whether Antigravity discovers skills from the same folder, or needs its own, is not verified. The exercise is to test it, not assume it.

[HOST]: Let's move to hooks. What events exist?

[EXPERT]: A long list. Per session: session start and session end. Per turn: user prompt submit and stop. Per tool call: pre-tool-use and post-tool-use. Plus permission request, subagent start and stop, pre-compact, config change, worktree create and remove, and a handful more. Hook types are command, http, mcp tool, prompt, and agent. The docs call agent hooks experimental.

[HOST]: Matchers?

[EXPERT]: Empty, missing or a star matches everything. A string of only letters, digits, underscores, dashes, spaces, commas and pipes is an exact name or a list of exact names. Anything else is treated as an unanchored JavaScript regular expression. If you put a matcher on an event that doesn't support one, it's silently ignored. There's also an if field using permission-rule syntax, such as Bash with git star, only on tool-related events.

[HOST]: Now the thing you promised, exit codes.

[EXPERT]: Three cases. Exit zero is success, and any JSON the hook printed is applied. Exit two is a blocking error on events that can block, and the hook's standard error text becomes the reason. Any other exit code is a non-blocking error: the action proceeds. The docs say it plainly: exit code one without valid JSON output is a non-blocking error, and to enforce a policy, use exit two.

[HOST]: So a guard script that crashes with exit one lets the commit through.

[EXPERT]: Unless the particular hook is one whose failure blocks the action. That's the heart of fail-open versus fail-closed. The documented default is fail-open: on most events, when a hook fails or times out, Claude Code still carries out the action. New in version two point one point two nine five, October eighth, within the last ninety days: an on-failure setting, set to block, on command, http and MCP tool hooks, makes them fail closed. Failure there includes the command not starting, an exit code other than zero or two, a non-success HTTP status or connection failure, a timeout, or invalid output. MCP tool hooks needed version two point one point three two eight. And it has no effect on stop, subagent stop, task completed, teammate idle, or background hooks.

[HOST]: What about a hook that hangs?

[EXPERT]: The docs say a timed-out command, http or MCP tool hook on pre-tool-use doesn't block the tool call, except for hooks whose failure blocks the action, so don't count on a stalled hook to act as a gate. Timeouts: six hundred seconds for command, http and MCP hooks, thirty for prompt hooks, sixty for agent hooks. And a related fix, version two point one point three five three: MCP tool hooks can now block when their server connection drops.

[HOST]: And the JSON output for pre-tool-use.

[EXPERT]: A permission decision field with allow, deny, ask, or defer, defer needing non-interactive mode. A reason, and an updated-input object that replaces the entire input, so you include unchanged fields too. When several hooks disagree, precedence is deny, then defer, then ask, then allow. Remember from episode one: a hook's allow can't beat a deny rule, and in auto mode an allow from a hook defined in a skill, command or subagent is ignored. The continue-false output ends Claude's turn but does not by itself block a tool call. And exit two on pre-tool-use routes the same as deny.

[HOST]: Session start?

[EXPERT]: Matchers are startup, resume, clear, compact and fork. A hook can add context at the start of the conversation, and plain text on standard output is enough. A file path in an environment variable lets it persist exported variables for later shell commands. Injected text is capped at ten thousand characters. And one more recent note: version two point one point three five four says managed post-tool-use hooks can no longer turn a failed tool call into a success.

[HOST]: Subagents. What's a definition look like?

[EXPERT]: A Markdown file with front matter; name and description are required. Optional: a tools allowlist or a disallowed-tools list, model, permission mode, skills to preload, scoped MCP servers, scoped hooks, memory, a turn limit, effort, and isolation set to worktree. Locations by priority: managed, the agents flag for one session, the project's dot-claude slash agents, your personal agents folder, then plugins. Built-ins include Explore, which is read-only, Plan, and general-purpose.

[HOST]: Isolation. What does a subagent see?

[EXPERT]: Its own context window. It doesn't see your conversation history. It gets its system prompt, the delegation message, your CLAUDE.md files and a git status snapshot. The docs say to restate any rule it must follow in the delegation message. A fork is different: it inherits the parent conversation. Isolation worktree gives it a separate checkout, so parallel editors don't collide.

[HOST]: Tools and safety?

[EXPERT]: The allowlist or denylist restricts tools, and MCP tools can be allowed per server. The docs' read-only example uses a denylist of write and edit tools, and notes that still leaves Bash, so their database example adds a pre-tool-use hook that exits two on write keywords, paired with a read-only database user for real protection. In auto mode, a subagent's own permission mode in front matter is ignored; its actions go through the classifier, and its task and final report are reviewed too. Plugin subagents can't use hooks, MCP servers or permission mode.

[HOST]: Parallel use?

[EXPERT]: Background subagents run concurrently. The default concurrency limit rose from twenty to sixty-four in version two point one point three four nine, December sixteenth, or thirty-two on machines with four gigabytes of memory or less. Subagents can spawn subagents, up to three layers by default. Completed subagents can be continued with a message and keep their history. Transcripts are kept thirty days by default.

[HOST]: When not to use one?

[EXPERT]: The docs are direct: use the main conversation for iterative back-and-forth, quick targeted changes, or work where phases share a lot of context. Use subagents for verbose, self-contained work that can return a summary, or when you need enforced tool restrictions. My inference from the context rule: a subagent that needs half your conversation to do its job is a bad fit, because it starts without it. And remember the commit guards: a subagent in a worktree takes its instruction files from the main conversation, not from the worktree's root.

[HOST]: Before homework, tie hooks to your unattended jobs. What happens to a guard when a scheduled job runs claude dash p?

[EXPERT]: Two documented facts pull in opposite directions. Without the bare flag, a headless run executes the hooks in the project's settings file, and connects the project's MCP servers, even in a folder you never trusted, with no dialog. So your guards do run. With the bare flag, hooks in your user settings and hooks passed through the settings flag do not run, and neither do plugin hooks loaded by flag. So for each job the question is simple: bare or not bare, and does that match whether you wanted the guard active?

[HOST]: And if a guard is managed rather than yours?

[EXPERT]: Version two point one point three four eight made managed hooks that fail print a warning on standard error in headless runs. That's useful but it's only a warning, which is why fail-closed is a separate setting you choose.

[HOST]: Skills can carry hooks too, can't they?

[EXPERT]: Yes, the front matter lists a hooks field, along with allowed-tools, which lets Claude use listed tools without asking while the skill is active, a disallowed-tools field, and a context fork setting that runs the skill in a subagent. That last one connects the two halves of this episode: a skill can be the packaging, and a subagent can be where it executes. There was a fix in version two point one point three four nine so forked skills return their final output in headless and SDK runs rather than placeholder text. If you run forked skills from a scheduled job, that version matters.

[HOST]: Give me the mental model, so I can say it in one breath.

[EXPERT]: Skills are knowledge that loads when needed. MCP is a connection to a live system. Hooks are code the harness runs at fixed points, and only exit two, or the fail-closed setting, makes them a gate. Subagents are separate workers with their own context. The documentation supports each of those sentences; the way I've lined them up is my own summary.

[HOST]: Alright, homework. Exercise one: measure a skill. Pick one instruction that repeats in the CLAUDE.md of your pipeline repo or harness repo, such as your graph workflow or your ticket closeout steps. In a fresh session run the context command and note the total. Move that block into a skill with a sharp description, delete it from CLAUDE.md, start a fresh session, and compare. Then run the skill-doctor command to see what each skill costs.

[EXPERT]: Exercise two: prove a hook blocks. Take one commit guard. In a scratch worktree, run it with a failing script that exits one, and show the commit goes through. Change it to exit two and show it's blocked. Then set on-failure to block on the hook, break the script so it can't start, and confirm it now blocks. Write down which of your guards would have failed open.

[HOST]: Exercise three: the MCP audit. List every MCP server you run, across the agent security project, the pipeline and the harness. For each, record context at session start using the context command, then decide keep, replace by command line plus skill, or drop. After the change, record it again. I could not verify the exact breakdown that command displays, so record the total it reports, before and after.

[EXPERT]: Exercise four: one skills layout. Put one skill in the project skills folder, with the shared instructions in AGENTS.md imported from CLAUDE.md. Then test in the other tool whether it finds either. Log the result as verified or not, by your own test. And exercise five: for any subagent you use, add the rules it must follow to its definition, and decide whether each task belongs in a subagent at all, using the documented test.

[HOST]: Recap time. Skills load by description, cheap until used. MCP loads on demand through tool search, and is right when you need a live authenticated system. Hooks: exit two blocks, exit one doesn't, the default is fail-open, and on-failure block makes it fail closed, except on stop-type events. Subagents: isolated context, restate your rules, use them for verbose self-contained work, not for chatty shared-context work.

[EXPERT]: The one concrete improvement to ship this week: add on-failure block to every commit-guard hook that is meant as a gate, then test it by breaking the script on purpose. That turns a guard that quietly fails open into one that fails closed, and it takes one line per hook.

[HOST]: Honesty segment, please. What did you not verify?

[EXPERT]: Exact dates on the documentation pages, since none are shown. Anything about the Antigravity tool. The stop hook's repeat-protection field and the general exit-two section, which fell in unread parts of the hooks page. The tail ends of several long pages, which were truncated. Whether the context command breaks token use down by tool or by skill. Package names for the Agent SDK. And the classifier's accuracy, which is vendor-reported only. Everything else is in the show notes.

[HOST]: That's Mastery Plan, episode three. Go break a guard on purpose, and see what it does.

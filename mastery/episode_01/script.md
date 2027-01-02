[HOST]: Welcome to Mastery Plan. This is episode one: Claude Code, the harness you actually configure. I'm your host, and with me is my co-host, the expert who reads the documentation so we don't have to guess. This one is for an engineer who already uses Claude Code every day, on one Mac, across a podcast pipeline repo, a settings and harness repo, and an agent security project.

[EXPERT]: Thanks. Before we start, a ground rule for the whole episode. Everything I say comes from Anthropic's own documentation, its release notes and its GitHub repositories, which I read on the last day of December, twenty twenty-six. Where something is the vendor describing its own product, like how safe auto mode is, I'll say so. And near the end I'll list what I could not verify. No third-party blog posts went into this.

[HOST]: Good. So why does this episode exist? The pitch is that the harness matters as much as the model. Meaning the settings, the rules, the hooks and the instruction files around the model decide how a session behaves as much as which model you picked.

[EXPERT]: That's the thesis for this block, and I want to be careful: it's an argument, not a sourced fact. What I can source is the mechanics. Claude Code reads layered settings files, evaluates permission rules in a fixed order, runs in one of six permission modes, loads instruction files by directory, and picks a model from aliases. Each of those is a place where your setup can quietly differ from what you think it is. So we'll walk through each one and end with exercises on your actual repos.

[HOST]: Start with settings layering, because I suspect most people get this slightly wrong.

[EXPERT]: There are four file scopes. User settings live in the dot-claude folder in your home directory. Shared project settings live in dot-claude slash settings dot json inside the repo, and that's the one you commit. Project local settings live in settings dot local dot json, personal to you in that one project. And managed settings, which an organization deploys. On a single personal Mac you'll mostly care about the first three.

[HOST]: And precedence?

[EXPERT]: Highest first: managed, then the command line through the settings flag, then project local, then shared project, then user. A key set higher overrides the same key lower down. But list keys, like the permissions allow list, are merged across files rather than overridden. So your committed file and your local file both contribute rules, and the combined list is what applies.

[HOST]: That merge matters. People assume the local file replaces the committed one.

[EXPERT]: For scalar keys like the model, yes, the higher one wins. For permission lists, they combine. There are a few exceptions with their own rules, such as the fallback model and the model picker, but permissions combine. One more detail on the local file. Claude Code writes it for you when you answer a prompt with "Yes, and don't ask again". It also adds it to your global git excludes the first time it writes it. If you create it by hand, you add it to your ignore file yourself.

[HOST]: Now, your harness repo and your worktrees. I remember something changed about where that local file lives.

[EXPERT]: Yes. From version two point one point two one one, in a git repository the local file is read and written at the repository root, and in a worktree it uses the main checkout's root. Before that it lived in whatever directory you started in. The docs say both files are still read if an older one is lying around, and for single-value keys the root file wins. The consequence for you: an approval you give inside a worktree session under dot-claude slash worktrees saves into the main checkout's local file, applies in every worktree of that repo, and survives the worktree being removed.

[HOST]: So a rule you clicked through months ago in a throwaway worktree is still live.

[EXPERT]: That's what the docs describe, and it's why the first exercise is an audit of what each file contributes.

[HOST]: Let's go to permission rules. How are they evaluated?

[EXPERT]: Deny first, then ask, then allow. The first match decides, and specificity doesn't change the order. The docs give an example: a broad deny on the aws command blocks aws s3 ls even if you allowed that exact command. An allow can't carve an exception out of a deny, and that holds across levels. A deny in your user file beats an allow in the project file.

[HOST]: And hooks? I have commit guards.

[EXPERT]: A pre-tool-use hook that returns allow cannot override a deny rule, and cannot skip an ask rule. A hook that exits with code two blocks before permission rules are even checked, so it can override an allow. We'll get to hooks properly in episode three, but remember that exit code two. One more caution straight from the page: Bash rules are not a security boundary. A rule denying curl doesn't stop the full path to curl, or curl wrapped in a shell. The docs point you to sandboxing for real enforcement.

[HOST]: Relevant for an agent security project, that one.

[EXPERT]: Very. Also new in the last ninety days, in version two point one point three five two, released December seventeenth: deny and ask rules can match a single parameter of an MCP tool, MCP meaning Model Context Protocol. So you can deny a pull request tool only for certain repositories.

[HOST]: Permission modes next. Six of them.

[EXPERT]: Default, which is also called manual. Accept edits. Plan. Auto. Don't ask. And bypass permissions. Deny rules still block in every mode, including bypass. Some actions are never auto-approved in any mode, such as tools matched by explicit ask rules and critical-path removals.

[HOST]: You run in auto mode. What actually is it?

[EXPERT]: A classifier model reviews each action before it runs and blocks the ones it judges risky: things beyond your request, unrecognized infrastructure, or instructions the model read in hostile content. Now, vendor-reported: the docs themselves say auto mode reduces prompts but doesn't guarantee safety, so use it where you trust the general direction. I have no independent test of the classifier. The documented defaults: force pushes, piping curl to bash, production deploys and terraform destroy are blocked. Local file operations, installing from lock files, and pushing to branches of the repo you're working in are allowed.

[HOST]: What's the order of decisions?

[EXPERT]: First your rules. Then read-only actions and in-directory edits are auto-approved. Everything else goes to the classifier. If it blocks, Claude is told the reason. And it has a circuit breaker: three blocks in a row or twenty in total, and auto mode pauses and prompting resumes. Blocked actions appear in the permissions screen under a recently blocked tab where you can approve them.

[HOST]: And I read that auto mode drops some of your allow rules.

[EXPERT]: This is the detail I'd put on your checklist. When you enter auto mode, broad allow rules that grant arbitrary code execution are removed for the session: a bare Bash wildcard, a wildcarded interpreter like Bash python star, a wrapper followed only by a wildcard like timeout star, package-manager run commands, and any Agent or Monitor allow rule. Narrow rules, like Bash npm test, stay. The dropped ones come back when you leave auto mode.

[HOST]: So an allow rule I wrote years ago for python star does nothing in auto mode, and I'd never know.

[EXPERT]: It isn't harmful, it's just dead weight, and it creates a false picture of what's permitted. Because the classifier, not your rule, is now deciding. Two other facts about auto. Since version two point one point two eight three, September twenty-fifth, auto is the built-in starting mode for interactive terminal and VS Code sessions, and falls back to manual if unavailable. And a project's committed settings file cannot set auto or bypass as the default mode. Those values are ignored in project and local files. You set them in user settings, in managed settings, or with the permission-mode flag.

[HOST]: Why does that matter?

[EXPERT]: It means a repo you clone can't flip your mode, and it means your committed file in the pipeline repo is not what puts you in auto. Worth knowing when you debug why two machines behave differently.

[HOST]: Plan mode?

[EXPERT]: Enter with the permission-mode flag, shift tab, or the plan command. Claude reads and explores, writes a plan, and file edits are usually blocked until you approve. One subtlety: shell commands during planning can still change files. With auto mode available and the use-auto-mode-during-plan setting on, which is the default, the classifier reviews those commands instead of asking you. When you approve you can choose to continue in auto mode, approve edits manually, or keep planning. And in version two point one point three four six, December eleventh, the plan command can open a sidebar where you keep your current mode while planning, which means Claude can edit during planning. Know which one you're in.

[HOST]: Worktrees. You keep them under each repo's own dot-claude slash worktrees.

[EXPERT]: That's the default location. The worktree flag with a name creates it there on a branch called worktree dash the name, and the docs suggest ignoring that folder in git. By default a new worktree branches from the repository's default branch on the remote, not your local head, unless you set the worktree base-ref setting to head. You can branch from a pull request with a hash number. A dot worktreeinclude file copies gitignored files like env files into new worktrees. On exit, a clean unnamed worktree is removed automatically, one with work prompts you, and non-interactive runs never clean up.

[HOST]: And hooks inside worktrees. My commit guards judge the branch of whatever they're committing in.

[EXPERT]: There's a documented gotcha. After Claude enters a worktree, the project-directory variable still points at where the session started. The current working directory field in the hook's input JSON follows Claude into the worktree. So a hook that needs the worktree path should read that field, not the variable. Also the isolation checks block edits and git redirects aimed at the main checkout, but the docs admit a command can still reach it, for example a plain copy. That's not a sandbox.

[HOST]: Instruction files. CLAUDE.md and now AGENTS.md.

[EXPERT]: Claude Code loads CLAUDE.md and CLAUDE.local.md from your working directory and every directory above it, skipping the filesystem root. They're concatenated, highest directory first, so the one closest to you is read last. Files in subdirectories load on demand when Claude touches a file there. At-path imports work up to four hops deep, and an import outside your working directory needs a one-time approval. The docs recommend under two hundred lines per file and note imports don't reduce context cost. Rules files under dot-claude slash rules can be scoped by path.

[HOST]: AGENTS.md?

[EXPERT]: From version two point one point two seven seven, Claude reads AGENTS.md directly when there's no CLAUDE.md in your working directory or above. If both exist, only CLAUDE.md is read, unless you set the project-instructions option to the both setting. The documented sharing pattern is an at-AGENTS.md import inside your CLAUDE.md. The docs add that a CLAUDE.local.md counts as a CLAUDE file, so adding one can silently stop AGENTS.md being read. That's a trap for a layout meant to work in two tools.

[HOST]: Which one of my goals is that? A layout that works in Claude Code and the Antigravity command line tool.

[EXPERT]: Right, and here I have to be honest. I sourced the Claude Code side only. I did not read documentation for Antigravity, so whether it reads AGENTS.md, or where it looks for skills, is not verified. The Claude Code half I can state. Auto memory, by the way, is separate: notes Claude writes itself, stored per repository and shared across worktrees, with the first two hundred lines or twenty-five kilobytes of its index loaded at session start.

[HOST]: Now headless: claude dash p, which your scheduled jobs use.

[EXPERT]: The docs call it the Agent SDK via the command line. SDK means software development kit. Output formats are text, JSON and stream JSON, and a JSON schema flag returns a structured output field. Continue and resume pick up earlier conversations. Three facts matter for unattended jobs. First: since version two point one point three zero two, October sixteenth, a headless run with no mode set starts in manual, and any call needing approval is denied. Your job needs allow rules, or an explicit permission mode. Second: the docs warn that without the bare flag, claude dash p runs the hooks in a project's settings and connects its dot-mcp-json servers, even in a folder you never trusted, with no dialog. Third, the flip side: the bare flag skips hooks, skills, subagents, MCP servers, auto memory and CLAUDE.md, and hooks passed through the settings flag still don't run in bare mode.

[HOST]: So if a job uses bare, my commit-guard hooks are off.

[EXPERT]: Per the documentation, yes. And the docs say bare will become the default for dash p in a future release. Worth a note. Also, there's a flag, permission-prompts none, from version two point one point two five nine, that denies anything that would prompt, for unattended runs. In the JSON output, check the is-error field before trusting the result, and since version two point one point three five three there's an earlier-results array when background work starts another turn. Background work is cut off ten minutes after the last turn by default.

[HOST]: And the Agent SDK proper?

[EXPERT]: Python and TypeScript libraries that run the Claude Code binary, with built-in tools, hooks, subagents, MCP, permissions, sessions, skills and plugins. One policy line: Anthropic says third parties may not offer claude dot ai login or rate limits in products built on it unless approved. That's irrelevant to your own jobs but good to know. I did not retrieve the package install names, so I won't read them out.

[HOST]: Models. What should someone say if asked what Claude Code runs today?

[EXPERT]: From Anthropic's models page, as vendor-reported figures. Four current models: Fable five point two, Opus five point six, Sonnet five point six and Haiku five point five. Each is listed at one million tokens of context and one hundred twenty-eight thousand tokens of maximum output. Older ones, Haiku four point five and Opus four point five, are listed at two hundred thousand. In Claude Code the aliases are opus, sonnet, haiku, fable, best, and opusplan, which uses Opus while planning and Sonnet to execute. On Pro, Max, Team and the API, the default is Opus five point six, which became the default in version two point one point three five four on December twenty-first. The release notes warn saved effort and auto-compact settings from five point five don't carry over. I'm not reading prices aloud: I didn't cross-check the pricing page.

[HOST]: One more thing in your pipeline repo: the model ids in the skill files.

[EXPERT]: Right, that's your own setup, not something I sourced, but the point stands: pin deliberately, and check the vendor's deprecation page before changing.

[HOST]: Now the part where I get to assign homework. Exercises, all on your own machine. One: audit what each settings file contributes. In each of your three repos, open the permissions screen with the permissions command, look at which file each rule comes from, then run the context command and the status command to see which setting sources loaded. Look hard at the local file's allow list in the pipeline repo and the agent security project. Delete stale approvals.

[EXPERT]: Two: find allow rules that auto mode drops. Search all your settings files for bare Bash wildcards, wildcarded interpreters like python star or node star, timeout star wrappers and Agent allows. Each one is either dead in auto mode or live only when you leave it. Replace them with narrow rules, or delete them. Three: for every scheduled job that runs claude dash p, read the command line. Does it name its own MCP config? Does it set a permission mode or allow rules? Does it use bare, which would silently disable your commit guards? Your own instructions say jobs should pass an MCP config file and the strict MCP config flag. I could not find that strict flag in the pages I read, so check it with your own doctor command.

[HOST]: Four: instruction layout. In the harness repo, decide where the shared instructions live. Make a single AGENTS.md the source, import it from CLAUDE.md, and keep personal notes out of a CLAUDE.local.md that would hide it. Then run the context command in a fresh session and confirm both files appear.

[EXPERT]: Five: worktree hooks. In a throwaway worktree, trigger a commit guard and confirm it reads the working directory from its input, not the project variable. And five and a half: write down your session start context total from the context command, before and after trimming. That number is your baseline for the MCP audit in episode three.

[HOST]: Let's recap, since we're nearly out of time. Settings: user, shared, local, with lists merging and the local file at the repo root. Rules: deny, ask, allow, first match wins, hooks can't beat a deny. Auto mode: classifier, circuit breaker, broad allows dropped, and you can't set it from a committed file. Worktrees: base from the remote default, hooks read the working directory field. Instruction files: concatenated, closest last. Headless: manual by default since October, bare turns off your hooks.

[EXPERT]: And the one concrete improvement to ship today: write the unattended-job checklist as a file in the harness repo and run it against every scheduled job. Each must name its MCP config, set a permission mode or narrow allows, and state whether it uses bare. That closes the largest gap I found between what the docs say and what you'd likely assume.

[HOST]: Last, the honesty segment. What couldn't you verify?

[EXPERT]: Exact dates for the documentation pages, since they carry none. Package install names for the SDK. Anything about Antigravity. The strict MCP config flag. The auto mode soft deny and hard deny configuration page. The model-config page's own token breakdowns beyond the models page. And the classifier's real-world accuracy, which is vendor-reported only. Everything else came from the pages and release notes I named in the show notes.

[HOST]: Thanks for listening to Mastery Plan. Next up in the series, the other half of the harness. Go clean up that local settings file.

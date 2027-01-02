[HOST]: Welcome to Mastery Plan. This is episode two: Antigravity CLI, the agy command, and how it sits next to the Claude Code you already use every day. I'm your host, and with me is our expert.

[EXPERT]: Glad to be here. One note before we start, because this series has a rule about honesty. I have not run this tool myself. Everything I say today comes from Google's official documentation and the official Gemini CLI repository, read on the last day of 2026. So whenever I say per the official docs, that is what I mean. And where I could not find a primary source, I will say so out loud.

[HOST]: Good. So start at the top. What is Antigravity CLI?

[EXPERT]: Antigravity is a platform for running AI agents on several surfaces. Per the official docs, those surfaces are a desktop app, a mobile app, a web app, the command line, extensions for other editors, a standalone IDE, which is an integrated development environment, and a software development kit. The command line tool is a binary called agy. You type agy in a project folder and you get an interactive terminal user interface, which we will call a TUI. You can also run it headless with agy dash p and a prompt.

[HOST]: So it is the same family as the desktop app, not a separate product.

[EXPERT]: That is how the docs present it. They say conversations on each surface share context and customizations with the rest of the ecosystem.

[HOST]: Now the question everyone with a Gemini habit asks. Where does Gemini CLI fit?

[EXPERT]: The official Gemini CLI repository has a notice in its readme. It says free individual access and Google AI Pro and Ultra accounts moved to Antigravity CLI on June 18, 2026. It also says Gemini CLI is maintained for enterprise Gemini Code Assist workflows on Google Cloud, and the repository is aimed at organizations holding Code Assist Standard or Enterprise licences. Notably, that readme does not use the words deprecated or end of support. So the careful statement is: for personal and consumer plans, Google points you at agy. For enterprise Code Assist, Gemini CLI is still maintained.

[HOST]: And if you had Gemini CLI set up already?

[EXPERT]: There is an official migration page. It says Antigravity CLI keeps backward compatibility with the core developer experience constructs of Gemini CLI. The first time you launch agy in an environment with old configuration, a checklist offers to convert your extensions and global settings, and it moves session tokens into the operating system keyring. There is a command, agy plugin import gemini, that converts Gemini extensions, including skills, commands and Model Context Protocol server definitions. Old commands become skills. The page also says parity is partial: some custom terminal themes and experimental overlays may not carry over.

[HOST]: Fine. That is the story. Let's get it onto a Mac. How do you install it?

[EXPERT]: Here is the first thing I could not fully source. The official install page documents a Windows PowerShell installer and a Windows command prompt installer. For macOS and Linux, that page did not show a one line command; it pointed to the quickstart. So I am not going to read you a command and pretend it is verified. Package managers appeared in search results from other sites, and I could not confirm them in Google's own pages. Treat those as unverified.

[HOST]: What do we know for sure?

[EXPERT]: Per the install page, the installer puts the binary at dot local slash bin slash agy on macOS and Linux. It has two flags worth knowing: skip path, which does not edit your shell profile, and skip aliases, which does not touch old agy or antigravity aliases. And your homework will say this again, but the habit matters: download the install script, read it, and run it in a throwaway environment first. You would do that for any installer, and this one is new and changing fast.

[HOST]: How fast?

[EXPERT]: The changelog showed version 1.6.7 dated December 31, 2026, with 1.6.6 on December 30 and 1.6.5 on December 29. That is several releases in a week. By the time you listen, the number will have moved. The changelog also lists a 1.0.0 entry dated January 1, 2026 with no body text, which conflicts with the June handover I just described, so I will not tell you a launch date. I could not source one.

[HOST]: Okay, launch date unverified, noted. Authentication. This is where people get tangled, because Google has personal accounts, workspace accounts, enterprise accounts.

[EXPERT]: Right, and the docs do draw lines. For personal accounts, you choose Continue with Google, and the plans are Free, Pro or Ultra. If a saved session exists in your operating system keyring, agy signs you in silently. From a shell you have agy login, which opens a browser. On a remote machine, agy login with no browser prints a URL and asks you to paste back a code. And agy login with status exits zero if you are signed in and one if not, which makes it scriptable. Agy logout clears credentials.

[HOST]: And the business side?

[EXPERT]: Per the authentication pages, a Google Workspace pay as you go plan and Gemini Team plans also use Continue with Google. Gemini Enterprise uses Google Cloud single sign on, or Workforce Identity Federation for outside identity providers, with an Advanced SSO option and an endpoint your admin gives you. Direct connection to a Google Cloud project needs the Gemini platform API enabled on the project. The docs also say the standalone Antigravity IDE is intended only for personal Google accounts. And one more, for completeness: you can use a Gemini API key, but only if you also set the model provider to gemini in the CLI settings file. Setting the key alone has no effect, and the CLI does not read dot env files.

[HOST]: For this series we stay personal.

[EXPERT]: Yes. One personal Google account, nothing from a work context. Do not sign in with a work identity just to see what happens, because the licensing rules differ and the admin controls differ.

[HOST]: What about models and cost?

[EXPERT]: Per the plans page, Free and the Google AI Plus tier get a weekly rate limit and two models, named Helium and Hydrogen. Paid Pro refreshes its quota every five hours with a higher weekly limit, and adds more Gemini models plus Claude Sonnet 5.5 and Claude Opus 5.5. Ultra has the highest limits. Credits for overage are available only on personal paid Pro and Ultra. Now the honest part: that page states no prices and no numeric limits. It points to a separate pricing page that I did not read. So prices and exact quotas are unverified. Do not plan your month around a number from me.

[HOST]: Now the part I care about most. Instructions and skills. You have a repo with a CLAUDE.md. What does agy read?

[EXPERT]: Per the official page on config paths and precedence, agy reads files named AGENTS.md and GEMINI.md. It looks in the workspace folder and each parent folder up to the repository root. Personal versions live in dot gemini under your home folder. And it stops at the repository root. It does not read AGENTS.md files in subfolders.

[HOST]: And CLAUDE.md?

[EXPERT]: The page does not mention it. So it is not documented as read. I will not claim it is ignored, because I did not test it. I am saying the docs do not promise it, so do not build on it. That is one of your exercises.

[HOST]: So AGENTS.md is the file to share.

[EXPERT]: On the agy side, yes. Whether Claude Code reads AGENTS.md is a question about your Claude Code, and I have no primary source for it in this research. So the exercise is to test it on your machine, not to assume.

[HOST]: Let's talk layout. Where does everything live?

[EXPERT]: There are two roots. In a project it is a folder called dot agents. Personally it is dot gemini slash config under your home folder. Inside either root, per the docs: a rules folder of markdown files; a skills folder, with one subfolder per skill containing a file named SKILL dot md; an agents folder for custom subagents; a plugins folder; a hooks dot json file; and an mcp underscore config dot json file. There are also optional manifest files that let you point at skills or agents stored elsewhere.

[HOST]: And skills specifically?

[EXPERT]: A skill is a folder with SKILL dot md. The frontmatter has a required description, an optional name that defaults to the folder name, and an optional flag that hides the skill from the slash menu. The docs say skills follow the open Agent Skills standard, and they link to the standard's site. Workspace skills go in dot agents slash skills. Personal skills go in dot gemini slash config slash skills, and there is also a cross tool personal path, dot agents slash skills in your home folder, at lower priority. In the CLI, each skill also becomes a slash command, and after editing you run slash skills reload.

[HOST]: Any gotchas?

[EXPERT]: Three. First, folders are scanned one level deep, so nested skill folders are skipped unless a manifest names them. Second, there are CLI only skill folders, dot gemini slash antigravity dash cli slash skills and dot gemini slash skills, which outrank everything else and which the desktop app does not read. Third, precedence for same name skills: workspace beats your personal config folder, which beats the cross tool folder, then built in.

[HOST]: Subagents and MCP?

[EXPERT]: Subagents are markdown files with YAML frontmatter, in dot agents slash agents for a workspace or the personal config folder. Name and description are required, and there are optional fields for tools, model and whether it can be the main agent. The parent agent can delegate to one in an isolated background session, or you can address one by starting a prompt with an at sign and its name. The docs list a known issue: a misspelled tool name in the tools field can make the subagent stop responding.

[HOST]: And MCP, Model Context Protocol?

[EXPERT]: Supported. Servers go in mcp underscore config dot json, globally or in dot agents in the workspace, with a root key called mcpServers. Local servers use standard input and output. Remote servers must use the Streamable HTTP transport. The older server sent events transport is not supported, and the migration page says to wrap such servers with a stdio bridge. There are commands: agy mcp add, list, remove, enable and disable, plus slash mcp. Unconfigured MCP tools ask for approval.

[HOST]: Now hooks. I want the difference from Claude Code, because I have hooks I trust.

[EXPERT]: Per the official hooks page, the file is dot agents slash hooks dot json in a project, or dot gemini slash config slash hooks dot json globally. The CLI does not read hooks from its settings file. There are six events: session start, pre tool use, post tool use, pre invocation, post invocation, and stop. Only one handler type exists, a command, with an optional timeout that defaults to thirty seconds.

[HOST]: And the decision part? How does a hook block something?

[EXPERT]: The docs say a hook that makes a policy decision must exit with code zero and write valid JSON to standard output. Then the key difference. For user and workspace hooks, execution failures fail open. That is a quote in spirit: failures are logged and ignored, and the agent carries on as if the hook produced nothing. Failures include a non zero exit code, a timeout, a missing binary, or invalid JSON. Enterprise required pre tool use hooks fail closed instead, but that is a business feature.

[HOST]: So a guard hook that crashes lets the action through.

[EXPERT]: Per the docs, yes, in a personal setup. If you have a hook in Claude Code that blocks dangerous commands, do not assume a straight copy gives you the same safety in agy. Your own Claude Code behavior is something to check on your machine; I am only telling you what Google documents for agy. And that is why one of the exercises is to prove it with a harmless test.

[HOST]: Permissions and sandbox next. This is the part that decides whether I let it near my repos.

[EXPERT]: The permission model: rules are evaluated deny first, then ask, then allow, layered on a permission mode. A rule looks like an action with a target in parentheses. Actions include read file, write file, read url, command, and mcp. In the CLI, the rules live in the settings file under dot gemini slash antigravity dash cli, in lists for allow, ask and deny, and you edit them interactively with slash permissions. Unlisted actions ask. Workspace reads and writes are generally allowed; web access and MCP tools ask.

[HOST]: Modes?

[EXPERT]: In the CLI: auto, accept edits, default, which is request review, and an always proceed mode, which the docs equate with the dangerously skip permissions flag. Shift and tab cycles, or use the mode flag. The CLI starts in auto when a sandbox is available on personal accounts, otherwise in default.

[HOST]: And the sandbox itself?

[EXPERT]: Per the sandbox page, on macOS it uses sandbox exec with Seatbelt profiles, which restrict file system and socket access. On Linux it uses kernel namespaces; on Windows an AppContainer. By default, sandboxed commands have no network, writes go to project folders, temp folders and build caches, and sensitive paths such as your ssh folder, dot env files and stored git credentials are blocked. The detail to remember: in the CLI, the setting that enables the terminal sandbox defaults to false, so the sandbox is off outside auto mode. You turn it on with the sandbox flag, or with mode equals auto.

[HOST]: So check, don't assume.

[EXPERT]: Exactly. In your exercises you will look at what mode you are in, and you will test that a command really is confined before you trust it.

[HOST]: Now put the two tools together. You want one layout that works in Claude Code and agy.

[EXPERT]: The official sources give us two anchors on the agy side: the dot agents slash skills folder, and AGENTS.md. For Claude Code, you already have a dot claude slash skills folder and a CLAUDE.md. The plan is to pick one canonical copy and make the other side point at it. For skills, keep the real folders in dot agents slash skills and link them into dot claude slash skills, either with symbolic links or a small mirror script. For instructions, keep the real content in AGENTS.md and make CLAUDE.md a thin pointer, or the reverse. Two things I cannot tell you from my sources: whether Claude Code follows a symlinked skills folder, and whether it reads AGENTS.md. Those are your tests.

[HOST]: And the skills themselves are compatible?

[EXPERT]: Antigravity's docs say skills follow the open Agent Skills standard. That is a statement about Antigravity. Whether every field you use in Claude Code skills is understood by agy is something to check by opening one skill in each tool and seeing if it shows up and triggers.

[HOST]: Let's make it concrete. Walk the listener through the exercises.

[EXPERT]: There are eight, and they build on each other. One: on your Mac, download the install script, read it, then run it in a sandbox first, not on your main account. A scratch user, a virtual machine, or a container, your choice. Confirm the binary lands in dot local slash bin. Two: sign in with a personal Google account only, run agy login with status and note the exit code both before and after login. Three: run agy in your podcast pipeline repo, pke, with a read only question about the repo, and look at what files it says it loaded.

[HOST]: Four?

[EXPERT]: Four: build the shared layout. In your harness repo, llm settings, create a dot agents slash skills folder holding one real skill you already use in Claude Code. Link or mirror it into dot claude slash skills. Open both tools and confirm each lists the skill. Five: the instructions check, like a doctor command. In pke, ask each tool to quote the first line of the project rules it loaded, and compare. Then run the test I mentioned: does Claude Code load AGENTS.md, and does agy load CLAUDE.md? Record yes or no. Do not assume.

[HOST]: Six and seven?

[EXPERT]: Six: pick one real hook from your Claude Code settings in the harness repo. Rewrite it as a hooks dot json entry for agy. Then prove the fail open difference with a harmless test: make the hook exit with an error, or point it at a missing binary, and see whether agy proceeds. Run the same failure in Claude Code and write down both results. Seven: in your agent security project, agentshroud, check permissions. Inspect the allow, ask and deny lists, confirm which mode you are in, and add one deny rule for something that should never run. Then test that the rule fires.

[HOST]: And eight is the measurement.

[EXPERT]: Eight: measure startup context. In each tool, start a fresh session in the same repo and look at how much context is used before you type anything. The agy docs list a slash context command. Write the two numbers side by side. That tells you what your instruction files and skill descriptions cost you in each tool.

[HOST]: And each exercise ends with one setup improvement.

[EXPERT]: Yes. For every exercise, finish by making one concrete change that stays: a deny rule, a trimmed skill description, a tested symlink script, a corrected hook. Small and committed. That ties to the exit criterion for Block One: one skills and instructions layout that works in both Claude Code and Antigravity CLI. If you can open the same repo in both and get the same skills and the same instructions, you are done.

[HOST]: Before we recap, a last word on trust.

[EXPERT]: Three things I could not source: the macOS install one liner and package manager names, prices and numeric limits, and a real launch date. Also unverified: whether Claude Code reads AGENTS.md or follows symlinks, and whether agy reads CLAUDE.md. The docs also move quickly. Version 1.6.7 was current on the last day of 2026, and by your study week it will be newer, so check the changelog.

[HOST]: Let me recap the exercises, then. One, install in a sandbox after reading the script. Two, sign in with a personal account only and check login status. Three, run it read only in pke and see what it loads. Four, build one shared skills folder in llm settings and link it into Claude Code. Five, compare instructions in both tools and test whether AGENTS.md and CLAUDE.md are read. Six, convert one real hook and prove the fail open difference. Seven, review permissions and the sandbox in agentshroud and add one deny rule. Eight, measure startup context in both tools. Each one ends with a setup improvement you keep.

[EXPERT]: And the goal is one layout that serves both tools. Thanks for listening.

[HOST]: That was Mastery Plan, episode two. See you in the next one.

[HOST]: Welcome to Mastery Plan. This is episode six: The MCP audit, keep, replace with a command line tool plus a skill, or drop. I'm your host, and with me again is the expert who does the reading. This episode is for an engineer who runs Claude Code daily on one Mac, with several Model Context Protocol servers, called MCP servers, and several developer command-line tools, called CLIs. The job is to audit each one, recording context tokens at session start, before and after.

[EXPERT]: Same ground rules. Everything comes from primary sources: the Claude Code documentation, Anthropic's engineering blog, and each vendor's own documentation or repository, all read on December thirty-first, twenty twenty-six. When a vendor reports a number about its own product, I say vendor-reported and treat it as a claim. No third-party blogs as evidence. Where I found no primary source, I leave the item out of the argument and list it at the end as not verified.

[HOST]: Episode four covered tool search. Isn't the cost problem solved?

[EXPERT]: Mostly for definitions. The Claude Code MCP page says tool search is on by default on current models and keeps context low by deferring tool definitions until Claude needs them. Only tool names and server instructions load at session start, so adding servers has minimal impact, and there is no fixed per-server tool cap. So the old reason to prune servers is weaker. But servers are not free: one can hold credentials, expose write tools you never use, fail to connect, or load in a scheduled job nobody watches. The audit asks four questions per server: cost at start, what it can do, how it authenticates, and whether a simpler path gives the same result.

[HOST]: How does this tie to the plan?

[EXPERT]: The Block One exit criterion is an audit of every MCP server, keep, replace by CLI plus skill, or drop, with context tokens before and after. It serves knowledge-check point one, the harness matters as much as the model, and point two, load tools on demand, and know when MCP is still right.

[HOST]: Give me the comparison framework first.

[EXPERT]: Three documented mechanisms. MCP tool definitions are deferred by default. Skills load by description: the skills documentation says descriptions are loaded so Claude knows what exists, but a skill's full content loads only when invoked, and the combined description text is truncated at fifteen hundred thirty-six characters in the listing, so put the key use case first. And hooks run code at fixed points, which is where enforcement belongs, from episode three.

[EXPERT]: Then Anthropic's post, Code execution with MCP, published November fourth, twenty twenty-five. It argues that presenting MCP servers as code lets an agent load only what it needs and filter data before it reaches the model. Its example goes from one hundred fifty thousand tokens to two thousand, which it calls a ninety-eight point seven percent saving. VENDOR-REPORTED. One worked example in the vendor's own post, an illustration of a mechanism, not a prediction for your Mac. The post also says running agent-generated code needs a secure execution environment, which adds overhead and security considerations that direct tool calls avoid.

[HOST]: And CLI plus a skill?

[EXPERT]: My judgment, not a quote: it is the cheap version of the same idea. The CLI already exists, is already signed in, and prints text. A skill is a short file whose description says when to use it and whose body lists exact commands and read-only defaults. At start only the description loads. Claude runs the commands through its normal shell tool, under your existing permission rules, and only the printed output enters context.

[HOST]: Group one. Macuse.

[EXPERT]: Macuse's own site calls it a local-first macOS app and MCP server that lets AI assistants work with apps like Calendar, Mail and Notes, and operate Mac apps that have no application programming interface, through Computer Use. In your session its tools cover Calendar, Reminders, Mail, Messages, Notes, Contacts, Location, Maps, Shortcuts and user interface automation. Its documentation says you install the app and the app guides you through each permission on first launch.

[EXPERT]: On permissions, two are named. Accessibility is required for Computer Use: clicking, typing, scrolling. Full Disk Access is required to read Mail, Notes, Messages and Stickies data. App-specific permissions, such as Calendar and Contacts, are requested when needed. The session's own server instructions add that Notes writes need an Automation permission. That comes from the live session, not a web page.

[HOST]: Security notes?

[EXPERT]: The documentation says Macuse reads app data locally and sends requested results to your chosen AI client; if that client uses a cloud model, the content can leave your Mac under the provider's privacy policy. It says Macuse does not send Mail, Notes, Messages, Calendar, Contacts or Computer Use content to its servers, but collects limited analytics and error metadata. You can disable integrations, revoke clients and revoke permissions. Computer Use needs per-app approval, and in its words some destructive tools may ask for confirmation, but ordinary write tools do not all prompt per call. The session's instructions warn that a sent message cannot be unsent, and that text from other people in Mail, Messages and Notes is marked untrusted and must be treated as data. That is the prompt-injection risk the Claude Code MCP page describes for servers that fetch external content.

[HOST]: License?

[EXPERT]: I could not source it. The pages I read state no license terms and say only that license validation happens over the network. A directory listing called it proprietary, which is third-party, so I leave it out. Whether it is open source, I could not confirm.

[HOST]: Verdict?

[EXPERT]: My judgment. Calendar, Reminders and Notes on a Mac have no remote service you control, and the alternatives, scripting or the Shortcuts command line, are fragile. So MCP earns its place: keep, with conditions. Deny the tools you do not use in permission rules, grant Full Disk Access only if you use Mail, Notes or Messages, and keep user interface automation off unless a task needs it.

[HOST]: Group two. The Artifacts server.

[EXPERT]: The Claude Code artifacts page says an artifact is a live interactive web page that Claude Code publishes from your session to a private URL on your claude account, private until you share it. The permission tool is named Artifact. The command line reference says the strict MCP config flag skips servers from your project file, user config or plugins, but that Claude Code can still load the built-in claude-artifacts server that Claude uses to publish artifacts, unless artifacts are turned off for the session. So it is described as built in, not something you installed.

[EXPERT]: I found no documentation of its individual tools, and it timed out connecting in my research session, so I cannot give its token cost. Documented limits: artifacts are off by default with the print flag from your own terminal, in the Agent SDK, and in MCP-server contexts; they need a session signed in to a claude account; and they are unavailable on Amazon Bedrock, Google Cloud's Agent Platform and Microsoft Foundry. A local MCP server can supply data while Claude builds the page, but the published page cannot call it; only connectors from your claude account can, using the viewer's account.

[HOST]: Verdict?

[EXPERT]: Keep; there is no CLI substitute and it is built in. Measure it. If you never publish artifacts, turn them off with the documented setting, environment variable or deny rule. Least privilege here means sharing: public links are the sensitive action, and the docs warn that sharing a connector-backed page runs calls through accounts, so check what data it shows first.

[HOST]: Group three. Jira and Confluence: the twg CLI and the Atlassian MCP server.

[EXPERT]: Atlassian documents both. Its developer page calls twg a command line interface to the Atlassian Teamwork Graph and cloud services, which an agent such as Claude Code can use across Jira, Confluence and Bitbucket. Setup is install, authenticate, then agent skills. The skills page says the installers add skills, and if Claude Code is detected, link them under your Claude skills folder; a skills install command repairs them. The reference lists command groups for Jira issues, boards and transitions and for Confluence pages and search, with JSON output. A search snippet said the CLI is beta and commands may change; I did not confirm that on a page I read. The page's navigation mentions OAuth two point one, but I did not read the authentication guide.

[HOST]: And the MCP server?

[EXPERT]: Atlassian's support page for the Rovo MCP server says it connects agents to Jira, Confluence, Bitbucket and more, using OAuth two point one so actions respect existing access controls; API token authentication is optional. Claude Code setup is one add command with the HTTP transport, then the mcp command in a session to sign in. The page says version one usage switches to version two tools on March first, twenty twenty-seven. It says MCP clients can act on all connected products with your permissions, and advises least privilege, review of high-impact changes, and audit logs.

[HOST]: How do you audit two paths?

[EXPERT]: First check for duplicates: the same service may be connected as a claude account connector, a local server, and the CLI. Each duplicate is another credential and another set of write tools. Pick one path per system. My judgment: the CLI with its installed skills is the replacement candidate for daily ticket work, because it is documented, uses your sign-in, and prints JSON a skill can tell Claude to filter. Keep the MCP server only if you need its cross-product search. You do not have to write the twg skill, but you must read it, because Claude will follow it.

[HOST]: Group four. The AWS CLI and the AWS API MCP server.

[EXPERT]: The server lives in the awslabs repository. Its README says it lets assistants work with AWS through AWS CLI commands. And the deprecation notice you asked about is real and stated by the server itself: it says it is superseded by the official AWS MCP server, points to a migration guide, and offers a variable to suppress the warning. License: Apache two point zero.

[EXPERT]: Its security notes: intended for local single-user use; no sandboxing, and it can modify or delete files without confirmation; some read-only operations may still expose credentials in output; do not connect it to untrusted data; use least-privilege IAM, Identity and Access Management, policies. A read-only variable defaults to false, but the README says IAM permissions remain the primary control and take precedence. A policy file can deny or require consent for commands, by exact name only.

[HOST]: And the replacement it points to?

[EXPERT]: AWS's announcement says the AWS MCP Server became generally available on May sixth, twenty twenty-six. The user guide describes a managed server using IAM with SigV4 request signing, and tells you to remove existing AWS API server entries and to have AWS CLI version two point thirty-two or later. I did not read its tool list, so I cannot compare costs.

[HOST]: Verdict?

[EXPERT]: Drop the deprecated server; its own README says so. For daily work, the AWS CLI is signed in through your profile, and a skill can say: pass profile and region explicitly, list and describe first, never delete or terminate without asking, filter output with a query. That is replace. Adopting the managed server is a separate decision for remote signed access; measure it, do not assume it is cheaper.

[HOST]: Group five. gh and the GitHub MCP server.

[EXPERT]: The GitHub CLI manual calls gh a command line interface to GitHub for your terminal or scripts. Sign-in is gh auth login, and it respects the GitHub token environment variable. Command groups include pr, issue, release, run, workflow, search and a raw api command. The page I read did not discuss token scopes.

[EXPERT]: The server's README documents toolsets, set by flag or environment variable; a default set covers context, repositories, issues, pull requests and users, and an all setting enables everything. Read-only mode takes priority: write tools are skipped even if requested explicitly. On scopes it advises granting only necessary permissions, lists repo, read packages and read org as minimum scopes, and suggests separate tokens per project and rotation. It says enabling only needed toolsets can reduce context size. The remote server is hosted by GitHub with OAuth or a personal access token; the local one runs from a container or binary. I did not read the end of that page, so I cannot say what it says about lockdown mode.

[HOST]: His session may show two GitHub servers.

[EXPERT]: Mine lists two with identical tool names, including delete repository and merge pull request. Two servers with the same tools means one is redundant by definition. My judgment: replace read paths with gh plus a small skill, and keep at most one GitHub server, read-only with a narrow toolset, only for what the CLI cannot do.

[HOST]: Group six. The Easel chart plugin.

[EXPERT]: Short, because sources are thin. Your session has a tool named easel chart, and the session's server instructions say it is registered by a plugin called cc-plugin-easel. That is the session's own text, not documentation. I found no primary documentation for that plugin, and it is not the website easel dot s h.

[EXPERT]: What I can source is what a Claude Code plugin is. The plugins reference says it is a directory with an optional manifest that can bundle skills, commands, agents, hooks, MCP servers, language servers and more, each namespaced under the plugin's name. A mod, per the mods reference, is a plugin whose hooks file points to a module that registers handlers. The API lives in type declarations on GitHub, which I did not read, so I cannot document how a plugin registers a tool. The manifest reference also says the validator flags names starting with cc-plugin- as passing for Anthropic's own, yet Claude Code still loads them. I will not infer authorship from that.

[HOST]: Verdict?

[EXPERT]: No sourced verdict. The rule still applies: a plugin is code running with your permissions. Read its manifest, measure its cost, and keep it only if you can say who maintains it. If it only draws occasional charts, dropping it costs little.

[HOST]: So when is MCP still right?

[EXPERT]: Three cases the documentation supports. Authenticated live systems where the server owns sign-in: the MCP page documents OAuth from the shell or the mcp command, and a logout command that revokes. Remote shared servers a team or vendor maintains; the docs recommend HTTP and call the server-sent-events transport deprecated. And local capabilities with no command line, which is the Macuse case. When you need only text from a CLI you trust, a skill is lighter and easier to review.

[HOST]: Why do scheduled jobs belong in an audit?

[EXPERT]: Unattended runs do not ask. The MCP page says that in print-mode runs and Agent SDK sessions, project-scoped servers load without asking. The command line reference says the MCP config flag loads servers from files, and the strict flag skips servers configured elsewhere. Your own repository rule says every scheduled job running claude with the print flag passes its own MCP config and the strict flag. That rule is from your instructions; I did not verify it in a vendor document. Remember the built-in artifacts server exception.

[HOST]: Homework. Exercise one: the audit table.

[EXPERT]: Run claude mcp list and copy each server and status. Start a fresh session, run the context command, record the total. Build a table: server, group, tools, auth method, write tools, tokens at start, verdict. Record once with tool search on, and once with ENABLE underscore TOOL underscore SEARCH set to false. I could not verify how the context command breaks tokens down by server, so record the total.

[HOST]: Exercise two: decide for six groups.

[EXPERT]: For Macuse, artifacts, Atlassian, AWS, GitHub and the chart plugin, write keep, replace or drop with one sentence of reason, using the four questions. Suggested defaults: Macuse keep with deny rules, artifacts keep, one Atlassian path, deprecated AWS server drop, GitHub reads to gh, chart plugin undecided until you read its manifest.

[HOST]: Exercise three: replace one.

[EXPERT]: Take the GitHub server. Record the context total. Run claude mcp remove with its name. Write a skill, say gh-read, whose description starts with the key use case: read pull requests, issues and checks with gh. List five exact gh commands with JSON fields, and the rule never merge or delete without instruction. Fresh session, record the total, ask for an open pull request's status, and confirm the skill was used. Label both numbers your own measurements.

[HOST]: Exercise four: scopes and least privilege.

[EXPERT]: For every server you keep, write the credential, who issued it, its scope and where it is stored. Compare any GitHub token to the documented minimum scopes. Check which AWS profile is used and whether its policy allows deletes. Check which Atlassian sites you selected at sign-in. For Macuse, open privacy settings and list which apps hold Accessibility and Full Disk Access; revoke what you do not use. Where read-only mode exists, turn it on and confirm a write tool is skipped.

[HOST]: Exercise five: unattended jobs.

[EXPERT]: List your launchd and cron jobs that run claude with the print flag. Confirm each passes the MCP config flag naming only its servers, plus the strict flag. Run one by hand and check no other server connects. If one loads servers it does not name, fix its command line, not the global config.

[HOST]: Recap, please. Exercise one: build the audit table from the list command and the context command, tool search on and off. Exercise two: decide keep, replace or drop for all six groups, with a reason. Exercise three: replace the GitHub server's read tools with gh plus a small skill, and record before and after totals. Exercise four: write down each server's credential and scope, and apply least privilege, read-only where offered. Exercise five: make every unattended job name its own MCP config and use the strict flag.

[EXPERT]: The one concrete setup improvement this week: remove the deprecated AWS server and any duplicate GitHub or Atlassian server from your config, and add the gh skill, so every system has one documented path. That serves the Block One MCP audit exit criterion and knowledge-check points one and two.

[HOST]: Now the honesty segment. What could you not verify?

[EXPERT]: Macuse's license, whether it is open source, and how its access token works. The tool names and token cost of the built-in artifacts server. Whether twg is in beta, and its authentication details. The full tool lists of the Atlassian server and the AWS MCP Server, and any token comparison with the CLIs. The end of the GitHub server's README, including lockdown mode, and the CLI's token-scope guidance. Anything documented about the chart plugin, including who maintains it and how it registers its tool. The methodology behind Anthropic's ninety-eight point seven percent example. What the context command shows per server. And the scheduled-job rule, which is from your own instructions, not a vendor. Everything else is in the show notes with dates.

[HOST]: That's Mastery Plan, episode six. Count first, then cut.

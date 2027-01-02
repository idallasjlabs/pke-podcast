[HOST]: Welcome to Mastery Plan. This is episode five: Herdr, and whether it replaces tmux for you. I'm your host, and with me again is the expert who does the reading. This episode is for an engineer who runs several repositories at once in tmux on one Mac, with Claude Code in worktrees under each repository's dot-claude worktrees folder, commit-guard hooks, auto mode, and scheduled unattended jobs that run claude with the print flag.

[EXPERT]: Same ground rules as before. Everything comes from primary sources: Herdr's own website and documentation, its GitHub repository and release data, its install script, and the Claude Code documentation. All read on December thirty-first, twenty twenty-six. When a project reports something about its own product, I say vendor-reported. I used no third-party blogs. I installed nothing and ran nothing; I only read. At the end I list out loud what I could not verify.

[HOST]: Start with the plain question. Your plan names a tool called Herdr and gives one line about it. What is it?

[EXPERT]: It is real, and it is current. Herdr describes itself, in its README and in the repository description, as the runtime your coding agents live on. It is a single Rust binary that runs inside your existing terminal, and the README says no Electron. In effect it is a terminal multiplexer, the same family as tmux, built to run several coding agents and show which one needs you. VENDOR-REPORTED, that description. Each agent runs in its own real terminal pane, and each pane is labeled idle, working or blocked.

[HOST]: Who makes it?

[EXPERT]: The sources say less than I wanted. The code lives in a GitHub organization named herdrdev, and the website links to it. Neither the README nor the site names a company or an individual. The repository's creation date, from the GitHub interface data, is March twenty-seventh, twenty twenty-six, and it was last pushed to on December fifth, twenty twenty-six. It is not archived. It shows roughly fifty-seven thousand stars and about six hundred sixty open issues. Those are counts on a public page, not endorsements. One caution: a search for the name returns many repositories called Herdr, mostly forks and mirrors. A personal-account address also appeared in search and seems to show the same project, but I could not confirm a redirect. Use the organization repository and the project site, nothing else.

[HOST]: License?

[EXPERT]: Apache License two point zero. The README says so, and GitHub's repository data reports the same license identifier. I read no copy of the license text itself.
[HOST]: Version and date?

[EXPERT]: The latest stable release in the data I read is version zero point nine point five, published October fourteenth, twenty twenty-six. It is a hotfix for zero point nine point four. Its notes list fixes, including prefix shortcuts working again with certain macOS input methods, and Claude Code questions showing as blocked in named sessions. There is also a preview build, marked pre-release, dated December fifth, twenty twenty-six. The release manifest lists releases going back to zero point six, so it is pre-one-point-zero, and I found no compatibility policy.

[HOST]: Platforms?

[EXPERT]: Release binaries exist for macOS on both Apple silicon and Intel, Linux on both x86 and arm, and Windows as a zip. The site says Windows is in beta. I tested none of it.

[HOST]: Now a complication you found. Is it one product?

[EXPERT]: Two. The homepage today leads with a native desktop app. Separately, the original terminal app is called Herdr TUI, for terminal user interface, with its own server. The site states the two do not share agents: agents started in the terminal app do not appear in the desktop app. The desktop app also has phone apps and an install script at a different address from the terminal app's script. Your plan says an app for running a multi-agent workflow, which could mean either. Everything below about detection and sockets comes from the terminal app's documentation. I read the desktop page only for its summary and its limitation list, and I did not read the desktop installer.

[HOST]: How do you install the terminal one? The README leads with a pipe-to-shell command.

[EXPERT]: It does, and I read the script instead of running it. It is a plain POSIX shell script. It identifies your operating system and architecture, supports Linux and macOS on x86 and arm, and needs curl and awk. It downloads a small release manifest over HTTPS from the project's own site, pulls out the binary's address, the version and a SHA-256 checksum, downloads the binary into a temporary folder, and compares the checksum. On a mismatch it stops. Then it moves the binary into a dot-local slash bin folder in your home directory, or a folder you name in an environment variable, and makes it executable. It never calls sudo, it does not edit your shell profile, it only prints a line telling you to add the folder to your path, and I saw no telemetry in it.

[EXPERT]: The caveat is mine, from reading the script. The checksum comes from the same site as the binary. It protects against a corrupted download, not against a compromised website. There is no signature check. The README lists other routes: Homebrew, mise, prebuilt binaries on the releases page, and building from source with Cargo. The manifest also lists checksums for every asset, so you can verify a downloaded binary by hand.

[HOST]: Fine. How does it manage Claude Code and other agents?

[EXPERT]: By watching, mostly. The documentation says Herdr finds the agent's process in each pane and reads the live bottom of the screen, and detection rules decide the state: idle, working or blocked. Claude Code is listed as supported, along with Codex, Cursor, OpenCode and others. If an agent also reports its state through an installed integration, Herdr uses those reports instead of the screen.

[EXPERT]: That integration matters for you. The command is herdr integration install claude. The integrations page says it writes a hook script into the hooks folder of your Claude configuration directory, and adds Herdr hook entries to your settings dot json. An uninstall command removes those entries and deletes the script. That means installing Herdr touches the same settings file where your commit-guard and block-main-commits hooks live. That is why the exercise runs in a throwaway user, and why it diffs the settings file before and after.

[HOST]: Any warnings about how reliable the state labels are?

[EXPERT]: Yes, and they are the project's own. Blocked detection is strict: Herdr marks blocked only when the screen matches a known approval, question or permission prompt. Otherwise it shows idle. The page warns that an unusual new prompt may show as idle at first, and that automation trusting that state could type into an approval dialog. Behind a virtual machine or sandbox wrapper, Herdr cannot see the agent unless you set an environment variable naming it. Restricted Linux runtimes may need another setting, which the page calls best effort. For the desktop app, the site says only agents that report status through a particular terminal escape sequence appear in its list, and older agent versions may not report it yet.

[HOST]: And tmux itself?

[EXPERT]: The README says Herdr offers tmux-style prefix keys, with control-b as the default, plus mouse support. You detach and reattach in the same way. The site has a section for people coming from tmux or zellij. The agents page says Herdr can run inside tmux, but it does not inspect tmux sessions started inside a Herdr pane; if your shell auto-attaches to tmux, Herdr sees only the word tmux as the pane's process, and the page gives a shell check using a Herdr environment variable to avoid that. So your current habit, a shell that starts tmux automatically, is a documented conflict.

[HOST]: What survives a reboot? That is one of your criteria.

[EXPERT]: Here the project is candid. Terminals keep running in a background server when the client closes or an SSH connection drops. After a server or machine restart, Herdr restores the saved layout and can resume supported agent sessions, but the original processes do not survive. For the desktop app, the limitations list says if the machine reboots, running programs stop; panes reopen with a shell in the same folder, and Herdr does not restart or resume an agent's work. I could not tell from the documentation which of those two statements, resume or no resume, applies to which app in which case, so the exercise tests it.

[HOST]: Programmatic control. Any security model?

[EXPERT]: Not a documented one. There is a command line and a local socket API. The default socket path is in a herdr folder under dot-config in your home directory, with named sessions in subfolders. Messages are newline-delimited JSON over a Unix domain socket. The documented methods include sending text and keys to panes, reading pane output, starting and prompting agents, invoking plugin actions, closing panes, and stopping the server. The page says nothing about the socket file's permissions or about authentication. The following is my inference, not the page's: anyone who can reach that socket can type into your terminals, which is effectively shell access in every pane, and pane output can contain secrets. Plugins run their own commands, so treat installing one as installing code. Exercise two checks the socket's permissions on your machine, because the documentation does not state them.

[EXPERT]: I also found no statement about telemetry, no documented resource figures, and nothing on how notifications are delivered. The documentation lists notifications under configuration, with no detail.

[HOST]: And what can it not do?

[EXPERT]: From its own pages: it cannot keep the original processes alive across a restart; Windows is beta; remote machines need saved SSH connections; the blocked state is conservative; and agents inside tmux inside Herdr are invisible to it. The documentation I read does not mention git worktrees at all. As far as I can tell, Herdr does not create or manage worktrees. Creating them is something Claude Code does itself, or you do by hand.
[HOST]: Now the comparison. What does Claude Code itself already do? Start with worktrees.

[EXPERT]: The Claude Code worktrees page says the claude command with the worktree flag creates a worktree under dot-claude slash worktrees at the repository root, on a new branch called worktree-name. Running it again with another name in another terminal gives a second isolated session. While a session is isolated, Claude Code blocks file edits and shell commands that resolve into the main checkout, and the docs list ways a command can still reach it, such as writing files without git. For hooks, the page says the project-directory variable stays where the session started, while the hook's working-directory field follows Claude into the worktree. That matters for your commit guards: a hook should read the working-directory field to find the worktree. Also from the page: approving a Bash command with don't ask again in a worktree saves the rule to the main checkout's local settings, so it applies to every worktree of that repository.

[HOST]: Background sessions?

[EXPERT]: Documented as agent view, a research preview. You start one with claude with the bg flag, or from inside a session with slash bg, and watch them with claude agents. A separate supervisor process runs them, so closing your shell does not stop them. State survives auto-updates and machine sleep. Shutdown or restart stops running sessions; ones that stopped within forty-eight hours show as failed and can be restarted from the saved conversation. Rows show working, needs input, idle, completed or failed, and you can peek and reply without attaching. A local session that needs input, finishes or fails triggers your configured terminal notification. Each background session moves into its own worktree under dot-claude worktrees before editing, and each session uses your subscription quota independently. The page also says the interface may change.

[HOST]: And subagents?

[EXPERT]: Subagents are a different thing. They work within one session, each in a fresh context window, and the docs say for parallel independent sessions you use background agents instead. Subagents can nest to three layers by default, can run in the background, and can be set to run in their own temporary worktree with an isolation field. Permissions are inherited: if your main session is in auto mode, the subagent uses it. A separate feature, agent teams, coordinates sessions Claude supervises; I did not read its page, so I say nothing more.

[HOST]: So, honestly, does Herdr replace tmux, tmux plus worktrees, or Claude's own features?

[EXPERT]: What follows is my analysis, not a sourced claim. Herdr competes on the layer tmux occupies: panes, detach and reattach, and a view of which agent is blocked. Claude's agent view competes on the same status idea, but only for Claude sessions it started itself, while Herdr's pitch is mixing agents, with Claude Code next to Codex and others. If you only run Claude Code, the documented overlap with agent view is large, and agent view is already in the tool you use. If you also run other agents, Herdr is the only one of the three that is built for it.

[EXPERT]: On your four criteria, here is what the sources support. Reboot recovery: both Herdr and Claude's background sessions say processes stop on restart, Herdr restores layout, and Claude restarts from a saved conversation. For tmux I read no documentation, so your own layout answers that. Notifications: both document them, neither in a form I can compare. Resource use: nobody documents it, so you measure. Worktrees and hooks: Herdr documents nothing, so everything depends on Claude Code, and the only Herdr-specific risk I found is the integration that edits your settings file.

[HOST]: And your scheduled jobs?

[EXPERT]: Neither Herdr's documentation nor anything else I read ties it to non-interactive runs. A claude print-mode job has no terminal to multiplex. One Claude Code fact from the worktrees page applies: non-interactive runs with the print flag have no exit prompt, so Claude does not clean up their worktrees, and a leftover lock stays until a later session's sweep releases it. That is true with or without Herdr. My judgment: Herdr is for your interactive hours, not for the scheduled jobs.

[HOST]: Homework. Exercise one: read before you install. Download the install script and the release manifest to files, read the script, and check the checksum for your platform yourself. Choose a prebuilt binary or Homebrew, in a throwaway macOS user account or a Linux container. A container cannot run the macOS binary, so a container only tests the Linux build; use a spare user for anything about your Mac.

[EXPERT]: Exercise two: in that throwaway user, give Claude Code a copy of your settings file with the secrets removed, snapshot it, run the Herdr integration install for Claude, and diff the file before and after. Then run the uninstall and diff again. Also list the socket file's permissions and write them down, since the documentation gives none.

[HOST]: Exercise three: run one real multi-repo task. Pick two small repositories. In Herdr, give each its own pane, start Claude Code with the worktree flag in each, and give each a task that ends in a commit. Watch whether your commit guards fire from inside the worktrees, whether auto mode behaves the same, and what Herdr shows when a guard blocks a commit.

[EXPERT]: Exercise four: compare against your tmux layout on named criteria. Reboot: after the sessions are running, restart the throwaway user's session or the machine, and record what comes back, the layout, the shells, the agents. Notifications: leave a session waiting for approval and record whether and how you were told. Resource use: record the memory and processor use of the Herdr server and client, against your tmux server with the same panes. Worktrees and hooks: record whether anything differed. Then repeat the notification test with claude agents and a background session, because that is the free alternative.

[HOST]: Exercise five: write the decision. One sentence, either Herdr replaces tmux for me, or it does not, because, followed by the evidence from exercise four. Put it in your plan file against the Block One exit criterion.

[HOST]: Recap, please. Exercise one: read the install script and manifest, verify the checksum yourself, install only in a throwaway user. Exercise two: diff your Claude settings file before and after the integration install and uninstall, and check the socket's permissions. Exercise three: run one real task across two repositories with worktrees and commit guards. Exercise four: compare reboot recovery, notifications, resource use, and worktree and hook behavior against tmux and against claude agents. Exercise five: write the decision.

[EXPERT]: The one concrete setup improvement for this week, whatever you decide: add a notification path for your own sessions that does not depend on you looking at a pane. Test Claude Code's terminal notification for background sessions, or a hook on the notification event if you already have one, and confirm it reaches you with the screen locked. That serves the Block One exit criterion, which says Herdr running my multi-agent workflow, or a written reason it does not replace tmux for me. It also serves knowledge-check point one: the harness matters as much as the model.

[HOST]: Now the honesty segment. What could you not verify?

[EXPERT]: Who is behind Herdr; the sources name only a GitHub organization. Whether the personal-account repository address redirects to the organization. The full license text. How Herdr detects Claude Code in practice, beyond the documentation's description. What the desktop app's installer does; I read only the terminal installer. Which of the two apps resumes agents after a reboot, and how. The socket's file permissions and any authentication. Any telemetry. Notification delivery. Resource use. Whether Herdr works with worktrees, hooks and auto mode as your setup uses them, since its documentation does not mention worktrees. How tmux itself behaves; I read no tmux documentation. How agent teams work. Any independent test of either tool. Every claim about Herdr's own capabilities is vendor-reported and untested by me. Everything else is in the show notes with dates.

[HOST]: That's Mastery Plan, episode five. Read the installer, then diff the settings file.

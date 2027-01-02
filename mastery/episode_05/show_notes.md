# Mastery Plan, Episode 5: Herdr, and Whether It Replaces tmux for You

## Summary
- Herdr is real and current: an Apache-2.0 open-source "runtime your coding agents live on", a single Rust binary that works as an agent-aware terminal multiplexer (GitHub organization `herdrdev`, site herdr.dev; no company or person is named). Latest stable v0.9.5 (2026-10-14); a pre-release preview build dated 2026-12-05.
- Two products share the name: Herdr TUI (the original terminal app) and a newer native desktop app; the site says they do not share agents. This episode's detail is from the TUI docs.
- It labels each pane idle, working or blocked by reading the process and screen (vendor-reported), and its Claude integration edits `settings.json` in the Claude config directory.
- It documents nothing about git worktrees, telemetry, resource use or socket permissions. Claude Code itself documents worktrees under `.claude/worktrees/`, background sessions (`claude --bg`, `claude agents`) and subagents.
- Decision rule for you: run the exercises in a throwaway user, compare on four criteria, write "replaces tmux" or "does not, because ...".

## Exercises (run on your Mac; sandbox = a spare standard macOS user, or a Linux container for the Linux build only)

Block 1 tie-in: exit criterion "herdr running my multi-agent workflow, or a written reason it does not replace tmux for me". Knowledge-check point 1: the harness matters as much as the model.

### 1. Read before you install
1. In the sandbox user, in an empty folder:
   `mkdir -p ~/herdr-read && cd ~/herdr-read`
   `curl -fsSL https://herdr.dev/install.sh -o install.sh`
   `curl -fsSL https://herdr.dev/latest.json -o latest.json`
2. Read the script: `less install.sh`. Confirm it matches the episode: manifest fetch, SHA-256 check, install to `~/.local/bin` (or `HERDR_INSTALL_DIR`), no sudo, no profile edits.
3. Pick the route: `brew install herdr`, or download the macOS binary from the GitHub release and compare `shasum -a 256 <file>` with the value in `latest.json`. Do not run `install.sh` until you have read it; running the local copy after reading is fine.
4. Note: the checksum comes from the same site as the binary, so it catches corruption, not a compromised site.
- Improvement: write a "read before run" checklist (fetch to file, read, verify checksum, install in sandbox first) in your settings repo and use it for every `curl | sh` in the plan.

### 2. What the Claude integration changes, and who can reach the socket
1. In the sandbox user, give Claude Code a copy of your settings with secrets removed: `cp <settings copy> ~/.claude/settings.json`, then `cp ~/.claude/settings.json ~/herdr-read/settings.before.json`.
2. `herdr integration install claude`, then `diff ~/herdr-read/settings.before.json ~/.claude/settings.json` and `ls ~/.claude/hooks/`.
3. `herdr integration uninstall claude`, then diff again. Record anything left behind.
4. Start `herdr`, then `ls -l ~/.config/herdr/` and write down the socket file's owner and mode. The docs do not state it.
- Improvement: record the result as a one-line rule ("integration edits X; socket mode Y") in your harness notes before any install on your main user.

### 3. One real multi-repo task
1. In Herdr, make two panes, one per small throwaway repository (each with at least one commit).
2. In each pane: `claude --worktree <name>`; give each a task that ends in a commit.
3. Observe and write down: do your commit guards fire from inside `.claude/worktrees/<name>/`; does auto mode behave as in tmux; what Herdr shows (idle, working, blocked) when a guard blocks or an approval appears.
4. Check the hook path rule from the Claude docs: hooks should read the `cwd` input field for the worktree path, not `${CLAUDE_PROJECT_DIR}`.
- Improvement: add a test line to each commit-guard hook that logs `cwd` once, to prove it sees the worktree.

### 4. Compare against your tmux layout on four criteria
1. Reboot recovery: with sessions running, restart the sandbox session or the machine. Record what returns: layout, shells, agent sessions. For Claude Code run `claude agents` and note which background sessions show as failed and restartable.
2. Notifications: leave a session waiting for approval for five minutes with the pane out of view; record whether and how you were told. Repeat with `claude --bg "<small task>"` and its terminal notification.
3. Resource use: in Activity Monitor or `ps -o rss,pcpu,command -p <pid>`, record memory and CPU for the Herdr server and client versus your tmux server with the same panes.
4. Worktrees and hooks: record any difference from step 3 of exercise 3.
- Improvement: add one notification route for your own sessions that does not need you to watch a pane (Claude Code's terminal notification, or a notification hook), and confirm it reaches you with the screen locked.

### 5. Write the decision
1. In your plan file, write one sentence: "herdr replaces tmux for me" or "it does not, because ...", then the four measurements from exercise 4.
2. If it does not, state whether `claude agents` plus tmux covers the gap.
- Improvement: date the decision and set a recheck for the next stable release.

## Sources (all seen 2026-12-31)
- https://herdr.dev/ (undated; desktop app page, limitations, platforms, Herdr TUI versus app)
- https://herdr.dev/docs (undated; section list: agents, sessions, config, API, plugins)
- https://herdr.dev/tui/docs/agents/ (undated; detection, states, tmux note, limitations)
- https://herdr.dev/tui/docs/integrations/ (undated; what `integration install claude` writes)
- https://herdr.dev/tui/docs/socket-api/ (undated; socket path, methods)
- https://herdr.dev/install.sh (read, not run; script as of 2026-12-31)
- https://herdr.dev/latest.json (release manifest; version 0.9.5, no date field)
- https://raw.githubusercontent.com/herdrdev/herdr/master/README.md (undated)
- https://github.com/herdrdev/herdr (page and API repository data: Apache-2.0, created 2026-03-27, last push 2026-12-05, not archived)
- GitHub releases API for herdrdev/herdr (v0.9.5 published 2026-10-14; preview build 2026-12-05, pre-release)
- https://code.claude.com/docs/en/worktrees (undated)
- https://code.claude.com/docs/en/agent-view (undated; research preview)
- https://code.claude.com/docs/en/sub-agents (undated)
- https://code.claude.com/docs/en/common-workflows (undated)

## Not verified
- Who makes Herdr (only the organization name is given); whether the personal-account repository address seen in search redirects to the organization.
- The license text itself; only the README and GitHub's identifier say Apache-2.0.
- The desktop app's installer (not read); which app resumes agents after a reboot, and how; the exact Claude detection behavior in practice.
- Socket file permissions and any authentication; telemetry; notification delivery; resource use. The security reading of the socket (shell access to every pane, secrets in output, plugins as code) is inference, not the docs.
- Whether Herdr works with Claude Code worktrees, your commit-guard hooks and auto mode: its docs do not mention worktrees.
- tmux's own behavior (no tmux documentation read); Claude Code agent teams (page not read); the last part of the agent-view and sub-agents pages (cut off in fetches).
- Any independent test or benchmark of Herdr; all capability claims are vendor-reported. Pages were fetched through a summarizing tool, so exact wording may differ.
- The comparison and the "Herdr is for interactive hours, not scheduled jobs" view are host judgment.

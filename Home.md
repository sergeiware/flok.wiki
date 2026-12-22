# Flok

[![PyPI](https://img.shields.io/pypi/v/flok-cli)](https://pypi.org/project/flok-cli/)
[![Python](https://img.shields.io/pypi/pyversions/flok-cli)](https://pypi.org/project/flok-cli/)
[![License](https://img.shields.io/pypi/l/flok-cli)](https://github.com/sergeiware/flok/blob/main/LICENSE)
[![CI](https://img.shields.io/github/actions/workflow/status/sergeiware/flok/ci.yml?label=CI)](https://github.com/sergeiware/flok/actions)
[![Code style: ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json)](https://github.com/astral-sh/ruff)
[![codecov](https://codecov.io/gh/sergeiware/flok/graph/badge.svg)](https://codecov.io/gh/sergeiware/flok)

Unified AI session manager and automation toolkit for Claude Code, Antigravity (`agy`), pi, and Codex (published on PyPI as `flok-cli`, formerly `ai-cli-utils`).

<video src="https://raw.githubusercontent.com/sergeiware/ai-cli-utils/main/demo/demo-20260420-053045-1cdf560.mp4" autoplay loop muted playsinline width="100%"></video>

*Four iTerm2 panes: launching Claude Code (`ai c 1`), Antigravity (`ai g 1`), pi (`ai p 1`), and Codex (`ai cx 1`), then browsing active sessions with `ai ls` and checking token quota with `ai quota status`.*

Run several AI coding agents in parallel, each in its own tmux session and git worktree, on this machine or a remote one. `ai` names each session, resumes its conversation, restarts the agent when it exits and records why a session ended, so it can bring the session back after a closed terminal or a reboot. Every command and subcommand supports `-h`/`--help`.

## What it does

Flok (`flok-cli` on PyPI) installs the `flok` command (with `ai` kept as a short-lived compatibility alias during transition) that wraps [Claude Code](https://docs.anthropic.com/en/docs/claude-code), Antigravity (`agy`), [pi](https://github.com/badlogic/pi-mono) and [Codex](https://developers.openai.com/codex/cli/). `flok c NAME` (or `flok g`, `flok p`, `flok cx`; equivalently `ai c NAME`) starts the agent in a tmux session called NAME, in the worktree `.worktrees/NAME` of the current repository, under a supervisor script that resumes the same conversation each time the agent restarts. Running the same command again attaches to the session when it is already running, and `flok c NAME -r` resumes a stopped one.

Around that it keeps a machine-local registry of sessions and their run state, a session-name registry shared between machines, and tools to rename, adopt, retire and delete sessions. Remote sessions run over mosh or SSH, and the agents' own conversation and memory files can be synced between machines through git.

## How it works

```mermaid
flowchart TB
    user([User or terminal]) --> cli["ai CLI<br/>main.py"]
    cli --> launchCmds["Launch commands<br/>ai c, g, p, cx"]
    cli --> mgmtCmds["Session commands<br/>sessions, names, migrate, retire"]
    cli --> toolCmds["Tool commands<br/>sync, tunnel, quota, update"]
    launchCmds --> launch["Session launch<br/>session_launch/"]
    launch --> wt["Worktrees and git<br/>session.py, git_repair.py"]
    launch --> names["Session names<br/>name_registry.py"]
    launch --> reg["Session registry and run state<br/>session_registry.py"]
    mgmtCmds --> reg
    launch --> sup["Session supervisor script<br/>session_script.py"]
    sup --> tmux[[tmux]]
    sup --> agents[["Agent CLIs<br/>claude, agy, pi, codex"]]
    wt --> git[[git]]
    launch --> remote[["ssh or mosh<br/>to a remote host"]]
    toolCmds --> bus[["Event bus<br/>NATS or local SQLite"]]
```

A launch checks that the installed package is current, resolves the session's name and the conversation to resume, prepares the worktree, records the launch in the session registry, and starts tmux running a generated supervisor script. The supervisor runs the agent and restarts it after it exits. Without tmux, the launch runs the agent directly in the terminal (bare mode). A remote launch (`-R`) connects to the remote host and runs the same launch there.

[docs/architecture.md](How-It-Works) describes each sub-system and its modules, with a sequence diagram of `ai c` and a diagram of the session lifecycle.

## Features

| Feature | Description |
|---------|-------------|
| **Session launch** | `ai c 1`, `ai g 1`, `ai p 1`, `ai cx 1` start Claude Code, Antigravity, Pi or Codex in a named tmux session; the same command attaches to a running session, and `-r` resumes a stopped one |
| **Auto-restart** | The session's supervisor restarts the agent when it exits, resuming the same conversation; Ctrl+C in the stop window or `ai exit-session` ends the session |
| **Git worktree isolation** | Each session gets its own worktree, `.worktrees/NAME` on branch `wt-NAME`, so parallel sessions never share a branch |
| **Cgroup isolation (Linux)** | On Linux with a systemd user manager, each session runs in its own `ai_cli-<session>.slice` with optional `[session.cgroup]` memory, swap, task, and CPU limits |
| **Human session names** | `ai c` names each new session with a short human first name (for example `ada`) from a shared registry (git ref, Dolt or SQLite); `ai locate-session` finds which host holds one, and `ai reconcile-names` frees the names of retired sessions |
| **Session migration** | `ai migrate-session OLD NEW` renames a session and carries its worktree, branch, transcripts, virtual environments, tasks and issues; `--finish` completes whatever was left while the new session ran |
| **Session lifecycle** | `ai sessions list/stop/wind-down/relaunch` with durable run state per session; `ai -X/--restart-session` restarts a session behind safety gates; `ai sessions relaunch --boot` brings sessions back after a reboot |
| **Retire and delete** | `ai retire-session` removes a dead session's worktree after anchoring its branch tips; `ai delete-session` removes every artifact of a session and frees its name |
| **Session recovery** | `ai audit-sessions`, `ai adopt-session`, and `ai migrate-transcript` find, adopt, and move resumable sessions safely, including ones started outside `ai` |
| **Launch extensions** | Run your own commands before every `ai c` session starts, configured in `config.toml` and kept in any repository you choose; each warns or stops the launch on failure ([guide](docs-guides-launch-extensions)) |
| **Setup and updates** | `ai setup` and `ai doctor` check and install the native tools sessions need (direnv, tmux, zsh); each launch reinstalls the package when its source has changed; `ai update` and `ai upgrade` update a clone or a PyPI install |
| **Remote sessions** | `ai c -R -m <alias>` runs a session on a configured or SSH-discovered machine via mosh or SSH, switching transport when a VPN comes up or goes down; `ai ssh [alias]` opens a matching shell |
| **Cross-machine sync** | `ai sync push/pull` syncs Claude Code memory, conversations, and task lists between machines |
| **Messaging** | Heartbeats, events, and sync notifications over NATS, or over a local SQLite event bus (the default on Windows) |
| **Notifications** | Multi-channel notification delivery (Discord or Slack webhook, a configured command, OS native) with parallel dispatch, OS fallback, and persistent delivery log (`ai notifications log/list`) |
| **Quota and usage** | `ai quota status/history` and statusline segments for Claude and Antigravity usage; `ai cc-usage push/status` sends per-call Claude Code token events to a usage-tracking API |
| **Stale-session reaper** | `ai c` keeps an independent, heartbeat-corroborated watcher running in observe mode; set `mode = "reap"` explicitly to enable reaping |
| **Process hygiene** | `ai ps` inspects and cleans up stale ai-cli processes and PID files |
| **Session picker** | `ai ls` is an fzf-powered session picker sorted by activity; `ai attach <name>` attaches directly |
| **SSH tunnels** | `ai tunnel start/stop/status` keeps persistent tunnels via autossh (auto-reconnects on drop); `ai cdp` manages Chrome DevTools Protocol browsers |
| **iTerm2 restore (macOS)** | `ai iterm2 restore` reopens recorded sessions in their panes after a terminal quit or a reboot, recording why each one ended |
| **iTerm2 layouts (macOS)** | `ai layout <name>` applies YAML-driven window/tab/pane definitions: nested splits, startup commands, per-tab profiles |
| **iTerm2 titles, colors and icons (macOS)** | Sets the iTerm2 session name and keeps it fixed, gives each session a unique tab color from a configurable palette, and tints a per-session icon to match |

## Contributing

See [CONTRIBUTING.md](Contributing) for development setup, testing, and contribution guidelines.

## License

[MIT](License) -- AI CLI Utils Contributors

The vendored Claude registration digest and its fixture are distributed under
[Apache-2.0](https://github.com/sergeiware/ai-cli-utils/blob/main/LICENSE-Apache-2.0). See [the upstream notice](https://github.com/sergeiware/ai-cli-utils/blob/main/NOTICE.upstream).

---

Source: [`README.md`](https://github.com/sergeiware/ai-cli-utils/blob/main/README.md). Generated from the repository; edits made here are overwritten.

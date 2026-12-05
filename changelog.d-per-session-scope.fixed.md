- On Linux with a systemd user manager, each session's agent runs in its own transient scope under a per-session slice, so Claude Code's `claude-code-bash` cgroup, and its memory limit, is no longer shared by every session started from one service. A failing or missing `systemd-run` starts the agent as before; `[session] per_session_scope = false` turns it off.

---

Source: [`changelog.d/per-session-scope.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/per-session-scope.fixed.md). Generated from the repository; edits made here are overwritten.

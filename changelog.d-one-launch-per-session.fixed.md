- Two `ai c` launches of the same session no longer run the worktree sync and `tmux new-session` at the same time. A launch that finds another launch of its session between those steps waits for it, then attaches to the session it started; if the wait outlasts `[session] launch_lock_timeout_seconds` (default 120) it refuses and names the other launch's pid. The lock is an OS file lock, so a launcher that is killed mid-launch leaves nothing that blocks the next one.

---

Source: [`changelog.d/one-launch-per-session.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/one-launch-per-session.fixed.md). Generated from the repository; edits made here are overwritten.

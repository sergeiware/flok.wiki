- A launch or relaunch that crashes writes its traceback into its launch log; a relaunched session's script appends to the relaunch's log, which it was never given; and stderr from `direnv export` and entering the worktree inside tmux is logged as `[session] stderr:` lines.

---

Source: [`changelog.d/launch-log-gaps.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/launch-log-gaps.fixed.md). Generated from the repository; edits made here are overwritten.

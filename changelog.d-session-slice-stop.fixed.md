- Stop a Linux session's per-session systemd slice when the session ends and no process is left in it, so the user manager no longer keeps an empty slice for every session that has run. When the agent is still exiting as the session ends, as after `tmux kill-session`, a short-lived user service stops the slice once it is empty, waiting at most 10 seconds.

---

Source: [`changelog.d/session-slice-stop.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/session-slice-stop.fixed.md). Generated from the repository; edits made here are overwritten.

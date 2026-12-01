- Stop `ai c` run from a tmux pane whose session has no attached client from switching a client attached to a different session onto the new session. The launch now leaves the new session running detached, exits 0 and prints the `tmux attach` command for it.

---

Source: [`changelog.d/tmux-clientless-pane-launch.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/tmux-clientless-pane-launch.fixed.md). Generated from the repository; edits made here are overwritten.

- `ai sessions relaunch`, the boot relaunch veto and registry pruning now see a session that runs on a version-keyed tmux upgrade socket. Before, the liveness probe asked only the default socket, so a live session there read as gone and relaunch tried to start it again, failing with `launch failed (RuntimeError)`.

---

Source: [`changelog.d/relaunch-liveness-all-sockets.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/relaunch-liveness-all-sockets.fixed.md). Generated from the repository; edits made here are overwritten.

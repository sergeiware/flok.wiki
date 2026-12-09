- `ai c NAME -R` refuses when the remote host's own session for that home is registered but not running (for example after the host stopped, before its boot relaunch), because a `c-r-` session there would share the worktree with the relaunched one. The refusal names the remedy: wait for the host's relaunch, or pass the new `-T/--take-over`, which launches and records the takeover so the host's boot relaunch skips that session until it is started again there.

---

Source: [`changelog.d/remote-home-take-over.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/remote-home-take-over.fixed.md). Generated from the repository; edits made here are overwritten.

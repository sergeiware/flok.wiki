- `ai c NAME -R` and `ai ssh` now connect from native Windows over a `transport = "ssh"` remote instead of exiting with "not supported on Windows", reconnecting after a dropped link as on macOS and Linux. A missing `ssh` binary now exits 127 naming it rather than raising a traceback.

---

Source: [`changelog.d/windows-remote-ssh-transport.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/windows-remote-ssh-transport.fixed.md). Generated from the repository; edits made here are overwritten.

- On Windows, `ai c NAME` attaching to a session that is already running no longer crashes with `PermissionError: [WinError 5]` while refreshing its launch script: the running script is renamed aside first, so the refresh and the hot reload it signals still happen.

---

Source: [`changelog.d/windows-attach-script-lock.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/windows-attach-script-lock.fixed.md). Generated from the repository; edits made here are overwritten.

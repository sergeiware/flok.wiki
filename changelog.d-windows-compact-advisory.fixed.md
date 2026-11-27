- A launch on a platform with no pty API and no tmux (native Windows) no longer prints a compaction warning every time. Nothing at launch can clear it, so the line now shows only under `-v` and in the launch log, and `ai doctor` reports it as a `compact` row that says the engine's own auto-compact still runs and how to get harness-driven compaction (install tmux).

---

Source: [`changelog.d/windows-compact-advisory.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/windows-compact-advisory.fixed.md). Generated from the repository; edits made here are overwritten.

- On Windows, saving a shared state file (the session registry, config, caches, session records and transcripts) no longer fails when another process is reading it at that moment. The replace is retried for up to one second, then the real error is reported with the new content left in place.

---

Source: [`changelog.d/windows-safe-state-replace.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/windows-safe-state-replace.fixed.md). Generated from the repository; edits made here are overwritten.

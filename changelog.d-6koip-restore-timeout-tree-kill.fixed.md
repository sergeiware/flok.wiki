- A `[resume_restore]` command that times out is now ended with every process it started, so a hung restore can no longer outlast its `timeout_seconds` or change files after the resume was stopped.

---

Source: [`changelog.d/6koip-restore-timeout-tree-kill.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/6koip-restore-timeout-tree-kill.fixed.md). Generated from the repository; edits made here are overwritten.

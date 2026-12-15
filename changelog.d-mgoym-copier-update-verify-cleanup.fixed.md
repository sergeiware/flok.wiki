- `ai copier-update` now checks that each run's temp worktree and branch are gone after an update, a no-change run or a failed update. When the removal leaves either behind, the project reports `RECOVERY FAILED` with the worktree path and the run exits 3, instead of reporting success and stopping the next run on the leftover.

---

Source: [`changelog.d/mgoym-copier-update-verify-cleanup.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/mgoym-copier-update-verify-cleanup.fixed.md). Generated from the repository; edits made here are overwritten.

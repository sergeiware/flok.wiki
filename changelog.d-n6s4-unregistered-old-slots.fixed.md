- `ai migrate-session` now handles a `.worktrees/OLD` folder in another repo that git does not register as a worktree: an empty one is removed and reported, and one with content is never deleted but named with its entry count, so the run exits 1 until it is checked.

---

Source: [`changelog.d/n6s4-unregistered-old-slots.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/n6s4-unregistered-old-slots.fixed.md). Generated from the repository; edits made here are overwritten.

- `ai migrate-session` now moves a registered `.worktrees/OLD` slot in another repo that holds unlanded work to `.worktrees/NEW` in that repo, relocating its virtual environment and rewriting its links, instead of keeping it and exiting 1. It is still kept and named when a process works in it or `.worktrees/NEW` already exists there.

---

Source: [`changelog.d/3ktyg-move-unlanded-old-slot.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/3ktyg-move-unlanded-old-slot.fixed.md). Generated from the repository; edits made here are overwritten.

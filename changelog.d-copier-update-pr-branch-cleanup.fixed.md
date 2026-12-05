- `ai copier-update` now records where its temporary branch is published when it opens an update pull request, as `branch.<branch>.<prefix>-backup`, when `[worktree] marker_prefix` is set. A reference-transaction hook that refuses unproven branch deletes can then let the cleanup remove the branch instead of leaving it behind.

---

Source: [`changelog.d/copier-update-pr-branch-cleanup.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/copier-update-pr-branch-cleanup.fixed.md). Generated from the repository; edits made here are overwritten.

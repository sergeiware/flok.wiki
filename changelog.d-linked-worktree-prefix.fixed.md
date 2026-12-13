- A session whose worktree sits outside its repository, such as a probe worktree under the state directory, now resolves to that repository's task prefix through git's own worktree pointers, so `ai -X` and `-Y` can relaunch it.

---

Source: [`changelog.d/linked-worktree-prefix.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/linked-worktree-prefix.fixed.md). Generated from the repository; edits made here are overwritten.

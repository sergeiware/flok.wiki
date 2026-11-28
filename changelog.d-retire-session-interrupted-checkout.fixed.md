- `ai retire-session` now removes a session home whose `git worktree add` was interrupted (locked `initializing`, no index), once it proves the checkout never started: the lock reason, a quiet admin dir, no process using it, a contained HEAD, and only HEAD's bytes or cut-off prefixes of them on disk. Any other locked checkout is refused before anything is written, naming the check it failed.

---

Source: [`changelog.d/retire-session-interrupted-checkout.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/retire-session-interrupted-checkout.fixed.md). Generated from the repository; edits made here are overwritten.

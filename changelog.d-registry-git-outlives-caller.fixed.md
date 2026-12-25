- A registry git fetch or push is now ended at its time limit even when the process that started it is killed, so a stuck git no longer stays behind holding ref locks.

---

Source: [`changelog.d/registry-git-outlives-caller.fixed.md`](https://github.com/sergeiware/flok/blob/main/changelog.d/registry-git-outlives-caller.fixed.md). Generated from the repository; edits made here are overwritten.

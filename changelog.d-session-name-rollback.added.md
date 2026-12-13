- `ai rollback-names [-o/--output FILE] [-d/--dry-run]` rolls the session-name cutover back: with Dolt writes off, it copies every hold and rename record the Dolt database has and the frozen git tree lacks back onto the tree in one commit. It refuses, writing nothing, when the git ref moved from its frozen tip or a hold or rename cannot be kept there.

---

Source: [`changelog.d/session-name-rollback.added.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/session-name-rollback.added.md). Generated from the repository; edits made here are overwritten.

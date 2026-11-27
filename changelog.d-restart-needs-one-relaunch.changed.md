- Upgrading: an `ai c` session that was already running when you installed this release must be relaunched once (exit it, then run `ai c <name>`) before `ai -X` can restart it in place. Until then `ai -X` refuses it with supervisor-upgrade-required, and now says so plainly with the exact relaunch command.

---

Source: [`changelog.d/restart-needs-one-relaunch.changed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/restart-needs-one-relaunch.changed.md). Generated from the repository; edits made here are overwritten.

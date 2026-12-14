- `migrate-session` hooks now run under a timeout (`timeout_s` in the hook file, 120 seconds by default). A hook that passes it is stopped and reported as a failed run, so a hook waiting on an unreachable service no longer blocks a migration or the `--finish` that `ai c` runs at launch.

---

Source: [`changelog.d/5tg9-hook-timeout.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/5tg9-hook-timeout.fixed.md). Generated from the repository; edits made here are overwritten.

- The statusline's background refreshes (quota, agy quota, cache-hit rate) now claim their lock with an exclusive create, so several renders that find a stale cache at the same moment start one refresh, not several.

---

Source: [`changelog.d/statusline-refresh-lock-atomic.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/statusline-refresh-lock-atomic.fixed.md). Generated from the repository; edits made here are overwritten.

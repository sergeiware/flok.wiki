- A `[retry.<site>]` table with one attempt whose timeout is above `max_total_seconds` now warns that the attempt still gets its full timeout, instead of saying later attempts get less time.
- A `remote: transient: ...` line the git server sends no longer counts as a credential helper's transient marker, so a refused credential behind it is reported at once instead of being retried.

---

Source: [`changelog.d/2f6lq-retry-warning-and-sideband.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/2f6lq-retry-warning-and-sideband.fixed.md). Generated from the repository; edits made here are overwritten.

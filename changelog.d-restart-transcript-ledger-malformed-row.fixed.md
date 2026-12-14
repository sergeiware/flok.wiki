- `ai internal restart-auto` no longer rescans a whole session transcript on every pass when the transcript holds a row that does not parse: the row is skipped and counted, and the scan ledger resumes after it.

---

Source: [`changelog.d/restart-transcript-ledger-malformed-row.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/restart-transcript-ledger-malformed-row.fixed.md). Generated from the repository; edits made here are overwritten.

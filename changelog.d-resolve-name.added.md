- `ai resolve-name TITLE` prints the current title of a session title by following every recorded rename, chained renames included. A title never renamed resolves to itself, a rename ledger that loops is refused with exit 2, and an unreadable registry exits 75 rather than answering. `-j/--json` prints the title, the current title and each rename hop with its status.

---

Source: [`changelog.d/resolve-name.added.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/resolve-name.added.md). Generated from the repository; edits made here are overwritten.

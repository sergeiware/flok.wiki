- `ai sessions list` now supports configurable multi-level grouping (`group_by` as a list or comma-separated keys, defaulting to `["activity", "host"]`) with customizable `[sessions_list.status_groups]`, adds a `REPO` column and `-r`/`--repo` filter, backfills missing client/repo/changed metadata from worktree and name registries, deduplicates rows by canonical session identity, and replaces the synthetic `"remote"` status on inactive peer catalog rows with `"stopped"` (`catalog only`).

---

Source: [`changelog.d/sessions-list-grouping-and-metadata.changed.md`](https://github.com/sergeiware/ai-cli-utils/blob/main/changelog.d/sessions-list-grouping-and-metadata.changed.md). Generated from the repository; edits made here are overwritten.

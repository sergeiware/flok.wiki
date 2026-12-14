# docs/designs/sessions-list-filters-evidence/12-flags-and-sql-combined.txt

```text
$ ai sessions list -t active -c cc -F "host = 'host-b'"
HOST     CLIENT        SESSION      STATUS    CAUSE   CHANGED                RELAUNCH
─────────────────────────────────────────────────────────────────────────────────────
host-b   Claude Code   c-webapp-1   running           2026-01-04T00:00:00Z   auto
2026-12-13 20:08:07 EST [sessions] list: host-b: published snapshot from 2026-01-04T00:00:00Z (344 days old; stale)
$
```

---

Source: [`docs/designs/sessions-list-filters-evidence/12-flags-and-sql-combined.txt`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/docs/designs/sessions-list-filters-evidence/12-flags-and-sql-combined.txt). Generated from the repository; edits made here are overwritten.

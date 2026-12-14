# docs/designs/sessions-list-filters-evidence/07-host-filter.txt

```text
$ ai sessions list -H host-b
HOST     CLIENT        SESSION       STATUS    CAUSE         CHANGED                RELAUNCH
────────────────────────────────────────────────────────────────────────────────────────────
host-b   Claude Code   c-webapp-1    running                 2026-01-04T00:00:00Z   auto
         Codex         cx-webapp-1   running                 2026-01-04T00:00:00Z   auto
         Antigravity   g-webapp-1    exited    manual_exit   2026-01-04T00:00:00Z   auto
         Pi            p-webapp-1    exited    crash         2026-01-04T00:00:00Z   auto
2026-12-13 20:08:05 EST [sessions] list: host-b: published snapshot from 2026-01-04T00:00:00Z (344 days old; stale)
$
```

---

Source: [`docs/designs/sessions-list-filters-evidence/07-host-filter.txt`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/docs/designs/sessions-list-filters-evidence/07-host-filter.txt). Generated from the repository; edits made here are overwritten.

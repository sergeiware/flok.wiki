# docs/designs/sessions-list-filters-evidence/08-name-glob.txt

```text
$ ai sessions list -n 'c-*'
HOST     CLIENT        SESSION         STATUS    CAUSE         CHANGED                RELAUNCH
──────────────────────────────────────────────────────────────────────────────────────────────
host-a   Claude Code   c-myproject-1   running                 2026-12-13T20:00:00Z   auto
         Claude Code   c-myproject-4   exited    manual_exit   2026-12-13T23:00:00Z   auto
         Claude Code   c-myproject-5   stopped

host-b   Claude Code   c-webapp-1      running                 2026-01-04T00:00:00Z   auto
2026-12-13 20:08:05 EST [sessions] list: host-b: published snapshot from 2026-01-04T00:00:00Z (344 days old; stale)
$
```

---

Source: [`docs/designs/sessions-list-filters-evidence/08-name-glob.txt`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/docs/designs/sessions-list-filters-evidence/08-name-glob.txt). Generated from the repository; edits made here are overwritten.

# docs/designs/sessions-list-filters-evidence/06-client-claude-code.txt

```text
$ ai sessions list --client "Claude Code"
HOST     CLIENT        SESSION         STATUS    CAUSE         CHANGED                RELAUNCH
──────────────────────────────────────────────────────────────────────────────────────────────
host-a   Claude Code   c-myproject-1   running                 2026-12-13T20:00:00Z   auto
         Claude Code   c-myproject-4   exited    manual_exit   2026-12-13T23:00:00Z   auto
         Claude Code   c-myproject-5   stopped

host-b   Claude Code   c-webapp-1      running                 2026-01-04T00:00:00Z   auto
2026-12-13 20:08:04 EST [sessions] list: host-b: published snapshot from 2026-01-04T00:00:00Z (344 days old; stale)
$
```

---

Source: [`docs/designs/sessions-list-filters-evidence/06-client-claude-code.txt`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/docs/designs/sessions-list-filters-evidence/06-client-claude-code.txt). Generated from the repository; edits made here are overwritten.

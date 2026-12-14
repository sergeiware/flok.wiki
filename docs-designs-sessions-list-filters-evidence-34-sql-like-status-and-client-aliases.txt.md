# docs/designs/sessions-list-filters-evidence/34-sql-like-status-and-client-aliases.txt

```text
$ ai sessions list -F "status LIKE 'active' AND client LIKE 'cx'"
HOST     CLIENT   SESSION          STATUS    CAUSE   CHANGED                RELAUNCH
────────────────────────────────────────────────────────────────────────────────────
host-a   Codex    cx-myproject-2   running           2026-12-13T21:00:00Z   auto

host-b   Codex    cx-webapp-1      running           2026-01-04T00:00:00Z   auto
2026-12-13 20:08:19 EST [sessions] list: host-b: published snapshot from 2026-01-04T00:00:00Z (344 days old; stale)
$
```

---

Source: [`docs/designs/sessions-list-filters-evidence/34-sql-like-status-and-client-aliases.txt`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/docs/designs/sessions-list-filters-evidence/34-sql-like-status-and-client-aliases.txt). Generated from the repository; edits made here are overwritten.

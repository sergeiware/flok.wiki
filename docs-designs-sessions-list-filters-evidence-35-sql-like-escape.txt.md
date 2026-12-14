# docs/designs/sessions-list-filters-evidence/35-sql-like-escape.txt

```text
$ ai sessions list -S host -F "name LIKE '%#_%' ESCAPE '#'"
HOST     CLIENT        SESSION      STATUS   CAUSE         CHANGED                RELAUNCH
──────────────────────────────────────────────────────────────────────────────────────────
host-a   Claude Code   c-my_app-1   exited   manual_exit   2026-12-13T18:00:00Z   auto
$ ai sessions list -S host -F "name LIKE 'c-my_app-%'"
HOST     CLIENT        SESSION      STATUS   CAUSE         CHANGED                RELAUNCH
──────────────────────────────────────────────────────────────────────────────────────────
host-a   Claude Code   c-my_app-1   exited   manual_exit   2026-12-13T18:00:00Z   auto
         Claude Code   c-myxapp-1   exited   manual_exit   2026-12-13T18:00:00Z   auto
$ ai sessions list -S host -F "name LIKE '%#%%' ESCAPE '#'"
HOST     CLIENT        SESSION      STATUS   CAUSE         CHANGED                RELAUNCH
──────────────────────────────────────────────────────────────────────────────────────────
host-a   Claude Code   c-50%off-1   exited   manual_exit   2026-12-13T18:00:00Z   auto
$ ai sessions list -S host -F "name LIKE 'c-50%off-%'"
HOST     CLIENT        SESSION      STATUS   CAUSE         CHANGED                RELAUNCH
──────────────────────────────────────────────────────────────────────────────────────────
host-a   Claude Code   c-50%off-1   exited   manual_exit   2026-12-13T18:00:00Z   auto
         Claude Code   c-50off-1    exited   manual_exit   2026-12-13T18:00:00Z   auto
         Claude Code   c-50xoff-1   exited   manual_exit   2026-12-13T18:00:00Z   auto
$
```

---

Source: [`docs/designs/sessions-list-filters-evidence/35-sql-like-escape.txt`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/docs/designs/sessions-list-filters-evidence/35-sql-like-escape.txt). Generated from the repository; edits made here are overwritten.

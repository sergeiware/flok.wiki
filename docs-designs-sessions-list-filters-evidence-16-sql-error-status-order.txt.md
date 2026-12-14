# docs/designs/sessions-list-filters-evidence/16-sql-error-status-order.txt

```text
$ ai sessions list -F "status > 'running'"
2026-12-13 20:08:09 EST [cli] usage: Usage: ai sessions list [OPTIONS]
2026-12-13 20:08:09 EST [cli] usage: Try 'ai sessions list -h' for help.
2026-12-13 20:08:09 EST [cli] usage: Error: -F/--sql-filter: status supports =, !=, IN and LIKE, not > (position 8)
$
```

---

Source: [`docs/designs/sessions-list-filters-evidence/16-sql-error-status-order.txt`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/docs/designs/sessions-list-filters-evidence/16-sql-error-status-order.txt). Generated from the repository; edits made here are overwritten.

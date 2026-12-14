# docs/designs/sessions-list-filters-evidence/14-sql-error-syntax.txt

```text
$ ai sessions list -F "client = 'codex' extra"
2026-12-13 20:08:08 EST [cli] usage: Usage: ai sessions list [OPTIONS]
2026-12-13 20:08:08 EST [cli] usage: Try 'ai sessions list -h' for help.
2026-12-13 20:08:08 EST [cli] usage: Error: -F/--sql-filter: unexpected 'extra' at position 18
$
```

---

Source: [`docs/designs/sessions-list-filters-evidence/14-sql-error-syntax.txt`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/docs/designs/sessions-list-filters-evidence/14-sql-error-syntax.txt). Generated from the repository; edits made here are overwritten.

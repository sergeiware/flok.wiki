# docs/designs/sessions-list-filters-evidence/21-json-refuses-filter.txt

```text
$ ai sessions list -j -t active
2026-12-13 20:08:11 EST [cli] usage: Usage: ai sessions list [OPTIONS]
2026-12-13 20:08:11 EST [cli] usage: Try 'ai sessions list -h' for help.
2026-12-13 20:08:11 EST [cli] usage: Error: -j/--json prints this host's registry records unfiltered; drop -t, -c, -H, -n, -F and -C, or -j
$
```

---

Source: [`docs/designs/sessions-list-filters-evidence/21-json-refuses-filter.txt`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/docs/designs/sessions-list-filters-evidence/21-json-refuses-filter.txt). Generated from the repository; edits made here are overwritten.

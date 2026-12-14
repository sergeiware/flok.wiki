# docs/designs/sessions-list-filters-evidence/32-config-invalid-filter.txt

```text
$ sessions-config
[sessions_list]
filter = "client = 'emacs'"
$ ai sessions list
2026-12-13 20:08:17 EST [cli] usage: Usage: ai sessions list [OPTIONS]
2026-12-13 20:08:17 EST [cli] usage: Try 'ai sessions list -h' for help.
2026-12-13 20:08:17 EST [cli] usage: Error: [sessions_list] filter in /tmp/example.yb8XgN/main/config/ai-cli-utils/config.toml: unknown client 'emacs'; clients: claude-code (claude, cc, c); codex (cx)
; antigravity (agy, g); pi (p), or the CLIENT column text
$
```

---

Source: [`docs/designs/sessions-list-filters-evidence/32-config-invalid-filter.txt`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/docs/designs/sessions-list-filters-evidence/32-config-invalid-filter.txt). Generated from the repository; edits made here are overwritten.

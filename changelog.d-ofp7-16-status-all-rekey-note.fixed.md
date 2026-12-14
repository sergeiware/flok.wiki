- `ai migrate-session --status --all` no longer re-plans a finished migration as partial with `beads issue (would do)` when a store-text scrub rewrote the session names in its re-key comment. A re-key comment with other names counts when the store dates it at or after the pair's first ledger row.
- The re-plan behind `--status --all`, `--finish` and the launch guard now prints timed progress for its resume and transcript-record planning steps, which ran silent for several seconds.

---

Source: [`changelog.d/ofp7-16-status-all-rekey-note.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/ofp7-16-status-all-rekey-note.fixed.md). Generated from the repository; edits made here are overwritten.

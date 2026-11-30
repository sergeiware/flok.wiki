- Add a bounded follow-up snapshot pass in `reap_verified_processes` to reap owned descendants forked after initial enumeration that remain reachable through a live pinned ancestor (skipping older processes on recycled parent PIDs), and return the target argv index from `_parse_python_invocation` so option values matching `coverage` do not confuse `_coverage_run_target`.

---

Source: [`changelog.d/process-leak-guard-followup.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/process-leak-guard-followup.fixed.md). Generated from the repository; edits made here are overwritten.

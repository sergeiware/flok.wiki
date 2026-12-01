- `pytest_select_plan` no longer fails a pull-request run when a selected test file skips itself at module level, as POSIX-only modules do on Windows. Under pytest-xdist that refusal had surfaced as `INTERNALERROR> assert not crashitem` seconds into every shard; a selected file that really collects nothing now stops an xdist run with the plugin's own usage error naming the file.

---

Source: [`changelog.d/select-plan-module-skip-xdist.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/select-plan-module-skip-xdist.fixed.md). Generated from the repository; edits made here are overwritten.

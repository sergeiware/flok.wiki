- The session health observer now reads host memory pressure first and skips the full guarded check at or above `restart_session.health.pressure_skip_avg10` (default 10.0, 0 disables). The cheap `/proc` metrics still run, and the log line records `evaluated: false` with the refusal `host-pressure`.

---

Source: [`changelog.d/health-pressure-skip.added.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/health-pressure-skip.added.md). Generated from the repository; edits made here are overwritten.

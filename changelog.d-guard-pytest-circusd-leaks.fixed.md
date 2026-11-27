- Guard pytest runs against leaking `circusd` daemons: block unmocked `circusd` spawns at the test process boundary, provide pidfile-based daemon+watcher teardown helpers, and fail/reap any surviving pytest-path `circusd` at session finish.

---

Source: [`changelog.d/guard-pytest-circusd-leaks.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/guard-pytest-circusd-leaks.fixed.md). Generated from the repository; edits made here are overwritten.

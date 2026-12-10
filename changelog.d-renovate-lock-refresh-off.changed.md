- Renovate no longer opens its weekly `uv.lock` refresh pull request. A refreshed lock rewrites the lock's top-level keys, which the test selector refuses on a pull request as a global-impact change, so that pull request could never merge.

---

Source: [`changelog.d/renovate-lock-refresh-off.changed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/renovate-lock-refresh-off.changed.md). Generated from the repository; edits made here are overwritten.

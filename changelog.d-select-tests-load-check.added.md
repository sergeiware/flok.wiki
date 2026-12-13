- The pre-push `selected-tests` hook runs the command in `SELECT_TESTS_ADMIT`, when set, before each pytest run; on a non-zero exit `[local] on_hold` runs that batch at `-n 0` (`serial`, the default) or refuses the push (`defer`).

---

Source: [`changelog.d/select-tests-load-check.added.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/select-tests-load-check.added.md). Generated from the repository; edits made here are overwritten.

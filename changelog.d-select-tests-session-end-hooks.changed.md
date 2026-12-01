- A pull request that changes root-conftest code only the session-end hooks reach (`pytest_sessionfinish`, `pytest_unconfigure`, `pytest_terminal_summary`), such as the process-leak guard, is no longer refused: it selects the tests naming that code, and its own selected run exercises the hook on every OS. Code an earlier hook, an autouse fixture or import-time code also reaches still fails the plan. The hook list is `[hooks] session_end` in `config/test-selection.toml`.

---

Source: [`changelog.d/select-tests-session-end-hooks.changed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/select-tests-session-end-hooks.changed.md). Generated from the repository; edits made here are overwritten.

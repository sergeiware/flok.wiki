- Harden the pytest session-finish process-leak sweep with fresh per-controller `AI_CLI_PYTEST_RUN_ID` run markers propagated explicitly to xdist workers (tests building a clean `env={...}` from scratch must forward `AI_CLI_PYTEST_RUN_ID`), pre-test worker state-root registration surviving worker crashes, Linux fork-only descendant detection, identity-pinned `psutil.Process` reaping with descendant ownership checks and no `killpg`, allowlisted category labels plus explicit `unconfirmed` reporting for access-denied targets, resilient pre-shutdown child capture in `test_windows_psmux_interrupt.py`, and launch/socket-bound AST ownership checks.

---

Source: [`changelog.d/harden-pytest-process-leak-sweep.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/harden-pytest-process-leak-sweep.fixed.md). Generated from the repository; edits made here are overwritten.

- A pull request's CI run never runs the whole test suite. A change to the CI workflows or the test selector runs that area's contract tests. A change that reaches every test (the root conftest, a root pytest plugin, the lock file, the interpreter pin or the non-lint parts of `pyproject.toml`) waits with a `global-impact` entry until green `workflow_dispatch` full runs of `ci.yml`, `ci-macos.yml` and `ci-windows.yml` exist on a commit with the same tree; the plan job reads them from the Actions API and records the accepting run ids.

---

Source: [`changelog.d/select-tests-no-full-suite-on-pull-requests.changed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/select-tests-no-full-suite-on-pull-requests.changed.md). Generated from the repository; edits made here are overwritten.

- A pull request's CI run never runs the whole test suite. A change to the CI workflows or the test selector runs that area's contract tests. A change that reaches every test (the root conftest, a root pytest plugin, the lock file, the interpreter pin or the non-lint parts of `pyproject.toml`) fails the plan with a `global-impact` entry, and no full run, dispatched or otherwise, is accepted in its place: the change has to be split or bounded.

---

Source: [`changelog.d/select-tests-no-full-suite-on-pull-requests.changed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/select-tests-no-full-suite-on-pull-requests.changed.md). Generated from the repository; edits made here are overwritten.

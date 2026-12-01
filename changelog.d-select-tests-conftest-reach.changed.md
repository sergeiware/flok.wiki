- A pull request that changes a name the root conftest uses is no longer refused outright: the test plan selects every test that requests a conftest fixture or calls a conftest helper reaching that name, plus the tests the module's own rules select. Only a name an autouse fixture, a pytest hook or the conftest's import-time code reaches, a module-level statement in a module the conftest loads, or a reference the planner cannot follow still fails the plan. A change to the `pytest_select_plan` plugin selects the plugin's own tests instead of failing the plan.

---

Source: [`changelog.d/select-tests-conftest-reach.changed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/select-tests-conftest-reach.changed.md). Generated from the repository; edits made here are overwritten.

- A pull request that edits `tests/conftest.py` is no longer refused outright: an edit to a plain helper, a non-autouse fixture or a call-free assignment selects the tests that name it and the conftest code reaching it. An edit to a hook, an autouse fixture, a helper one of those reaches, an import or other import-time code still fails the plan. A body change to a function an autouse fixture only patches out, such as `patch("pkg.mod.name")`, no longer reaches every test; renaming or removing it still does.

---

Source: [`changelog.d/select-tests-conftest-edits.changed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/select-tests-conftest-edits.changed.md). Generated from the repository; edits made here are overwritten.

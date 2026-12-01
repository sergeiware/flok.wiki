- A `uv.lock` change to a command-line tool nothing imports, such as ruff, pyright, pre-commit or copier, or to a package one of them depends on, now selects the tests that run that tool, declared under `[[lock_packages]]` in `config/test-selection.toml`, instead of failing the plan as unknown impact. An undeclared one still fails. A package imported as `from parent import name` now counts as imported under `parent.name`.

---

Source: [`changelog.d/select-tests-lock-tool-rows.changed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/select-tests-lock-tool-rows.changed.md). Generated from the repository; edits made here are overwritten.

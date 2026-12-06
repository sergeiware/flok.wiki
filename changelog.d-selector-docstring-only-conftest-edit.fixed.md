- `scripts/select_tests.py plan` no longer fails a pull request whose only change to a pytest hook, an autouse fixture or other code the root conftest runs is to docstrings or comments; any other change to the code still fails closed.

---

Source: [`changelog.d/selector-docstring-only-conftest-edit.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/selector-docstring-only-conftest-edit.fixed.md). Generated from the repository; edits made here are overwritten.

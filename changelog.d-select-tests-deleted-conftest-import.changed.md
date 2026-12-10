- The test selector plans a top-level import deleted from the root conftest as the names it bound, when every module it named still loads through the conftest's other imports. An added or changed import, or one whose module would stop loading, still fails the plan as global impact.

---

Source: [`changelog.d/select-tests-deleted-conftest-import.changed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/select-tests-deleted-conftest-import.changed.md). Generated from the repository; edits made here are overwritten.

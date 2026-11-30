- Add `scripts/select_tests.py miss-report`, which reads the JUnit XML of a failed full run, re-plans the pushed commit's own change and classifies each failing test file as selected on the pull request, not selected (naming the changed paths and the `[[map]]` row that would have selected it) or, for a scheduled run with no change since the last green run, environment drift.

---

Source: [`changelog.d/selection-miss-report.added.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/selection-miss-report.added.md). Generated from the repository; edits made here are overwritten.

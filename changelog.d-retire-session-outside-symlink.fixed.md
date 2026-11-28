- `ai retire-session` now accepts a symlink that points outside an interrupted checkout, such as a provisioned `.venv` link, when proving the checkout never started: removal unlinks it and leaves its target in place.

---

Source: [`changelog.d/retire-session-outside-symlink.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/retire-session-outside-symlink.fixed.md). Generated from the repository; edits made here are overwritten.

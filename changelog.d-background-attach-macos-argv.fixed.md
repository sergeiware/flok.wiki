- Relaunching a session whose agent was moved to the background no longer fails on macOS when another process's arguments cannot be read. psutil can raise `SystemError` there rather than `AccessDenied`, and that one process ended the search for the host of the background copy; it is now skipped.

---

Source: [`changelog.d/background-attach-macos-argv.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/background-attach-macos-argv.fixed.md). Generated from the repository; edits made here are overwritten.

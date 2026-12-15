- The guarded session restart now counts a background task as finished when it was stopped with TaskStop, when its Monitor expired, or when Claude Code reported it stopped, including tasks left over from a previous session. Before, each of these left the task open, so the restart refused for the rest of the agent process. Only the stop or expiry of that same task id counts.

---

Source: [`changelog.d/y2bz4-restart-stop-endings.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/y2bz4-restart-stop-endings.fixed.md). Generated from the repository; edits made here are overwritten.

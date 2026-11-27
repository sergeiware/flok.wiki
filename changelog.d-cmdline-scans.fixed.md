- On macOS, one process whose arguments psutil cannot read (a `SystemError` from `sysctl`) no longer ends the process scans in `ai iterm2 sessions --adopt`, `ai cdp start` and bare-mode session slot allocation; that process is skipped and the scan goes on. Session liveness checks count such a process as unreadable, the same as one they are denied access to, instead of failing.

---

Source: [`changelog.d/cmdline-scans.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/cmdline-scans.fixed.md). Generated from the repository; edits made here are overwritten.

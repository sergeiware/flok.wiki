- Resolve Antigravity headless print mode (for example `ai g 1 -- --print --mode plan "prompt"`) to bare mode before the tmux preflight and client/server version-mismatch gate so synchronous piped print runs never probe tmux or fail on a mismatched tmux server.

---

Source: [`changelog.d/agy-print-skips-tmux-version-gate.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/agy-print-skips-tmux-version-gate.fixed.md). Generated from the repository; edits made here are overwritten.

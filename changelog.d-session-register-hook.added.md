- Codex (`ai cx`) and Antigravity (`ai g`) sessions now run an optional `[session_register] command` from their session-start hook once the launch is confirmed, with `{client}` replaced by `codex` or `agy`, so a deployment's session registry learns each new session without a manual step. A failing command prints one warning and the session still starts; unset, nothing runs.

---

Source: [`changelog.d/session-register-hook.added.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/session-register-hook.added.md). Generated from the repository; edits made here are overwritten.

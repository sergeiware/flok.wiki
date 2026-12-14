- The optional wake sidecar now runs through the `agent-wake` command on `PATH`, using `agent-wake service ensure --json` and `agent-wake service show --json`, with `agent-wake service watch --session <name>` as the per-session watcher. The launcher no longer looks for `scripts/wake_sidecar_cli.py` in the `[project] environment_repo` checkout. When `[sidecar] enabled = true` and `agent-wake` is missing, the launch prints one notice naming the `uv tool install` command and continues.

---

Source: [`changelog.d/zf1ln-agent-wake-service.changed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/zf1ln-agent-wake-service.changed.md). Generated from the repository; edits made here are overwritten.

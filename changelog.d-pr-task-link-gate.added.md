- Add `scripts/pr_task_link.py` (`check-push` and `link`), `config/task-gate.toml`, and the `pr-task-link` pre-push hook so new `wt/*` branches must name one open Beads task (with per-segment held-branch exemptions and fail-closed store checks) and PRs can attach `pr:ai-cli-utils#<N>` labels idempotently.

---

Source: [`changelog.d/pr-task-link-gate.added.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/pr-task-link-gate.added.md). Generated from the repository; edits made here are overwritten.

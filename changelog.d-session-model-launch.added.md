- Read `${XDG_CONFIG_HOME:-~/.config}/ai-fleet/session-model.json` (schema 1) at launch time and apply host default model and reasoning-effort flags across Claude Code (`ai c`), Codex (`ai cx`), and Antigravity (`ai g`) for both ordinary and firstmate sessions while always letting explicit user overrides win and failing open when the policy file is absent or unreadable.

---

Source: [`changelog.d/session-model-launch.added.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/session-model-launch.added.md). Generated from the repository; edits made here are overwritten.

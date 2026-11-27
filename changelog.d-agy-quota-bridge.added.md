- `ai quota` now ingests Antigravity (`agy`) `statusLine` quota payloads into `~/.local/state/ai-cli/agy-quota.json` using canonical `seven_day` / `five_hour` window names (preserving `unknown` for absent, disabled, stale, or incomparable routes), publishes fresh readings to NATS via `ai quota publish`, exposes structured JSON via `ai quota status -j/--json`, renders pace-colored `agyWk`/`agy5h` segments via `ai quota statusline-part -p/--provider agy` (automatically displayed in `statusline-command.sh` when present), and provides a drop-in single-line `agy` TUI renderer via `ai quota render-statusline`.

---

Source: [`changelog.d/agy-quota-bridge.added.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/agy-quota-bridge.added.md). Generated from the repository; edits made here are overwritten.

- Every Claude Code launch passes `--append-system-prompt-file ~/.claude/system-prompt-append.md` when that file exists. Set `[claude] append_system_prompt_file` in `config.toml` to another path, or to `""` to turn it off; a path you set that does not exist prints one warning and the launch continues without it. An `--append-system-prompt-file` or `--append-system-prompt` on the command line replaces it.

---

Source: [`changelog.d/claude-append-system-prompt-file.added.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/claude-append-system-prompt-file.added.md). Generated from the repository; edits made here are overwritten.

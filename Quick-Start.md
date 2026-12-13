## Quick Start

```bash
# Verify install
ai --version

# Check the native tools sessions need (tmux, zsh, the agent CLIs) and install what it can
ai doctor

# Register the current repository once with a short session/task prefix
ai register -p . -x myproj

# Launch Claude Code session 1
ai c 1

# Launch a second session in parallel (isolated worktree)
ai c 2

# Launch Antigravity (agy) session
ai g research

# Launch pi or Codex session
ai p planning
ai cx review

# Resume a disconnected session
ai c -r 1

# Run a session on your remote dev server
ai c -R 1

# Sync Claude Code memory to another machine
ai sync push
```

---

Source: [`README.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/README.md). Generated from the repository; edits made here are overwritten.

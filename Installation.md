## Installation

### macOS and Linux

Install [uv](https://docs.astral.sh/uv/) with your OS package manager first:

```bash
# macOS
brew install uv
# Debian/Ubuntu
sudo apt install uv
# Fedora
sudo dnf install uv
```

Then install the package:

```bash
uv tool install ai-cli-utils
```

Or with pipx:

```bash
pipx install ai-cli-utils
```

If `ai` is not on your `PATH` after installing (common on a fresh macOS shell), run `uv tool update-shell` (or `pipx ensurepath`) and open a new terminal.

### Windows (experimental)

Windows use via [MSYS2](https://www.msys2.org/) + Git Bash is experimental. The
Windows-specific session-launch paths exist, but real tmux-server integration and
the interactive launch lifecycle (keyboard interrupts, bare-mode display, and
stale-worktree recovery) are not verified on Windows. That integration suite is
skipped after it hung in Windows CI. Use the following setup with that limitation
in mind. Before installing:

1. Install [MSYS2](https://www.msys2.org/) and add it to your PATH.
2. Install tmux inside MSYS2: `pacman -S tmux`
3. Install Python 3.14 from [python.org](https://www.python.org/downloads/) (the standard Windows installer).
4. Install [uv](https://docs.astral.sh/uv/) from PowerShell:

   ```powershell
   powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
   ```

5. Restart Git Bash, then install the package: `uv tool install ai-cli-utils` (or `pipx install ai-cli-utils`)

#### Notifications and the event bus on Windows

Toast notifications need no extra install: the toast library, Windows-Toasts, is a
Windows-only dependency of the base package. A notification sent with a link opens
it when the toast is clicked, even after the command that sent it has exited:

```bash
ai notifications send -t "Build finished" -b "All tests passed" -u https://example.com/pr/1
```

A link's scheme must be listed in `[notifications] url_schemes` (`https`, `http`,
`file` and `vscode` by default). A link with any other scheme is dropped, and the
notification is sent without it.

Windows attributes these toasts to Command Prompt unless they carry a registered
app identity (an AUMID). To show your own name, register one with the
`register_hkey_aumid` command that ships with Windows-Toasts. It writes under your
own user's registry keys and needs no administrator rights. From PowerShell:

```powershell
uvx --from windows-toasts register_hkey_aumid --app_id ExampleCompany.AiCliUtils --name "ai-cli-utils"
```

Add `--icon C:\path\to\icon.ico` to show an icon, and run the same command with
`--remove` in place of `--name` to undo it. Then set the AUMID in `config.toml`:

```toml
[notifications.windows]
app_id = "ExampleCompany.AiCliUtils"
```

With `app_id` empty, the default, toasts use the library's default identity.

On Windows the event bus defaults to the local SQLite backend, so heartbeats,
session events and sync notifications work without a NATS server and open no
port. `[messaging] backend = "auto"` resolves to `local` on Windows and to `nats`
on Linux and macOS. The local bus keeps its events in
`%LOCALAPPDATA%\ai-cli-utils\bus\events.db` and reaches only processes on the same
machine; git sync still carries state between machines. To use a NATS server on
Windows instead, set:

```toml
[messaging]
backend = "nats"
```

The key is read each time a command opens the bus, so the next command uses the
new value. For a NATS server on another host, forward its port yourself, for
example with `ssh -NL 4222:localhost:4222 user@nats.example.com`, and keep
`backend = "nats"`.

### Install from a local clone

Install uv first using the instructions for your operating system above, then clone and install the repository.

#### macOS and Linux

```bash
git clone <repository-url>
cd ai-cli-utils
uv tool install .
ai --version
```

#### Windows (MSYS2 / Git Bash)

After installing uv from PowerShell, open Git Bash and run:

```bash
git clone <repository-url>
cd ai-cli-utils
uv tool install .
ai --version
```

**Unavailable or unverified on Windows:**

- Real tmux-server session integration, including keyboard interrupts, bare-mode
  display, and stale-worktree recovery (unverified; automated coverage is skipped)
- `ai c -R` / remote sessions (requires SSH + mosh)
- `ai tunnel` (requires autossh)
- iTerm2 color slot management (macOS-only)

## Requirements

- Python 3.11 or newer. `requires-python` is `>=3.11`, with no upper bound, so a new Python release
  does not make an already-published version uninstallable. Development and CI run on 3.14 alone —
  that is a separate decision about this repository, not a restriction on installing the package —
  and the shipped source is byte-compiled on 3.11 in CI so the wider claim stays falsifiable.
- [tmux](https://github.com/tmux/tmux) (optional but the default — auto-installed on first launch where a package manager can do it unattended, and a tmux that is installed but cannot load a shared library is repaired by pointing the dynamic loader at the library where it actually is, re-derived on every launch so a wiped system directory heals itself. A launch that still cannot use tmux continues in bare mode, naming the library it could not find. Set `AI_CLI_LIBRARY_PATH` to add a library directory the search does not know about. On Windows, psmux is a native tmux-compatible multiplexer that answers to `tmux`, and is used when installed; nothing installs one unattended there, so a Windows host without psmux (or a WSL/MSYS2 tmux) runs in bare mode: `[session] use_tmux = false`. Where more than one build answers to `tmux`, `[tmux] binary` names the one every call runs. Native Windows also has no pty API, so there the harness cannot drive compaction (the engine's own auto-compact still runs); a launch says so only under `-v`, and `ai doctor` reports it as its `compact` row)
- `zsh` **or** `bash` — the tmux session pane runs the generated session script under zsh when it is installed, and falls back to bash otherwise
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code), Antigravity (`agy`), [pi](https://github.com/badlogic/pi-mono), and/or [Codex](https://developers.openai.com/codex/cli/)
- [direnv](https://direnv.net/) (optional — when installed, sessions start under `direnv exec` so the project `.envrc` is loaded; sessions start normally without it)
- [mosh](https://mosh.org/) (optional, for remote sessions — falls back to SSH; Linux/macOS only)
- [autossh](https://www.harding.motd.ca/autossh/) (optional, for `ai tunnel` — `brew install autossh` / `apt install autossh`; Linux/macOS only)
- [NATS](https://nats.io/) (optional — enables fleet messaging, sync watch, and session events; see [NATS Setup Guide](docs-guides-nats-setup))

---

Source: [`README.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/README.md). Generated from the repository; edits made here are overwritten.

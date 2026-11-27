## Configuration

### Claude Code Session Config

This repo ships two Claude Code session config files:

- **`CLAUDE.md`** — lean config for users with a shared `~/projects/CLAUDE.md` (managed platform setup), where global AI orchestration rules are inherited from there.
- **`CLAUDE-full.md`** — standalone config with all rules included, for everyone else.

After installing, run `ai setup` once to automatically detect your environment and configure the right file:

```bash
ai setup
```

`ai setup` checks for a shared `~/projects/CLAUDE.md`. If found, it confirms the lean `CLAUDE.md` is correct and takes no action. If not found, it copies `CLAUDE-full.md` → `CLAUDE.md` and marks the file as `assume-unchanged` in git so it won't show as locally modified.

### Tool Config

Configuration lives in `~/.config/ai-cli-utils/config.toml` (on Windows, `config.toml` in the ai-cli-utils folder under `%APPDATA%`). A default config is created on first run. An older `~/.config/ai-cli/` directory is moved to the new name on first use.

```toml
[project]
main_project = "myproject"     # default project directory under ~/projects/
# environment_repo = "myenv"   # sibling repo with your shared tooling (host aliases, dolt_server.py, wake sidecar)

[remote]
default = "server"             # used by `ai c -R`

[remote.machines.server]
host = "1.2.3.4"               # remote dev server
user = "ubuntu"
transport = "mosh"              # "mosh" (default) or "ssh"
# port = 22
# identity_file = "~/.ssh/id_ed25519"

[worktree]
enabled = true                 # git worktree isolation per session
# marker_prefix = "myenv"      # git-config marker namespace `ai migrate-session` rewrites

[machine]
# marker_file = "/etc/myenv/machine"  # host-id file, read when AI_HOST is unset

[chief_of_staff]               # see "Chief-of-staff session"; required by `ai cos`
# project = "myenv"
# session_name = "chief"
# instance_key_prefix = "example-chief"
# homes_dir = "myenv/chief-of-staff"
# command_aliases = ["mychief"]
# flag_aliases = ["mychief"]

[worktree_upstream]
# Integration branch for session worktrees, keyed by repository directory name.
# Omit a repository to use the branch its own checkout is on.
# myproject = "workspace"

[session]
# Limits launch-time auxiliary-state housekeeping only; it never ends tmux sessions.
stale_session_timeout = 15

[stale_session_reaper]
# `ai c` starts this independent watcher when needed; observe is the safe default.
mode = "observe"
# Set `mode = "reap"` only after reviewing observe-mode logs.
stale_after_seconds = 600

[sidecar]
enabled = false                # opt in to the optional wake sidecar
mode = "machine"              # "machine", "session", or "both"
boot = false                   # true when the operating system starts it

[sync]
remote_host = "user@host"      # for cross-machine sync

[behavior]
notify_on_exit = true          # desktop notifications on task completion

[update]
# extra_venvs = []             # optional: additional venv paths to reinstall into after 'ai update'
```

On a local session launch, `ai` asks the `[project] environment_repo` checkout to ensure its
machine wake sidecar is running. That checkout's machine profile is authoritative when
present, so the local `[sidecar]` values are ignored. The check is bounded, never runs
for remote launches, and never blocks a session after a sidecar failure. Without a
sidecar implementation, setting `enabled = true` prints one notice and continues.

With `mode = "session"`, each new local tmux session gets a detached `wake-watch`
window running the watcher for that session's name. The window keeps the main window
selected and restarts the watcher two seconds after any exit. `mode = "both"` also
starts the session watcher alongside the machine sidecar. Reattaching leaves existing
windows alone. Bare launches, remote launches, and Windows do not create watcher windows.
The optional sidecar CLI must be installed for either watcher mode to run.

To add another machine, give it a short alias and select it for one launch with
`ai c -R -m alias` (or `ai c --remote --remote-machine alias`). `-R` alone uses
`[remote] default`. Existing flat `[remote]` configurations remain supported as
one implicit default machine.

### Output configuration

An `[output]` table in `config.toml` controls every element of every line an `ai`
command prints: which elements appear, their order, the delimiters around them,
their colours and the patterns their values must match. Without the table, lines
render as shown under [Launch output](#launch-output). Any key you set overrides the
shipped default of the same name; the rest keep their defaults. The shipped defaults,
which list every key:

```toml
[output]
order = ["datetime", "tag", "operation", "level", "description"]
separator = " "

[output.elements.datetime]
enabled = true
format = "%Y-%m-%d %H:%M:%S %Z"
timezone = "America/New_York"
prefix = ""
suffix = ""
style = "dim"
pattern = '^\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2} [A-Z]{2,5}$'

[output.elements.tag]
enabled = true
prefix = "["
suffix = "]"
style = "bold blue"
pattern = '^[a-z0-9_-]+$'

[output.elements.tag.styles]
# transport = "bold magenta"

[output.elements.operation]
enabled = true
required = true
default = "general"
prefix = ""
suffix = ":"
style = "bold cyan"
pattern = '^[a-z][a-z0-9-]*$'
vocabulary = [
    "start", "request", "host", "install", "update", "reexec", "remote", "probe", "transport", "extension",
    "connect", "reconnect", "auth-wait", "session", "worktree", "terminal", "tmux", "direnv",
    "mode", "handoff", "ensure", "reload", "config", "load", "plan", "cleanup", "exit", "general",
    "adopt", "allocate", "apply", "attach", "audit", "check", "compact", "configure", "heartbeat",
    "history", "lease", "list", "migrate", "notify", "open", "profiles", "prune", "pull", "push",
    "refresh", "register", "repair", "report", "resolve", "restore", "resume", "retire", "scrape",
    "set", "stage", "status", "stop", "sync", "translate", "usage", "validate", "watch",
    "add", "remove", "spare", "reconcile", "release", "reassign", "locate", "publish",
]

[output.elements.operation.styles]
handoff = "bold green"

[output.elements.level]
enabled = true
show = ["warning", "error"]
prefix = ""
suffix = ":"
style = ""

[output.elements.level.styles]
warning = "bold yellow"
error = "bold red"

[output.elements.description]
enabled = true
prefix = ""
suffix = ""
style = ""
pattern = '^[^\x00-\x1f\x7f]*$'

[output.progress.reload]
warn_after = 3
error_after = 6

[output.sinks.terminal]
enabled = true

[output.sinks.file]
enabled = true
min_level = "detail"

[output.sinks.telemetry]
enabled = true
min_level = "warning"
```

- `order` lists the elements left to right, and `separator` goes between two that
  are present. An element left out of `order` does not appear. `order` must include
  `description` and may name each element once.
- `elements` holds one table per element. Each element has `enabled`, `prefix` and
  `suffix` (the delimiters written around its value) and `style`.
- `style` is a [Rich style](https://rich.readthedocs.io/en/stable/style.html): attributes
  such as `bold`, `dim`, `italic` and `underline`, a named colour, `color(n)` for the
  256-colour palette, or `#rrggbb`. Rich downgrades a colour the terminal cannot show.
  Colour reaches a terminal only; a pipe, a log file or `NO_COLOR` gets plain text.
- `styles` in the `tag`, `operation` and `level` tables overrides `style` for one tag,
  operation or level by name, for example `transport = "bold magenta"`.
- `pattern` is a regular expression a value must match, checked when the table is
  read. The `tag` pattern must match every tag the package uses. The `operation`
  pattern must match every name in its `vocabulary`. The `datetime` pattern must
  match what `format` renders. The `description` pattern must compile.
- `datetime` is the time a line was produced. `format` is a strftime format using
  the directives every platform supports (`%a %A %b %B %c %d %f %H %I %j %m %M %p
  %S %U %w %W %x %X %y %Y %z %Z %%`). `timezone` is `UTC`, `local` or an IANA zone
  name such as `Europe/Berlin`. The default is `America/New_York`; set
  `timezone = "local"` for the host's own zone. `%Z` shows the zone's abbreviation, so
  a line always says which zone its time is in. The session script's own plain lines,
  printed when the renderer cannot run, use the same format and zone. For a shorter line, set
  `format = "%H:%M:%S"` together with `pattern = '^\d{2}:\d{2}:\d{2}$'`, or turn the
  element off with `enabled = false`. A `format` that renders empty or fails the
  `pattern`, or a `timezone` that names no known zone, is refused when the table is read.
- `tag` is the log type tag, `[launch]` by default. With `enabled = false` lines
  carry no tag.
- `operation` is the step a line belongs to, such as `reconnect:`, `ensure:` or a
  launch phase such as `worktree:`. Every line the package prints names one.
  `vocabulary` lists the allowed operation names: you can add names (for your own
  `ai internal emit` calls) but not remove a shipped one, and a name outside the list is
  refused. `required` decides what a line without an operation shows. With `true` a line that carries no operation (a stdlib logging
  record) renders `default`, which must be in the vocabulary; with `false` such a line
  renders without the element.
- `level` is the `Warning:`/`Error:` label. `show` lists the levels that get a label,
  from `detail`, `info`, `warning` and `error`.
- `description` is the text itself. It cannot be disabled.
- `progress` holds the `reload` table, which sets when the reload row escalates. When a session
  script keeps reloading, its pane shows one row that updates in place with the reason,
  the attempt and the time since the first reload. From `warn_after` consecutive
  reloads the row is a warning; at `error_after` an error line naming the count and
  how to stop the session is also printed and stays in scrollback. Both are whole
  numbers of at least 1, and `error_after` may not be less than `warn_after`.
- `sinks` decides where each line goes. `terminal` is the styled line on the screen.
  `file` is the per-launch log, which gets the same elements as plain text and always
  starts with the datetime, even when the element is off for the terminal; it keeps
  each line at or above its `min_level` (default `detail`, every line). `telemetry`
  stores each line at or above `min_level` (`detail`, `info`, `warning` or `error`) in
  the local telemetry database, in one batch just before the launch hands off or the
  command exits. `[telemetry] enabled = false` also turns it off. Each sink has
  `enabled`.

The table is read again whenever `config.toml` changes, so an edit applies to the next
line, even inside a running `ai c` session. If any part of `[output]` is invalid, none
of it applies: lines render with the shipped defaults and each problem is printed once
as `[config] load: Error: <file>: <key>: <reason>`, for example
`output.elements.tag.style: 'bold blu' is not a valid style`. The command itself
carries on.

### iTerm2 Config

iTerm2 visual identity settings live in `~/.config/ai-cli-utils/iterm2.toml` (created on first use):

```toml
[iterm2.base_profiles]
# Base Dynamic Profile each session type inherits from
cc         = "ClaudeCode"
agy        = "Antigravity"
shell      = "ShellUtility"

[iterm2.project_colors]
# Pin specific projects/sessions to preferred palette colors
# myproject = "purple"
# research  = "teal"

[iterm2.icon_color_overrides]
# Override auto-contrast icon tint per palette color slot
# purple = "#da7756"
```

The color palette (16 entries, configurable) is defined in `[iterm2.palette]`. Each session gets a collision-free slot via lease files. When a tab color is set, the session icon is automatically tinted with a contrasting color (180° HSL hue rotation). When no color is set, the Claude brand orange (`#da7756`) is used as fallback.

---

Source: [`README.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/README.md). Generated from the repository; edits made here are overwritten.

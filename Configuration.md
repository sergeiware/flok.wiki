## Configuration

### Claude Code Session Config

This repo ships two Claude Code session config files:

- **`CLAUDE.md`** — lean config for users with a shared `~/projects/CLAUDE.md` (managed platform setup), where global AI orchestration rules are inherited from there.
- **`CLAUDE-full.md`** — standalone config with all rules included, for everyone else.

Run `ai setup` once after installing. It installs the native tools sessions use (direnv, tmux and zsh) wherever you run it. In a clone of this repository it also detects your environment and configures the right file:

```bash
ai setup
```

Outside a clone, `ai setup` reports the CLAUDE.md step as skipped and exits 0. In a clone, it checks for a shared `~/projects/CLAUDE.md`. If found, it confirms the lean `CLAUDE.md` is correct and takes no action. If not found, it copies `CLAUDE-full.md` → `CLAUDE.md` and marks the file as `assume-unchanged` in git so it won't show as locally modified.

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

[firstmate]               # see "Firstmate session"; required by `ai c -F`
# project = "myenv"
# session_name = "chief"
# instance_key_prefix = "example-chief"
# homes_dir = "myenv/firstmate"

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

On a local session launch, `ai` runs `agent-wake service ensure --json` to make sure the
machine wake sidecar is running. `agent-wake` is found on `PATH`, and its own service
configuration is authoritative, so the local `[sidecar]` values are ignored while it is
installed. The ensure only starts a unit that is already installed. It is bounded, never
runs for remote launches, and never blocks a session after a sidecar failure. Without
`agent-wake` on `PATH`, setting `enabled = true` prints one notice naming the install
command and continues:

```sh
uv tool install 'agent-wake @ git+https://github.com/sergeiware/agent-wake@v0.1.6'
```

With `mode = "session"`, each new local tmux session gets a detached `wake-watch`
window running the watcher for that session's name. The window keeps the main window
selected and restarts the watcher two seconds after any exit. `mode = "both"` also
starts the session watcher alongside the machine sidecar. Reattaching leaves existing
windows alone. Bare launches, remote launches, and Windows do not create watcher windows.
The mode comes from `agent-wake service show --json`, and the window runs
`agent-wake service watch --session <name>`, so `agent-wake` must be on `PATH` for either
watcher mode to run.

To add another machine, give it a short alias and select it for one launch with
`ai c -R -m alias` (or `ai c --remote --remote-machine alias`). `-R` alone uses
`[remote] default`. Existing flat `[remote]` configurations remain supported as
one implicit default machine.

### Retries

A launch waits on things it does not control, such as a remote host or the optional
wake sidecar's unit manager. Each such wait, one `[retry.<site>]` table below, runs under
one retry policy from the `[retry]` table of `config.toml`, read on every call, so an
edit applies to the next launch without restarting anything. Attempt *n* may take
`min(timeout_seconds * growth^(n-1), max_timeout_seconds)` seconds; after a failed
attempt the launch waits `min(delay_seconds * growth^(n-1), max_delay_seconds)`, less a
random share of up to `jitter` of it. The whole wait, delays included, ends within
`max_total_seconds`, which cuts each retry's timeout to what remains of it, so a hung
optional step costs a launch no more than that total. The first attempt always gets its
full timeout, so a total shorter than `timeout_seconds` stretches to it. A total too
short for every attempt it allows, or one a single timeout fills, is reported when read,
naming the site and the keys. The shipped sidecar policy holds a launch at most 12 s for
the ensure and 12 s for the show lookup, 24 s together. Only a timeout or a lost connection
is retried. A
definite answer, such as a credential the registry's remote refuses, is reported once
with its cause. When every attempt fails the launch says how many it made and why the
last one failed, and continues where the step was optional.

```toml
[retry]                       # the default for every site
attempts = 3
timeout_seconds = 10
growth = 2.0
max_timeout_seconds = 60
delay_seconds = 1
max_delay_seconds = 10
jitter = 0.5
max_total_seconds = 300

[retry.wake_sidecar]          # the wake-sidecar ensure and show lookup before a local launch
attempts = 2
timeout_seconds = 4
growth = 1.5
max_timeout_seconds = 6
max_total_seconds = 12

[retry.dolt_server]           # the optional Dolt supervisor's ensure, asked once
attempts = 1
timeout_seconds = 120
max_timeout_seconds = 120

[retry.remote_allocation]     # asking a remote host which session `-R` attaches to
attempts = 2
timeout_seconds = 60
max_timeout_seconds = 120

[retry.client_fetch]          # fetching this machine's own checkout before `-R`
timeout_seconds = 20
max_timeout_seconds = 60

[retry.registry_fetch]        # every fetch of a shared name registry
attempts = 2
timeout_seconds = 60
max_timeout_seconds = 120

[retry.restart_transcript]
timeout_seconds = 0.25
growth = 1.0
max_timeout_seconds = 0.25
delay_seconds = 0.2
max_delay_seconds = 0.2
jitter = 0.0
max_total_seconds = 2

[retry.restart_mcp_allowlist]
timeout_seconds = 0.25
growth = 1.0
max_timeout_seconds = 0.25
delay_seconds = 0.2
max_delay_seconds = 0.2
jitter = 0.0
max_total_seconds = 2
```

Restart checks and actions share the transcript ledger. If the transcript grows during
a read, the retry policy controls how long they wait and how many reads they try. The
total limits when another read can start. A read already in progress runs to completion.

A key your file leaves out takes the shipped value
([src/ai_cli/data/retry.toml](https://github.com/sergeiware/flok/blob/main/src/ai_cli/data/retry.toml)). The template
([docs/reference/config.toml](docs-reference-config.toml)) leaves `[retry]` out, so a new
config file never pins today's default; this section is where the policy is documented. Your own `[retry]` values
apply to every site, ahead of the shipped per-site tables; a `[retry.<site>]` table of
yours overrides one site. An invalid value is reported, naming the key, and the shipped
value is used.

A credential helper can mark its own failure as worth retrying. A helper's exit status
does not survive git's credential-helper protocol, and when a helper cannot answer, git
prints the same "could not read Username" whether the login was refused or the helper
merely could not reach its identity service. So a helper that failed for a passing reason
prints one stderr line of this form, and a registry or client fetch then retries:

```
<helper-name>: transient: <cause>
```

`<helper-name>` is letters, digits, `_`, `.` or `-`. The line outranks git's follow-on "could
not read Username" or "could not read Password", but never a refusal from the remote
itself: "Authentication failed", an HTTP 401 or 403, or a rejected ssh key stops at once. A
helper failure without the line is reported once as an authentication refusal.

Some waits stay outside the policy, each for its own reason:

- The launch-time `ai update --force --package-only` child has no timeout. It rewrites
  the launcher's own environment, and uv is not atomic about it, so a timeout could leave
  `ai` unable to start; a retry would repeat a whole pull and install. The launch shows a
  "still checking" heartbeat, and the summary line times each step.
- A launch waiting for a peer's update polls that peer's lock for up to 90 seconds. It is a
  wait on another process, not a call that can be asked again.
- A failed auto-update is retried on a later launch, 15 minutes after the first failure and
  doubling to 6 hours. That schedule spans launches and is kept on disk, so each launch
  reads the same wait.
- Launch extensions carry their own `timeout` and `on_error` in `[extensions.run.<name>]`,
  because they run commands of yours that may not be safe to repeat.
- A push to a shared name registry and a host's first Dolt clone keep their single budgets,
  `[session_names] registry_push_timeout_seconds` and `registry_clone_timeout_seconds`. A
  timed-out push may have landed, and the publish loop already re-fetches and retries a
  lost race; a timed-out clone leaves a partial database behind.
- `ai names`' check that a remote Dolt ref exists makes one call on the first
  `[retry.registry_fetch]` timeout. Its failure already has a defined outcome.
- The `AI_HOST` refresh asks a login shell and then tmux, each under
  `[relaunch] host_refresh_timeout_seconds`. When one probe times out the next answers, so
  retrying the first would only delay the answer.
- The session watcher's tmux window is created in one call, because a second call would
  open a second watcher.
- A boot relaunch waits up to `[session_relaunch] network_wait_seconds` for the session's
  directory and the network probe to come up. It polls the host's own readiness until a
  deadline rather than calling something that could answer differently when asked again;
  when the deadline passes, the reason (no directory, or no network) is recorded as why
  that session was not relaunched.
- The relaunch hold, final-exit persistence and the ssh reconnect loop have their own
  configured bounds in `[relaunch]`, `[session_relaunch.exit_persistence]` and `[remote]`.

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
    "connect", "reconnect", "auth-wait", "network-wait", "session", "worktree", "terminal", "tmux", "direnv",
    "mode", "handoff", "ensure", "reload", "config", "load", "plan", "cleanup", "exit", "general",
    "adopt", "allocate", "apply", "attach", "audit", "check", "compact", "configure", "heartbeat",
    "fetch", "history", "lease", "list", "migrate", "notify", "open", "profiles", "prune", "pull", "push",
    "refresh", "register", "repair", "report", "resolve", "restore", "resume", "retire", "scrape",
    "set", "stage", "status", "stop", "sync", "translate", "usage", "validate", "watch",
    "add", "remove", "spare", "reconcile", "release", "reassign", "locate", "publish", "display", "delete",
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

Source: [`README.md`](https://github.com/sergeiware/flok/blob/main/README.md). Generated from the repository; edits made here are overwritten.

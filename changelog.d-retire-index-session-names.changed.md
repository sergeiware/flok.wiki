- Human session names are on by default. With them turned off (`AI_CLI_SESSION_NAMES=0`, `config.toml` `[session_names] enabled = false`, or the shared policy file), a launch that would start a new index session is refused, naming the setting that turned them off. An existing index session still reattaches by its title, and a new chief-of-staff takes a first name too.

---

Source: [`changelog.d/retire-index-session-names.changed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/retire-index-session-names.changed.md). Generated from the repository; edits made here are overwritten.

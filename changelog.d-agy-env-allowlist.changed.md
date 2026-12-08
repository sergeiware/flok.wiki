- agy sessions now start with an allowlisted environment: only the names agy and its tools need (PATH, HOME, terminal, tmux, locale, XDG, proxy, the session markers) pass through, and the launching shell's other variables, including every Doppler secret, are dropped. Add names for one launch with `AI_CLI_AGY_ENV_EXTRA` (comma separated).

---

Source: [`changelog.d/agy-env-allowlist.changed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/agy-env-allowlist.changed.md). Generated from the repository; edits made here are overwritten.

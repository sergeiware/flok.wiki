- The descendants gate now allows the session's own harness-armed inbox watch (the Monitor bash wrapper and its `inbox_cli.py watch --session <own session>@<own host>` child, matched on the full argv), so a session that must keep that watch armed is no longer refused as having an unclassified live descendant. A watch for another session or host, another inbox subcommand, a chained command or any extra child still refuses.

---

Source: [`changelog.d/go38s-inbox-watch-descendant.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/go38s-inbox-watch-descendant.fixed.md). Generated from the repository; edits made here are overwritten.

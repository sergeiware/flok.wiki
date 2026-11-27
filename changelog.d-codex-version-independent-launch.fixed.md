- Stop refusing Codex slot launches on a client version that is not in a hard-coded list. The launch path now accepts any readable client version and still refuses an unreadable one, so a Codex auto-update no longer breaks every slot until the list is bumped; the hook hash and key are proved against the client's own `hooks/list` by the installer and its doctor, and an untrusted hook never confirms a slot.

---

Source: [`changelog.d/codex-version-independent-launch.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/codex-version-independent-launch.fixed.md). Generated from the repository; edits made here are overwritten.

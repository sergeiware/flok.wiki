- `ai notifications send -t TITLE -b BODY` sends a notification from a script or another project through the same channels the package uses, with `-u/--url` for a link, `-p/--priority`, a repeatable `-c/--channel` (`discord` or `os`) and `-S/--source` for the log. It exits 0 when at least one channel delivered and 1 when every attempted channel failed, printing one line per channel result.

---

Source: [`changelog.d/notifications-send-command.added.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/notifications-send-command.added.md). Generated from the repository; edits made here are overwritten.

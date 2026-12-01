- `ai migrate-session OLD --to-name NAME` now accepts the session's own name, so a session can move to a new host alias and keep its first name (`myrepo-old-cleo` to `myrepo-new-cleo`). Its registry row is retitled in place and never freed; a failed rename retitles it back. The planned title takes its label from the session's registry row, so the old host alias is no longer read as a label. A name any other session holds, including the same title on another machine, is still refused as held.

---

Source: [`changelog.d/migrate-session-keeps-own-name.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/migrate-session-keeps-own-name.fixed.md). Generated from the repository; edits made here are overwritten.

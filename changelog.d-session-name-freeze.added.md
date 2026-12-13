- `ai freeze-names -p/--pre-freeze-tip SHA` starts the session-name registry's cutover from the git tree to Dolt: it publishes the schema-2 policy snapshot on the git tree, so no client allocates there, and records the frozen tip in the Dolt database. It refuses when the git ref moved since `SHA`.

---

Source: [`changelog.d/session-name-freeze.added.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/session-name-freeze.added.md). Generated from the repository; edits made here are overwritten.

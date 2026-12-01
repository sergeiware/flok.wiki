- A credential helper can mark its own failure as worth retrying by printing a stderr line `<helper-name>: transient: <cause>`. A registry or client fetch then retries under its retry policy, instead of reading git's follow-on "could not read Username" as a refused login. A refusal from the remote itself, or a helper failure without the line, is still reported once.

---

Source: [`changelog.d/credential-helper-transient-marker.added.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/credential-helper-transient-marker.added.md). Generated from the repository; edits made here are overwritten.

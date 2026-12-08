- Prompt interactively on the local terminal when a local or remote (`-R`) session launch names a refused or unregistered first name (`-N/--name`): answering `y` admits the name via the allow-word/manual-name path and continues the launch in one command, answering `n` prompts for an alternative name checked by the same rules, and an empty answer cancels cleanly with the original refusal reason. Non-interactive runs without a TTY keep the existing refusal without prompting.

---

Source: [`changelog.d/refused-name-prompt.added.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/refused-name-prompt.added.md). Generated from the repository; edits made here are overwritten.

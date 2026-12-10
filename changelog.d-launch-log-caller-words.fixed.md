- A launch log header no longer copies a parent shell's `-c` script text or an argv assignment: the parent's argv words stop at the first word holding whitespace or `=`, so a header for a launch started by `bash -c "<script>"` reads `bash -c`.

---

Source: [`changelog.d/launch-log-caller-words.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/launch-log-caller-words.fixed.md). Generated from the repository; edits made here are overwritten.

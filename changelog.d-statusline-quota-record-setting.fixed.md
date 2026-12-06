- The statusline no longer decides by machine name whether to run `ai quota record`. It reads the machine's `quota_record` attribute from a published fleet registry (`ai-fleet/machines.json`), following a former id to its machine, and skips the record only when that attribute is `false`. A machine with no registry or no attribute records as before.

---

Source: [`changelog.d/statusline-quota-record-setting.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/statusline-quota-record-setting.fixed.md). Generated from the repository; edits made here are overwritten.

- A launch now reports `invalid ensure response` for any `agent-wake service ensure --json` answer outside the frozen shape: an unknown `action`, a missing or extra key, or a `reason` or `unit` that is not a string. It used to accept some of these as a valid answer. The launch still continues.

---

Source: [`changelog.d/agent-wake-ensure-shape.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/agent-wake-ensure-shape.fixed.md). Generated from the repository; edits made here are overwritten.

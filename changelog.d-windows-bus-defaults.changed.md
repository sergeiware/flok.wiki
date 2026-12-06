- On Windows, `NATSClient` never starts the ssh tunnel to a remote NATS server; forward the port yourself and set `[messaging] backend = "nats"` to use one. The config template explains `backend` and this.

---

Source: [`changelog.d/windows-bus-defaults.changed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/windows-bus-defaults.changed.md). Generated from the repository; edits made here are overwritten.

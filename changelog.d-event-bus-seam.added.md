- `[messaging] backend` selects the event-bus backend, read each time a bus is opened: `nats` uses the NATS servers in `nats_servers`, and `auto` (the default) keeps NATS on Linux and macOS. On Windows `auto` selects the local backend, which is not available yet. An unknown value is refused with an error naming `auto`, `nats` and `local`.

---

Source: [`changelog.d/event-bus-seam.added.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/event-bus-seam.added.md). Generated from the repository; edits made here are overwritten.

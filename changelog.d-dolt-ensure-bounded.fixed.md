- The optional Dolt supervisor's ensure before a launch now has a timeout, `[retry.dolt_server]` (120 s, asked once). A hung ensure used to hold the launch with no bound; now the launch says it did not finish and continues, while a server it asked the unit manager to start keeps starting. A wake-sidecar ensure or show lookup also costs a launch at most `[retry.wake_sidecar] max_total_seconds` (12 s), however many attempts it is allowed, and a total too short for its attempts is reported when read.

---

Source: [`changelog.d/dolt-ensure-bounded.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/dolt-ensure-bounded.fixed.md). Generated from the repository; edits made here are overwritten.

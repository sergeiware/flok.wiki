- Two launches in one checkout that fetch the session-name registry at the same moment no longer fail the second fetch with "cannot lock ref" (or, on newer git, "fetching ref ... failed: reference already exists"). That local contention is now retried under `[retry.registry_fetch]` like a lost connection, so the second launch reads the registry instead of carrying on without it.

---

Source: [`changelog.d/registry-fetch-local-contention.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/registry-fetch-local-contention.fixed.md). Generated from the repository; edits made here are overwritten.

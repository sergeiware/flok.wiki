- Keep an `ai c -R` session reattaching while this machine's network is down (no route, no name resolution, a connect timeout), such as after a laptop wakes before its wifi or VPN is back, instead of giving up once the reconnect attempts run out. The wait is bounded by `reconnect_network_wait_seconds`, recorded with cause `network` and announced when it gives up.

---

Source: [`changelog.d/ssh-reconnect-network-wait.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/ssh-reconnect-network-wait.fixed.md). Generated from the repository; edits made here are overwritten.

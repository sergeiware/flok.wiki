- `ai tunnel start` now forwards to `127.0.0.1` instead of `localhost`. A service listening on IPv4 loopback only no longer makes the far sshd try `::1` first and log a refused connection before every successful one.

---

Source: [`changelog.d/tunnel-ipv4-loopback.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/tunnel-ipv4-loopback.fixed.md). Generated from the repository; edits made here are overwritten.

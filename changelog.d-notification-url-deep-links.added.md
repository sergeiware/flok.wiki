- Notifications take an optional link. On Windows a click on the toast opens it, even after the sending command has exited; on macOS, Linux and the webhook channel it is the last line of the body. Only schemes in `[notifications] url_schemes` (by default `https`, `http`, `file` and `vscode`) are sent, and `[notifications.windows] app_id` attributes toasts to a registered AUMID. `ai notifications log` shows the link on its row.

---

Source: [`changelog.d/notification-url-deep-links.added.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/notification-url-deep-links.added.md). Generated from the repository; edits made here are overwritten.

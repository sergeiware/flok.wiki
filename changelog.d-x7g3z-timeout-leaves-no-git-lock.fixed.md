- A registry git call that runs past its timeout no longer leaves a ref lock behind that makes every later `ai sync-names` fail with `cannot lock ref`. The timeout now asks the command's process tree to stop with SIGTERM before it kills it, so git removes its own locks. Windows is unchanged.

---

Source: [`changelog.d/x7g3z-timeout-leaves-no-git-lock.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/x7g3z-timeout-leaves-no-git-lock.fixed.md). Generated from the repository; edits made here are overwritten.

- A commit-identity guard, `scripts/check_commit_identities.py`, refuses a push (pre-push hook `commit-identities`) and fails a pull request's lint job when any commit's author, committer or `Co-authored-by:` email matches no pattern in `config/commit-identity.toml`, so an internal hostname or placeholder address cannot reach a published branch.

---

Source: [`changelog.d/commit-identity-guard.added.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/commit-identity-guard.added.md). Generated from the repository; edits made here are overwritten.

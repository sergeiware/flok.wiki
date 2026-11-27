- `ai copier-update` no longer syncs Python projects in subdirectories when the repository root is itself a locked Python project, so a template tree such as `export-docs/` with a path dependency that does not exist yet can no longer fail the whole project.

---

Source: [`changelog.d/copier-update-root-project-only.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/copier-update-root-project-only.fixed.md). Generated from the repository; edits made here are overwritten.

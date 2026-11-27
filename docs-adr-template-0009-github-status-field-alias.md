# 0009. The Project's Status field keeps the `Todo` alias

Governs: `.github/project.yml`.

## Decision

The built-in Status option `To Do` lists `aliases: [Todo]`.

## Why

`Todo` is GitHub's default option. The alias makes the setup rename that option rather
than create a new one, so it keeps its id and no item loses its Status. Removing the alias
would orphan every item still on `Todo`.

The rest of the manifest's behaviour (what the setup creates, updates and never deletes)
is documented in `docs/procedures/github-project-setup.md` in the platform repository.

---

Source: [`docs/adr/template/0009-github-status-field-alias.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/docs/adr/template/0009-github-status-field-alias.md). Generated from the repository; edits made here are overwritten.

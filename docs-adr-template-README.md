# Decision records for template-managed files

These records explain choices in files that project-template renders into this
repository. They replace the code comments those files used to carry. Edit them in
project-template's `template/docs/adr/template/`.

| Record | Governs |
|---|---|
| [0001](docs-adr-template-0001-pytest-memory-guard-watchdog) | `pytest_memory_guard.py`, `tests/test_pytest_memory_guard.py` |
| [0002](docs-adr-template-0002-template-files-stay-byte-identical) | `scripts/*.py`, `.githooks/`, `.pre-commit-config.yaml` |
| [0003](docs-adr-template-0003-hooks-install-through-pre-commit) | `.githooks/install.sh`, `setup.sh`, `.pre-commit-config.yaml` |
| [0004](docs-adr-template-0004-pre-commit-hook-set) | `.pre-commit-config.yaml` |
| [0005](docs-adr-template-0005-markdownlint-relaxations) | `.markdownlint.yaml`, `docs/research/.markdownlint.yaml` |
| [0006](docs-adr-template-0006-gitignore-literal-entries) | `.gitignore` |
| [0007](docs-adr-template-0007-envrc-secrets-loader-guard) | `.envrc` |
| [0008](docs-adr-template-0008-no-branch-name-enforcement) | `.claude/hooks/enforce-workflow.sh` |
| [0009](docs-adr-template-0009-github-status-field-alias) | `.github/project.yml` |
| [0010](docs-adr-template-0010-audit-risk-tiers-are-calibrated) | `config/audit_risk_tiers.yaml` |
| [0011](docs-adr-template-0011-setup-script-portability) | `setup.sh` |

---

Source: [`docs/adr/template/README.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/docs/adr/template/README.md). Generated from the repository; edits made here are overwritten.

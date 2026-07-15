# app-sample

Sample application demonstrating how any app repo plugs into the central GitOps system.

## How it works

`.github/workflows/ci.yml` does two things:

1. **Runs tests** — on every push and PR
2. **Builds and promotes** (on push to `main` only) — calls `workflows-central/build-artifact.yml`, which:
   - Builds `artifact.zip`
   - Creates a GitHub Release with a timestamped tag
   - Opens a PR on `config-repo` updating `apps/app-sample/dev.yml` with the new release tag

Merging that PR triggers the deploy workflow in `config-repo`.

## Required secret

| Secret | Where | Value |
|--------|-------|-------|
| `CONFIG_REPO_TOKEN` | This repo → Settings → Secrets | PAT with `contents:write` + `pull-requests:write` on `config-repo` |

See [workflows-central/docs/03-secrets-auth.md](https://github.com/dswooshdotcom/workflows-central/blob/main/docs/03-secrets-auth.md) for full auth documentation.

## Local development

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m pytest tests/ -v
```

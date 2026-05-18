# Notes

A short walkthrough of the decisions I made and the trade-offs I weighed.

## Workflow layout

Three workflow files instead of one:

- **`ci.yml`** — app pipeline (lint, test, then Docker)
- **`docker-build.yml`** — reusable workflow called from `ci.yml` and `release.yml`
- **`terraform.yml`** — Terraform validation, path-filtered
- **`release.yml`** — version release on `v*` tags

The split is driven by path filters. `paths:` only works at the workflow trigger level, so the Terraform job had to live in its own file to be skipped on app-only PRs. Once Terraform was separated, pulling Docker into a reusable workflow was a small extra step and ticked one of the bonus boxes.

## Lint and test

Lint and test are siblings — no `needs:` between them, so they run in parallel. The test job uses a `fail-fast: false` matrix across Python **3.12** and **3.13** so I can see if a regression is version-specific.

Tests run from the repo root with `PYTHONPATH=$(pwd)` so `from app.app import app` resolves without having to add `__init__.py` files to the source tree. Slightly less invasive than packaging the app just to make tests importable.

The JUnit XML is uploaded as a workflow artifact with **7-day retention** — short enough to keep storage costs sensible, long enough to debug a flaky PR.

## Docker, Trivy, GHCR

Build → scan → push, all in `docker-build.yml`.

- Image name is lowercased (`tr '[:upper:]' '[:lower:]'`) because GHCR rejects uppercase paths.
- Tag is the **7-character short SHA** for `main` builds, and the **version tag + `latest`** for release builds.
- Trivy runs against HIGH/CRITICAL with `exit-code: "0"` per the brief — report only, don't fail the build.
- Push runs only when: event is `push`, ref is `main`, and it isn't a fork PR. The fork check is conservative because forks don't get write tokens anyway — it's belt-and-braces.
- Auth uses `GITHUB_TOKEN` with workflow-level `packages: write`. No PATs.
- GitHub Actions cache (`type=gha`) keeps subsequent builds fast.

## Terraform

Standard chain: `fmt -check` → `init -backend=false` → `validate` → `terraform test` → `tflint` → Checkov.

A few choices worth flagging:

- Pinned Terraform to **1.10.5** to satisfy `required_version = ">= 1.10.0"` in `versions.tf`.
- Chose **Checkov** over Trivy IaC because the SARIF integration is more direct; the brief listed both as valid options.
- SARIF upload runs with `if: always()` so the Security tab gets findings even if an earlier step fails.
- `terraform test` deliberately has **no** `continue-on-error`. The brief is explicit about that, and the mock provider means there's no excuse to soft-fail.

## Checklist hygiene

- Every job has `timeout-minutes` (10 min for app + Terraform, 15 for Docker).
- Every step has a `name:`.
- Workflow-level env vars (`REGISTRY`, `PYTHON_VERSION`, `TF_WORKING_DIR`, etc.) instead of inline magic strings.
- Least-privilege `permissions:` per workflow — `contents: read` by default, `packages: write` only where pushing, `security-events: write` only for SARIF.
- All actions are pinned to specific tags (e.g. `@v4.3.1`) rather than floating majors.

## Bonus items I did

- **Reusable workflow** — `docker-build.yml` invoked via `workflow_call` with a `registry` input.
- **Dependabot** — `.github/dependabot.yml` covers three ecosystems: `github-actions` (workflow files), `pip` (`app/`), and `docker` (`app/Dockerfile`). Weekly cadence, Mondays 06:00 UTC. PRs are labelled and use conventional commit prefixes.
- **Release workflow** — `release.yml` triggers on `v*` tags, builds the image with the version tag and `latest`, and creates a GitHub Release with auto-generated notes.

## Bonus items I skipped (and why)

- **OIDC auth** — `GITHUB_TOKEN` is sufficient for GHCR inside the same repo. OIDC pays off when pushing to AWS/GCP/Azure or to GHCR in another org. Adding it for this exercise would be ceremony without real benefit.
- **Slack/Teams failure alerts** — straightforward to add (webhook in a secret, `if: failure() && github.ref == 'refs/heads/main'`), but skipped to keep the diff focused on the brief.

## Things I noticed along the way

- The Dockerfile still has `USER root` with a `TODO`. CI doesn't fail on it, but for production I'd add a non-root user and run on an unprivileged port (or set `setcap` for 8080). Out of scope for the pipeline exercise, but worth flagging.
- `terraform fmt -recursive` without `-check` would silently rewrite files. Using `-check` is the right call in CI — let the developer fix formatting locally.
- GHCR image visibility defaults to private on first push. After the first successful run, I switched the package to public via the repo's Packages settings so the image is browsable.

## What I'd add next

- **Branch protection** on `main` requiring CI + Terraform green before merge.
- **SBOM / build provenance** via `docker/build-push-action`'s native `sbom: true` and `provenance: true` — increasingly expected for supply-chain reviews.
- **OIDC** when this needs to push to AWS for real deploys.
- A small **`Makefile`** so local commands mirror CI exactly (`make lint`, `make test`, `make docker`).

Happy to walk through any of this in more detail in the interview.

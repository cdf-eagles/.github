# Development

This text is not in a `CONTRIBUTING.md`, because GitHub would show that file as the default for every repository of the account that has none.

Pull requests are squash merged into `main`. Name branches `<type>/<short-description>`, with type `feat`, `fix`, `chore`, `docs`, or `ci`.

## Checks

```sh
export PIP_UPLOADED_PRIOR_TO=P7D
python3 -m venv .venv
.venv/bin/pip install -r ci/requirements.txt
export PATH="$PWD/.venv/bin:$PATH"
pre-commit install
pre-commit run --all-files
git ls-files -z '*.yaml' '*.yml' | xargs -0 yamllint --strict
```

`pre-commit install` also adds a push hook that runs gitleaks over the commits being pushed.

## Continuous integration

The continuous integration (CI) workflow, `.github/workflows/ci.yaml`, runs on pull requests to `main`, pushes to `main`, weekly, and by hand.

| Job | Does |
|---|---|
| Lint | The checks above |
| Secret scan | gitleaks over the history of the checked-out commit |
| Security scan | This repository's own copy of the [workflow](security-scan.md) |
| Snyk | Weekly and by hand; fails on a high or critical issue in `ci/requirements.txt`, a scan error, or a missing `SNYK_TOKEN` |
| Weekly report | Weekly; opens an issue when the security scan or Snyk fails |
| Tool drift | Weekly and by hand; runs this repository's own copy of the [workflow](tool-drift.md) |

`SNYK_TOKEN` is an Actions secret.

### Tool versions

| Tools | Pinned in | Updated by |
|---|---|---|
| Python tools | `ci/requirements.txt` | Dependabot |
| Pre-commit hooks | `.pre-commit-config.yaml` | Dependabot |
| Actions | `.github/workflows/` | Dependabot |
| gitleaks and the Snyk command-line tool, each with its checksum | `ci.yaml` | Hand |
| Opengrep, OSV-Scanner, and Trivy, each with its checksum, and the commit of the Opengrep rules | `security-scan.yaml` | Hand |
| Python | `ci.yaml` | Hand |

### Package cooldown

CI installs no Python package released less than seven days ago: `PIP_UPLOADED_PRIOR_TO` in `ci.yaml` covers `ci/requirements.txt`, its dependencies, and the dependencies of the pre-commit hooks written in Python. Dependabot's version updates wait the same seven days.

Dependabot's security updates do not wait, so CI fails on one for a Python package until the release is seven days old. To merge it sooner, push a commit to its branch that sets `PIP_UPLOADED_PRIOR_TO` to `P0D` in `ci.yaml`, and restore `P7D` once the release is seven days old.

# Development

This text is not in a `CONTRIBUTING.md`, because GitHub would show that file as the default for every repository of the account that has none.

Pull requests are squash merged into `main`. Name branches `<type>/<short-description>`, with type `feat`, `fix`, `chore`, `docs`, or `ci`.

## Checks

```sh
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
| Snyk | Fails on a high or critical issue in `ci/requirements.txt`, a scan error, or a missing `SNYK_TOKEN` |
| Tool drift | Weekly and by hand; runs this repository's own copy of the [workflow](tool-drift.md) |

`SNYK_TOKEN` is set as both an Actions and a Dependabot secret, because Dependabot's pull requests cannot read Actions secrets.

### Tool versions

| Tools | Pinned in | Updated by |
|---|---|---|
| Python tools | `ci/requirements.txt` | Dependabot |
| Pre-commit hooks | `.pre-commit-config.yaml` | Dependabot |
| Actions | `.github/workflows/` | Dependabot |
| gitleaks and the Snyk command-line tool, each with its checksum | `ci.yaml` | Hand |
| Python | `ci.yaml` | Hand |

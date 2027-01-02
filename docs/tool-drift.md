# Tool drift

`.github/workflows/tool-drift.yaml` is a reusable workflow. It reads every `<TOOL>_VERSION` pin in the calling repository's workflows, and the Go version in its `go.mod`, and opens or updates one issue per tool that is behind.

A tool whose version is in a file that Dependabot reads needs no such pin, and is not checked here.

## Release binaries

Compared with the latest GitHub release:

| Pin | Tool |
|---|---|
| `GITLEAKS_VERSION` | gitleaks |
| `NFPM_VERSION` | nFPM |
| `OPENGREP_VERSION` | Opengrep |
| `OSV_SCANNER_VERSION` | OSV-Scanner |
| `PROMETHEUS_VERSION` | Prometheus, for its `promtool` |
| `SNYK_VERSION` | The Snyk command-line tool |
| `SYFT_VERSION` | Syft |
| `TERRAFORM_DOCS_VERSION` | terraform-docs |
| `TFLINT_VERSION` | tflint |
| `TOFU_VERSION` | OpenTofu |
| `TRIVY_VERSION` | Trivy |

A pin in neither table on this page, other than `PHP_VERSION`, gets a warning in the run. To check it, add its tool to `upstream_of` in the workflow.

## Language runtimes

Compared with the pinned line's entry on [endoflife.date](https://endoflife.date):

| Pin | Runtime |
|---|---|
| `PYTHON_VERSION` | Python, as a full patch release |
| `NODE_VERSION` | Node.js, as a full patch release |
| `go.mod` | Go: the `toolchain` line when there is one, otherwise the `go` line |

An issue opens when the line has a newer patch release, is within 183 days of its end of life (`EOL_WARN_DAYS`), or has reached it.

`PHP_VERSION` is skipped. It names the runner image's PHP, which the repository's own workflow checks.

## Opengrep rules

`SEMGREP_RULES_COMMIT` pins a commit of semgrep/semgrep-rules, which has no releases. An issue opens when that commit is more than 90 days old (`RULES_WARN_DAYS`).

## Failures

The job fails when a lookup fails, after it has checked every other pin, and when the repository has no pin at all.

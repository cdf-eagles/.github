# Security scan

`.github/workflows/security-scan.yaml` is a reusable workflow. It scans the calling repository's checked-out files with three open-source scanners, and needs no token or account.

| Step | Scanner | Fails on |
|---|---|---|
| Source code | [Opengrep](https://github.com/opengrep/opengrep), with the [Semgrep rules](https://github.com/semgrep/semgrep-rules) | A security rule whose authors give it medium or high confidence |
| Dependencies | [OSV-Scanner](https://github.com/google/osv-scanner), including the packages that each manifest brings in | An advisory with a Common Vulnerability Scoring System (CVSS) score of 7.0 or more, or with no score |
| Dockerfiles | [Trivy](https://github.com/aquasecurity/trivy) | A misconfiguration of high or critical severity |

A scanner that cannot finish fails the job too, for example when an advisory service does not answer.

## Limits

- Opengrep has few rules for Swift and shell, so a pass says little about either.
- Advisories for Go modules are listed and do not fail the job. A repository with Go code runs `govulncheck`, which fails when the code calls what is vulnerable.
- Trivy does not scan dependencies here. It reads only the lines of a `requirements.txt`, not the packages they bring in.

## Call it

```yaml
  security-scan:
    name: Security scan
    uses: cdf-eagles/.github/.github/workflows/security-scan.yaml@<commit SHA>  # <tag>
```

Require the check `Security scan / Scan` in the repository's ruleset. The input `runs_on` names another runner, which needs `curl`, `git`, `jq`, and an x86-64 processor.

## Accept a finding

Give each one a reason.

- **Opengrep:** a comment on the line above the finding, `nosemgrep: <rule>`. For a file that must not change, a line in `.github/opengrep-accepted.txt` instead, which covers that rule in the whole file. A line that matches no finding fails the job.

  ```text
  <path> <rule> <reason>
  ```
- **OSV-Scanner:** an `osv-scanner.toml` beside the manifest, with an end date at most 90 days away:

  ```toml
  [[IgnoredVulns]]
  id = "<advisory>"
  effectiveUntil = 2027-03-17
  reason = "<why it does not apply>"
  ```

- **Trivy:** a `.trivyignore.yaml` in the root of the repository:

  ```yaml
  misconfigurations:
    - id: <rule>
      paths:
        - <path of the Dockerfile>
      statement: <why it does not apply>
  ```

## Weekly report

`.github/workflows/weekly-report.yaml` is a second reusable workflow, for the checks of a weekly run. It opens an issue when one fails, and closes it when they pass again:

```yaml
  weekly-report:
    name: Weekly report
    if: ${{ !cancelled() && github.event_name == 'schedule' }}
    needs: [security-scan, snyk]
    permissions:
      issues: write
    uses: cdf-eagles/.github/.github/workflows/weekly-report.yaml@<commit SHA>  # <tag>
    with:
      failed: ${{ contains(needs.*.result, 'failure') }}
```

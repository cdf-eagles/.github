# .github

[![CI](https://github.com/cdf-eagles/.github/actions/workflows/ci.yaml/badge.svg)](https://github.com/cdf-eagles/.github/actions/workflows/ci.yaml)
[![License](https://img.shields.io/github/license/cdf-eagles/.github)](LICENSE)

Two things this account's repositories share:

- **The default security policy.** [`SECURITY.md`](SECURITY.md) applies to each public repository that has none of its own.
- **The Tool drift workflow**, which opens an issue when a tool pinned in a workflow falls behind its latest release.

[Tool drift](docs/tool-drift.md) lists what the workflow checks, [Development](docs/development.md) covers this repository's checks, and the [changelog](CHANGELOG.md) lists what changed.

## Use Tool drift

Call it from a job that runs only on the schedule, in the repository's weekly run:

```yaml
  tool-drift:
    name: Tool drift
    if: github.event_name == 'schedule'
    permissions:
      contents: read
      issues: write
    uses: cdf-eagles/.github/.github/workflows/tool-drift.yaml@<commit SHA>  # <tag>
```

## Licenses

The files in this repository are under the [BSD 3-Clause license](LICENSE).

The workflows copy in no third-party code: GitHub's runner downloads the actions they use, `actions/checkout` and `actions/setup-python` (MIT), at the commits pinned in each workflow file.

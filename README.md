# actions

GitHub Actions for OHDSI

## Reusable workflow: check a HADES package

HADES packages can run their R CMD check (and, for releases, the version
bump + GitHub release) through a single reusable workflow maintained here,
instead of each package keeping its own copy of the workflow file.

In your package repository, add `.github/workflows/R_CMD_check_Hades.yaml`:

```yaml
name: R-CMD-check

on:
  push:
    branches: [main, master]
    tags: ['v*']
  pull_request:
    branches: [main, master]
  release:
    types: [published]

jobs:
  check-hades-package:
    uses: OHDSI/actions/.github/workflows/check-hades-package.yaml@main
    secrets: inherit
```

A complete, commented example lives in
[`examples/R_CMD_check_Hades.yaml`](examples/R_CMD_check_Hades.yaml).

### Why a reusable workflow, and not a composite action?

This repository originally tried to share the check as a composite action
(`check-hades-package/`). That approach was abandoned because a composite
action cannot access the calling repository's secrets, which the check and
release steps need. A reusable workflow invoked with `secrets: inherit`
does receive the caller's secrets, so it can do everything the per-package
workflows did, including `CODECOV_TOKEN` coverage uploads and the release
job's token use.

### Inputs

| Input | Default | Purpose |
| --- | --- | --- |
| `os` | `windows-latest` | Operating system for the check job |
| `r-version` | `release` | R version for the check job |
| `run-release` | `true` | Whether to also run the release job after a successful check |

### Secrets

Callers should pass `secrets: inherit`. The workflow declares one optional
secret, `gh-token`, used by the release job; if it is not supplied, the
release job falls back to the caller's `GITHUB_TOKEN`.

### Migrating a package

1. Replace the body of the package's existing `R_CMD_check_Hades.yaml` with
   the caller above (keep the file name; other tooling links to it).
2. Make sure the package repository keeps any secrets the old workflow
   used (for example `CODECOV_TOKEN`); with `secrets: inherit` they flow
   through unchanged.
3. Delete nothing else: the check steps are a straight port of the current
   per-package workflow.

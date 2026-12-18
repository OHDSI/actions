# actions

GitHub Actions for OHDSI.

## Reusable workflow: check a HADES package

`.github/workflows/check-hades-package.yaml` is a
[reusable workflow](https://docs.github.com/en/actions/using-workflows/reusing-workflows)
that runs R CMD check on a HADES package and, when the package version has
increased on the `main` branch, creates the GitHub release and pushes the
package to the drat repository and BroadSea — the same jobs that every
HADES package repository used to maintain its own copy of
(`R_CMD_check_Hades.yaml`). Centralising the workflow here means a fix or
improvement only has to be made once, instead of in every package
repository (see [OHDSI/Hades#10](https://github.com/OHDSI/Hades/issues/10)).

### Usage

Replace the body of `.github/workflows/R_CMD_check_Hades.yaml` in a
package repository with the caller in
[`examples/R_CMD_check_Hades.yaml`](examples/R_CMD_check_Hades.yaml):

```yaml
on:
  push:
    branches: ['**']
  pull_request:
    branches: ['**']

name: R-CMD-check

jobs:
  R-CMD-check:
    uses: OHDSI/actions/.github/workflows/check-hades-package.yaml@main
    secrets: inherit
```

Notes for maintainers adopting the workflow:

- `secrets: inherit` is required. The check needs the package repository's
  test-server credentials (the `CDM5_*` / `CDM_*` secrets) and
  `CODECOV_TOKEN`; a reusable workflow can only access them when the
  caller passes them this way. The secret *names* referenced by the
  workflow are the ones the per-package copies already used, so no secret
  has to be renamed or re-created.
- The release job expects the same helper files the per-package workflow
  already relied on in the package repository root: the `compare_versions`
  perl script and `deploy.sh` (drat). They stay in the package repository;
  only the workflow moves here.
- Consider pinning the caller to a tag of this repository (e.g. `@v1`)
  instead of `@main` once tags exist, so changes here are adopted
  deliberately.

### Why a reusable workflow, not a composite action?

The earlier attempt in [`check-hades-package/`](check-hades-package/)
implemented the check as a composite action. That approach cannot work
for the HADES check: composite actions do not receive the calling
repository's `secrets` context, and the check needs the test-server
secrets. Reusable workflows called with `secrets: inherit` do receive
them, which is why the check now lives in a reusable workflow. The
composite action is kept for reference but should be considered
deprecated in favour of the workflow above.

check-hades-package
===================

This action checks a HADES package.

> **Deprecated:** this composite action is superseded by the reusable
> workflow in [`.github/workflows/check-hades-package.yaml`](../.github/workflows/check-hades-package.yaml).
> Composite actions do not receive the calling repository's `secrets`
> context, so this action cannot access the test-server credentials the
> check requires. See the [repository README](../README.md) for the
> migration path.

# Usage

Use the reusable workflow instead:

```yaml
jobs:
  R-CMD-check:
    uses: OHDSI/actions/.github/workflows/check-hades-package.yaml@main
    secrets: inherit
```

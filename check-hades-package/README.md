# check-hades-package (deprecated)

This composite action was an early attempt to share the HADES package
check across repositories. It is **deprecated**: a composite action cannot
access the calling repository's secrets, which the check and release steps
require.

Use the reusable workflow instead:
[`.github/workflows/check-hades-package.yaml`](../.github/workflows/check-hades-package.yaml),
invoked from a package with `secrets: inherit`. See the top-level
[README](../README.md) for usage and migration instructions.

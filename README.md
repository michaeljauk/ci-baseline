# ci-baseline

One reusable GitHub Actions workflow and one Renovate preset for pnpm repositories.

## What the workflow runs

One job, so a run pays for one runner start:

1. `pnpm install --frozen-lockfile` with the pnpm store cache and, if `turbo.json` exists, the Turborepo cache.
2. Blocking checks: the package.json scripts in `checks` (default `typecheck lint test`). With `affected: true` they run
   as `turbo run <checks> --affected` against the pull request base or the previous push.
3. Warn-only checks: the scripts in `warn-checks` (default `knip depcruise`). A failure adds a warning, not a red run.
4. Secret scan with Betterleaks over the new commits, and a dependency scan with osv-scanner. Both binaries are
   downloaded at a fixed version and checked against a pinned SHA-256. Both warn only until `scans-blocking: true`.
5. The run time against `budget-minutes` (default 5), shown in the job summary.

A script that a repository does not define is skipped (with `affected: true`: a task that `turbo.json` does not
define). If no diff base exists (first push, `workflow_dispatch`), the checks run for all packages. If none of the
configured checks exists, the run warns.

Warn mode softens findings only. A scan that fails to run (bad range, OSV API outage, failed download) fails the job.
Betterleaks ignores a repository's `.betterleaks.toml` or `.gitleaks.toml` (safe default for pull requests); only
`.betterleaksignore` fingerprints apply.

A pull request from a fork never runs on a self-hosted runner: the job is skipped when `runs-on` is not a hosted
`ubuntu-*` image.

## Updating a scanner

Change the version and both SHA-256 values in `node-ci.yml` together. `self-check.yml` downloads all four assets and
fails on a mismatch.

## Use it

```yaml
# .github/workflows/ci.yml
name: CI

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  ci:
    uses: michaeljauk/ci-baseline/.github/workflows/node-ci.yml@<commit sha> # main
    with:
      affected: true # Turborepo repos only
```

`runs-on` takes JSON, so a self-hosted runner group works too:
`runs-on: '{"group":"my-runners","labels":["my-label"]}'`.

## Renovate

```json
{ "extends": ["github>michaeljauk/ci-baseline"] }
```

The preset waits 3 days after a release, pins actions to commit SHAs, batches updates once a week, and lets security
fixes through at once.

## Turning a warn-only check into a blocking one

Move the script from `warn-checks` to `checks`, or set `scans-blocking: true`, after two weeks in warn mode with fewer
than 10 % false positives.

# Bunker CI

[![License](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE)

Shared, reusable GitHub Actions workflows for the open-source
[Bunker AI](https://karpizin.github.io/bunker-docs) repositories.

## Security baseline

`security-baseline.yml` runs four checks in one job, `Security baseline`.
GitHub bills every job for at least a minute, and the checks take seconds:

| Check | What it checks |
|---|---|
| Main promotion policy | Pull requests to `main` come from `develop`, or from `security-hotfix/*` whose patches are already in `develop` |
| Secret scan | gitleaks over the full history |
| Dependency vulnerability scan | Trivy, HIGH and CRITICAL with a fix available |
| Static application security scan | Semgrep `p/security-audit`, ERROR severity |

A failed check does not stop the others, and the job fails at the end. The dependency and source scans are
skipped for a pull request that touches only documents and for its merge into a
branch other than `main`. Secrets are always searched for.

All actions and tools are pinned to exact versions.

### Use it

```yaml
# .github/workflows/security.yml
name: Security
on:
  pull_request:
  push:
    branches: [develop, main]
permissions:
  contents: read
  pull-requests: read
jobs:
  security:
    uses: karpizin/bunker-ci/.github/workflows/security-baseline.yml@main
```

## Tested tree

The `tested-tree` action saves a second run after a merge. A pull request is
tested on its merge with the base branch. When nothing else got into the branch,
the merge gives the same files, and the push may skip the tests. When anything
differs, or the answer cannot be found, the tests run.

```yaml
jobs:
  already-tested:
    if: github.event_name == 'push' && github.ref != 'refs/heads/main' && !startsWith(github.ref, 'refs/tags/')
    runs-on: ubuntu-latest
    permissions:
      actions: read
      contents: read
    outputs:
      same: ${{ steps.tree.outputs.same }}
    steps:
      - uses: actions/checkout@v7
      - id: tree
        uses: karpizin/bunker-ci/.github/actions/tested-tree@main

  verify:
    needs: already-tested
    if: ${{ !cancelled() && needs.already-tested.outputs.same != 'true' }}
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      # ... the tests ...
      - uses: karpizin/bunker-ci/.github/actions/tested-tree@main
        if: github.event_name == 'pull_request'
```

The pull request leaves an artifact `tested-<workflow>-<tree>` for 14 days. The
push accepts it only from a successful run of the same workflow file.

## License

[Apache License 2.0](LICENSE).

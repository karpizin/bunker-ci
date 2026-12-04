# Bunker CI

[![License](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE)

Shared, reusable GitHub Actions workflows for the open-source
[Bunker AI](https://karpizin.github.io/bunker-docs) repositories.

## Security baseline

`security-baseline.yml` runs four jobs:

| Job | What it checks |
|---|---|
| Main promotion policy | Pull requests to `main` come from `develop`, or from `security-hotfix/*` whose patches are already in `develop` |
| Secret scan | gitleaks over the full history |
| Dependency vulnerability scan | Trivy, HIGH and CRITICAL with a fix available |
| Static application security scan | Semgrep `p/security-audit`, ERROR severity |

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

## License

[Apache License 2.0](LICENSE).

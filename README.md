# github-workflows

Wiederverwendbare GitHub-Actions-Workflows für die eigenen Repos. Änderungen, etwa eine neue
gitleaks-Version, werden hier einmal gemacht und mit einem neuen Tag ausgerollt.

## Secret Scan

Durchsucht die gesamte Git-Historie mit [gitleaks](https://github.com/gitleaks/gitleaks).
Aufruf im Repo als `.github/workflows/secret-scan.yml`:

```yaml
name: Secret Scan

on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: secret-scan-${{ github.ref }}
  cancel-in-progress: true

jobs:
  secret-scan:
    uses: hdrees/github-workflows/.github/workflows/secret-scan.yml@v1
```

Läuft auf `ubuntu-24.04`. Ein anderer Runner, etwa ein Self-hosted Runner, der keine Actions-Minuten
kostet, über den Input `runs-on` (Labels als JSON):

```yaml
jobs:
  secret-scan:
    uses: hdrees/github-workflows/.github/workflows/secret-scan.yml@v1
    with:
      runs-on: '["self-hosted", "platformio"]'
```

Der Runner braucht `curl`, `sha256sum` und `tar`.

## Versionen

- `v1` zeigt immer auf den neuesten kompatiblen Stand. Nach einer Änderung den Tag verschieben:
  `git tag -f v1 && git push -f origin v1`.
- Inkompatible Änderungen (z. B. neue Pflicht-Inputs) bekommen `v2`.

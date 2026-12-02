# tahuna-mf

Public distribution for the Second State Model Factory CLI.

## Install

The stable channel follows the production deployment.

```bash
curl -fsSL https://modelfactory.trysecondstate.com/install.sh | bash
tahuna-mf login
```

The nightly channel follows the latest successful build from `develop`.

```bash
curl -fsSL https://modelfactory.trysecondstate.com/install.sh | bash -s -- --channel nightly
```

The installer verifies SHA-256 checksums before installing the executable. Archives are available for macOS (Intel and Apple Silicon) and Linux (x86-64).

- [Stable version](https://modelfactory.trysecondstate.com/downloads/cli/version.txt)
- [Nightly version](https://develop.secondstate-model-factory.pages.dev/downloads/cli/version.txt)

## Connect to a self-hosted server

Use the same executable with a separate local sign-in profile. Set your server URL before logging in.

```bash
export TAHUNA_MF_API_URL=http://localhost:3000
export TAHUNA_MF_CONFIG_DIR="$HOME/.config/tahuna-mf-self-hosted"
tahuna-mf login
tahuna-mf run list
```

[Installation and manual downloads](https://secondstate-model-factory-docs.pages.dev/installation)

# Xtream VOD Unified

Bring your authorized Xtream/M3U movie and series sources into AIOStreams or Stremio through a self-hosted addon, with a web workspace for managing providers and manifests.

[![Stable](https://img.shields.io/badge/Stable-v0.6.2-blue)](https://github.com/olivergiangvu/xtream-vod-bridge/releases/tag/v0.6.2) [![CI](https://github.com/olivergiangvu/xtream-vod-bridge/actions/workflows/ci.yml/badge.svg)](https://github.com/olivergiangvu/xtream-vod-bridge/actions/workflows/ci.yml)

[Install](docs/install.md) · [User guide](docs/usage.md) · [Operations](docs/operations.md) · [Release notes](docs/release/v0.6.2.md)

## Features

- Movie and series stream matching using IMDb/TMDb identity.
- Multiple quality/format variants, including supported DV/HDR labels; progressive series hydration.
- Personal source workspaces and private addon manifests.
- User/Owner accounts, encrypted source credentials and signed playback relay.
- One Docker container, one SQLite store, protected HTTPS web UI.

| My Workspace | Administration |
| --- | --- |
| ![Source and manifest workspace](docs/screenshots/ui-workspace.webp) | ![System administration](docs/screenshots/ui-admin.webp) |
| Add, test and sync sources; create manifests | Manage users and view catalog health |

## How it works

```mermaid
flowchart LR
  P[Authorized VOD sources] --> X[Xtream VOD Unified]
  X <--> D[(SQLite)]
  X -->|Private addon manifest / streams| A[AIOStreams or Stremio]
  A --> C[Player]
  U[Web workspace] --> X
```

## Install

Requirements: Linux, Docker Compose, an authorized VOD provider, and a trusted HTTPS reverse proxy. v0.6.2 is a **source release**: build the Unified image locally; there is no public Docker image to pull.

```bash
git clone --branch v0.6.2 https://github.com/olivergiangvu/xtream-vod-bridge.git
cd xtream-vod-bridge
docker build -f Dockerfile.unified -t xtream-vod-unified:0.6.2 .
```

Follow the [installation guide](docs/install.md) to set private environment values, create an independent persistent volume, start the container and configure the HTTPS authentication boundary. The root compose.yaml is a historical restore reference, not a new-install template.

## Use it

Sign in to your protected /admin/ page. Add an authorized source, Test and Sync VOD, create a personal manifest and copy its URL privately into AIOStreams or Stremio. Test playback before relying on a new provider. The addon supplies VOD streams, not live TV/EPG or a replacement metadata service.

[User guide](docs/usage.md) · [Updates and backup](docs/operations.md) · [Security](SECURITY.md) · [Changelog](CHANGELOG.md). Never expose the raw backend, private manifests, provider credentials or database/key material.

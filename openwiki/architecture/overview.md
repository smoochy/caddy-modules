---
type: Architecture
title: caddy-modules Architecture Overview
description: High-level architecture of the caddy-modules repository covering the multi-stage Dockerfile build, xcaddy compilation, GitHub Actions workflow orchestration, upstream sources, registries, and OCI label traceability.
tags: [architecture, docker, caddy, xcaddy, github-actions, oci-labels, registries]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-10T20:40:57.845Z
sources:
  - id: openwiki-source-3cea697c8dad20efcc356a29
    resource: repo://.github/workflows/build_cloudflare-modules.yaml
  - id: openwiki-source-42ef8192a0f869c58499e372
    resource: repo://Dockerfile-cloudflare
generated: { by: "openwiki/0.9.0", at: "2026-12-10T20:40:57.845Z" }
---

# Architecture Overview

## System Context

The system comprises three primary domains: **Upstream Sources** (Caddy base image and addon repositories), the **Build Pipeline** (GitHub Actions workflow with dynamic discovery), and **Registries** (GHCR as canonical, Docker Hub as optional mirror). OCI image labels serve as the traceability mechanism linking builds across runs.

```mermaid
flowchart LR
    subgraph UPSTREAM [Upstream Sources]
        CADDY_BASE[caddy:latest\nbase image]
        ADDONS[Addon Repositories\nGitHub APIs]
    end

    subgraph PIPELINE [Build Pipeline]
        GH_ACTIONS[GitHub Actions\nbuild_cloudflare-modules.yaml]
        DECIDE[Decide Step\nVersion Fetch & Compare]
        BUILDX[Docker Buildx\nMulti-arch Build]
    end

    subgraph REGISTRIES [Registries]
        GHCR[(ghcr.io\nCanonical)]
        DHUB[(Docker Hub\nOptional Mirror)]
    end

    CADDY_BASE -->|crane digest/config| DECIDE
    ADDONS -->|GitHub API\n/releases /tags| DECIDE
    DECIDE -->|do_build=true| BUILDX
    BUILDX -->|push manifests+layers| GHCR
    GHCR -->|crane copy | DHUB

    classDef upstream fill:#e8f5e9,stroke:#2e7d32;
    classDef pipeline fill:#e3f2fd,stroke:#1565c0;
    classDef registry fill:#fff3e0,stroke:#ef6c00;
    class CADDY_BASE,ADDONS upstream;
    class GH_ACTIONS,DECIDE,BUILDX pipeline;
    class GHCR,DHUB registry;
```

## Core Components

### 1. Multi-Stage Dockerfile (`Dockerfile-cloudflare`)

**Build Stage** (`caddy:builder`):
- Uses `xcaddy` to compile Caddy with declared addons
- Each `--with` line adds a Go module at compile time
- Produces custom `/usr/bin/caddy` binary

**Final Stage** (`caddy:latest`):
- Copies only the compiled binary from builder
- Inherits Caddy's runtime configuration (entrypoint, user, etc.)
- Carries static OCI labels (title, description, url, documentation, licenses, source)

```dockerfile
# Build stage
FROM caddy:builder AS builder
RUN xcaddy build \
    --with github.com/caddy-dns/cloudflare \
    --with github.com/WeidiDeng/caddy-cloudflare-ip \
    --with github.com/fvbommel/caddy-combine-ip-ranges \
    --with github.com/lucaslorentz/caddy-docker-proxy/v2

# Final stage
FROM caddy:latest
COPY --from=builder /usr/bin/caddy /usr/bin/caddy

LABEL org.opencontainers.image.title="Caddy with additional modules"
LABEL org.opencontainers.image.description="Caddy web server image with several additional modules baked in"
LABEL org.opencontainers.image.url=https://caddyserver.com
LABEL org.opencontainers.image.documentation=https://caddyserver.com/docs
LABEL org.opencontainers.image.licenses=MIT
LABEL org.opencontainers.image.source="https://github.com/smoochy/caddy-modules"
```

**Key Properties:**
| Property | Detail |
|----------|--------|
| Base builder | `caddy:builder` (official, includes Go toolchain + xcaddy) |
| Base runtime | `caddy:latest` (minimal, non-root user, proper entrypoint) |
| Addon declaration | `--with github.com/owner/repo[@version]` lines |
| Comment handling | Lines starting with `#` ignored by build and workflow parser |
| Version pinning | None — `xcaddy` fetches latest compatible at build time |
| Go major versions | Path suffix `/v2`, `/v3` is part of module path (not a tag) |
| Build-time OCI labels | Passed via `docker/build-push-action` `labels:` input (base.name, base.tag, base.digest, base.version, cloudflare.version, addon.N.name, addon.N.version) — not baked into the Dockerfile |

### 2. GitHub Actions Workflow (`.github/workflows/build_cloudflare-modules.yaml`)

Single `build` job on `ubuntu-latest` with concurrency group `${{ github.workflow }}-${{ github.ref }}` (cancels in-progress runs on the same ref).

#### Trigger Conditions

| Trigger | Paths Filter | Behavior |
|---------|-------------|----------|
| Push to `main` | `Dockerfile-cloudflare`, `.dockerignore`, workflow file | Build + publish |
| Pull Request | Same as push | Validation build (no push) |
| Schedule | Daily `00 3 * * *` (03:00 UTC) | Check upstream, build if changed |
| Manual | `workflow_dispatch` with optional `force=true` | Build regardless of changes |

#### Job Phases

| Phase | Step ID | Purpose | Key Operations |
|-------|---------|---------|----------------|
| **Classify Changes** | `local_changes` | Detect local file changes | `git diff` base→head (PR) or before→current (push); outputs `image_inputs_changed`, `workflow_changed` |
| **Setup** | — | QEMU, Buildx, GHCR login | `docker/setup-qemu-action@v4`, `docker/setup-buildx-action@v4`, `docker/login-action@v4` (GHCR via `GITHUB_TOKEN`) |
| **Registries** | `registries` | Determine optional Docker Hub targets | Checks `DOCKERHUB_USERNAME` / `DOCKERHUB_TOKEN` secrets; outputs `dockerhub_enabled`, `dockerhub_image` |
| **Decide Build** | `decide` | Fetch upstream versions, compare with published image | ~350-line bash script: `crane digest/config` for base; GitHub API `/repos/{owner}/{repo}/releases` for addons; OCI label comparison; outputs `do_build`, versions, release notes, addon metadata |
| **Metadata** | `meta` | Generate tags and base labels | `docker/metadata-action@v6`: tags `latest`, `caddy-<ver>`, `caddy-v<ver>` |
| **Assert Tag Set** | (unnamed) | PR-only validation | Compares `docker/metadata-action` output against expected tag set for the detected `caddy_tag`; fails PR if mismatch |
| **Addon Labels** | `addon_labels` | Generate dynamic addon OCI labels | Reads `decide` outputs; produces `org.opencontainers.image.addon.N.name` + `.version` per discovered addon |
| **Build & Push** | — | Multi-arch build via Buildx | `docker/build-push-action@v7`: platforms `linux/amd64,linux/arm64,linux/arm/v7` (PR: amd64 only); cache `type=gha` |
| **Docker Hub Mirror** | `dockerhub_mirror` | Copy tags to Docker Hub (conditional) | `crane copy` for `latest` and `caddy-<ver>`; requires `DOCKERHUB_USERNAME` + `DOCKERHUB_TOKEN` secrets |
| **Summary** | — | Write job summary | Cats pre-rendered `/tmp/summary.md` to `$GITHUB_STEP_SUMMARY` |

#### Decide Step Detail (Core Logic)

The `decide` step implements the build decision algorithm:

```text
FORCED = true if:
  - workflow_dispatch with force=true
  - PR with image_inputs_changed OR workflow_changed
  - Push with image_inputs_changed

CHANGED = true if:
  - No current image exists (first build)
  - Caddy base digest changed (crane digest caddy:latest != stored org.opencontainers.image.base.digest)
  - Any addon version changed (GitHub API version != stored org.opencontainers.image.addon.N.version)

do_build = FORCED OR CHANGED
```

**Upstream Version Fetching:**
- **Caddy base**: `crane digest caddy:latest` + `crane config` → extract `org.opencontainers.image.version` label; fallback to version from History `created_by`
- **Each addon**: GitHub API `GET /repos/{owner}/{repo}/releases?per_page=10` → first stable release; fallback to `/tags`; fallback to latest commit SHA (short, 7 chars) on default branch
- **Release notes**: Fetched for Caddy and each addon; linked in job summary

### 3. Addon Discovery (Dynamic)

The workflow **parses the Dockerfile at runtime** to discover active addons — no hardcoded list:

```bash
grep -- '--with' Dockerfile-cloudflare | \
  while IFS= read -r line; do
    [[ "$line" =~ ^[[:space:]]*# ]] && continue
    [[ "$line" =~ --with[[:space:]]+([^[:space:]\\]+) ]]
    addon="${BASH_REMATCH[1]}"
  done
```

**Implications:**
- Adding a `--with` line automatically integrates it into version fetching, OCI labeling, and change detection
- Commented `--with` lines are ignored (enables easy toggling)
- Go major version suffix (`/v2`) is stripped for GitHub API calls (not part of repo path)

### 4. Image Tags

Published images carry three tag shapes:

| Tag Shape | Meaning |
|-----------|---------|
| `latest` | Always points to the newest build |
| `caddy-<x.y.z>` | Matches the Caddy base version used at build time; useful for reproducible deployments pinned to a specific Caddy release |
| `caddy-v<x.y.z>` | Same version, matching the upstream Caddy release tag name (e.g. `v2.11.4`); only emitted when `caddy_tag` is not `latest` |

### 5. Registries

| Registry | Role | Conditions |
|----------|------|------------|
| `ghcr.io/smoochy/caddy-cloudflare-modules` | Canonical | Published on every successful build (`do_build=true`, non-PR) |
| `smoochy84/caddy-cloudflare-modules` | Optional mirror | Only when `do_build=true`, not a PR, and both `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` secrets are configured; uses `crane copy` to mirror `latest` and `caddy-<ver>` tags |

GHCR authentication uses the built-in `GITHUB_TOKEN`. Docker Hub publishing is opt-in via repository secrets.

## Data Flow

The following sequence diagram shows the end-to-end data flow from upstream sources through the build pipeline to registries, with OCI labels as the traceability backbone.

```mermaid
sequenceDiagram
    autonumber
    participant GH as GitHub Actions
    participant CR as crane
    participant GHAPI as GitHub API
    participant DX as Docker Buildx
    participant GHCR as ghcr.io
    participant DH as Docker Hub

    Note over GH: Trigger (push/PR/schedule/manual)
    GH->>GH: Classify local changes (local_changes)
    GH->>CR: crane digest caddy:latest
    CR-->>GH: base digest
    GH->>CR: crane config caddy:latest
    CR-->>GH: base config (labels with version)
    GH->>GH: Parse Dockerfile --with lines
    loop For each addon
        GH->>GHAPI: GET /repos/{owner}/{repo}/releases
        GHAPI-->>GH: Latest release/tag/commit
        GH->>GHAPI: GET /repos/{owner}/{repo}/releases/tags/{tag} (notes)
        GHAPI-->>GH: Release body
    end
    GH->>CR: crane config ghcr.io/...:latest (if exists)
    CR-->>GH: Current image config (OCI labels)
    GH->>GH: Compare versions (decide step)
    alt do_build == true
        GH->>GH: Generate tags (meta) + addon labels (addon_labels)
        GH->>DX: build-push-action (multi-arch)
        DX->>GHCR: Push manifests + layers with labels
        opt Docker Hub enabled
            GH->>DH: crane copy ghcr.io/... -> docker.io/...
        end
    else
        GH->>GH: Skip build, write "no changes" summary
    end
    GH->>GH: Write job summary (versions, changelogs, tags)
```

## Extension Points

This page covers the high-level architecture. Detailed extension mechanics are documented separately:

- [Adding a module to the Cloudflare image](extension-points.md) — how to add a `--with` line and what happens automatically
- [Adding a new image variant](extension-points.md) — the two-file pattern (`Dockerfile-<name>` + `.github/workflows/build_<name>.yaml`) and required workflow customizations

Both extension paths rely on the dynamic addon discovery and OCI labeling described above; no workflow changes are required when adding modules to an existing variant.

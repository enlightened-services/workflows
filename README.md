# Enlightened Services — Workflows

Central reusable GitHub Actions workflows for the **Enlightened Services** (`enlightenedservices`) GitHub Organization.

---

## Available Workflows

### 1. `reusable-docker-build.yml`
Builds multi-arch (`linux/amd64`, `linux/arm64`) Docker images using Docker Buildx & QEMU, and pushes them to **GitHub Container Registry (GHCR)**.

**Runs manually only** (`workflow_dispatch`). A push to `main` or `dev` builds
and pushes nothing; deployments go manually to the web server only (see
`DEPLOY.md`).

#### Inputs
| Input | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `dockerfile` | `string` | *(required)* | Path to the `Dockerfile` (e.g. `./Dockerfile` or `./sib-studio/Dockerfile`) |
| `image_name` | `string` | *(required)* | Name of the image in GHCR (e.g. `es-sib-studio`) |
| `context` | `string` | `.` | Docker build context directory |
| `platforms` | `string` | `linux/amd64,linux/arm64` | Target platforms |
| `cache_scope` | `string` | `default` | Unique cache key scope |
| `push` | `boolean` | `true` | Whether to push the image to GHCR |

---

## Usage Examples

### A. From a Monorepo (such as `enlightened-services-apps`)

```yaml
# .github/workflows/app-sib-studio.yml
name: App — sib-studio

on:
  workflow_dispatch:

jobs:
  build:
    uses: enlightenedservices/workflows/.github/workflows/reusable-docker-build.yml@main
    with:
      context: .
      dockerfile: ./sib-studio/Dockerfile
      image_name: es-sib-studio
      cache_scope: sib-studio
```

### B. From a Standalone App Repository (e.g. `enlightenedservices/sib-studio`)

```yaml
# .github/workflows/build.yml
name: Build & Push

on:
  workflow_dispatch:

jobs:
  build:
    uses: enlightenedservices/workflows/.github/workflows/reusable-docker-build.yml@main
    with:
      dockerfile: ./Dockerfile
      image_name: es-sib-studio
```

---

## Configuring Organization Access

To be able to call this workflow from other repositories within the organization:
1. Go to **Settings** $\rightarrow$ **Actions** $\rightarrow$ **General**.
2. Under **Access**: check **"Accessible from repositories in the 'enlightenedservices' organization"**.

---

## Self-Hosted Runner (Debian 13)

See [docs/runner-setup-debian-13.md](docs/runner-setup-debian-13.md) for setting up the barebones
Debian 13 (amd64) host with the org-level runner (Git, Docker+Buildx+QEMU, `$HOME` fix, and required org secrets).

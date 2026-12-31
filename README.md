# workflows

Reusable GitHub Actions workflows shared by the apps running on the k3s
cluster described in `jchevertonwynne/homelab`.

Public because a private repo's reusable workflows need per-repo access
configuration to be callable, and there is nothing sensitive in here.

## build-image.yml

Builds a `linux/arm64` image and pushes it to GHCR with the three tags Flux
image automation expects. Call it from an app repo:

```yaml
name: Image
on:
  push:
    branches: [main]
    paths-ignore: ["**.md"]
  workflow_dispatch:

jobs:
  image:
    uses: jchevertonwynne/workflows/.github/workflows/build-image.yml@main
```

The calling repo needs a `Dockerfile` at its root and nothing else.

## release-image.yml

By itself `build-image.yml` deploys whatever compiles. To have an app's tests
pass first, without waiting for them before building:

```yaml
jobs:
  test:
    uses: ./.github/workflows/ci.yml
    permissions:
      contents: read

  image:
    uses: jchevertonwynne/workflows/.github/workflows/build-image.yml@main
    permissions:
      contents: read
      packages: write
    with:
      release: false

  release:
    needs: [test, image]
    uses: jchevertonwynne/workflows/.github/workflows/release-image.yml@main
    permissions:
      packages: write
```

The app's `ci.yml` needs `workflow_call:` among its triggers, no longer needs
`push:`, and must not name its concurrency group after `github.workflow`: in a
called workflow that is the caller's name, and the two would cancel each other.

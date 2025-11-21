# Multi-arch Node Hello World

Builds and pushes a multi-platform (amd64 + arm64) image to GHCR: ghcr.io/<owner>/multiarch-hello-world

Trigger: push to main or manual dispatch.

Local build example:
docker buildx build --platform linux/amd64,linux/arm64 -t ghcr.io/<owner>/multiarch-hello-world:latest --push .

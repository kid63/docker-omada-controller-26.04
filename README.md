# Omada beta 6.4.0.55 · Ubuntu 26.04

Branch `beta-secfix` builds linux/amd64 and linux/arm64. Edit Dockerfile and install-omada.sh on this branch. The workflow .github/workflows/beta.yml publishes `ghcr.io/kid63/docker-omada-controller-26.04:beta` and `:beta-latest`.

Use docker-compose.yml or docker-compose_bridge.yml according to network mode. Private images require GHCR authentication.

Derived on 2026-12-26 from [kid63/docker-omada-controller](https://github.com/kid63/docker-omada-controller/tree/beta-secfix), based on [Matthew Bentley's project](https://github.com/mbentley/docker-omada-controller). See LICENSE for AGPL terms.

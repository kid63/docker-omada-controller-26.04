# Omada release 6.4.0.53 · Ubuntu 26.04

Branch `release-secfix` builds linux/amd64 and linux/arm64. Edit Dockerfile and install-omada.sh on this branch. The workflow .github/workflows/release.yml publishes `ghcr.io/kid63/docker-omada-controller-26.04:release`.

Use docker-compose.yml or docker-compose_bridge.yml according to network mode. Private images require GHCR authentication.

Derived on 2026-12-26 from [kid63/docker-omada-controller](https://github.com/kid63/docker-omada-controller/tree/release-secfix), based on [Matthew Bentley's project](https://github.com/mbentley/docker-omada-controller). See LICENSE for AGPL terms.

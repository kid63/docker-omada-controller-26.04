# Omada Controller · Ubuntu 26.04

Independent build of Omada 6.4.0.55 beta for linux/amd64 and linux/arm64. Edit Dockerfile and install-omada.sh here. Pushes to main publish only `ghcr.io/kid63/docker-omada-controller-26.04:26.04` via .github/workflows/26.04.yml.

Dockhand uses compose-26.04.yaml and service omada-2604. Keep the existing stack name to reuse its named volumes. Host networking requires exclusive controller ports. Private packages require authenticated GHCR pulls.

Derived on 2026-12-26 from [kid63/docker-omada-controller](https://github.com/kid63/docker-omada-controller/tree/9db231fa05b8f3a0558fca28e73c4e3566d53bed), based on [Matthew Bentley's project](https://github.com/mbentley/docker-omada-controller). This repository has separate build, image and Compose targets. See LICENSE for AGPL terms.

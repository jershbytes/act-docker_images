# Container Images Repository

This repository contains custom Dockerfiles and automated CI/CD workflows for building and publishing container images to the GitHub Container Registry (`ghcr.io`).

## Available Images

| Image Name | Path / Directory | Base Image | Description | Registry / Tags | CI/CD |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **OpenTofu** | [`opentofu/`](./opentofu) | `alpine:3.24` | Lightweight OpenTofu standalone installer image supporting multi-architecture builds (`amd64`, `arm64`). | `ghcr.io/jershbytes/act-docker_images/tofu:latest`<br>`ghcr.io/jershbytes/act-docker_images/tofu:sha-edd9f76` | <img src="https://github.com/jershbytes/act-docker_images/actions/workflows/build-opentofu.yml/badge.svg" height="20" alt="Build Status"/> |

## CI/CD Automation

Images are automatically built and pushed via GitHub Actions (`.github/workflows/build-opentofu.yml`) upon pushing changes to the `main` branch or via manual workflow triggers.
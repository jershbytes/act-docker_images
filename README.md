# Container Images Repository

This repository contains custom Dockerfiles and automated CI/CD workflows for building and publishing container images to the GitHub Container Registry (`ghcr.io`).

## Available Images

| Image Name | Path / Directory | Base Image | Description | Registry / Tags |
| :--- | :--- | :--- | :--- | :--- |
| **OpenTofu** | [`opentofu/`](./opentofu) | `alpine:3.24` | Lightweight OpenTofu standalone installer image supporting multi-architecture builds (`amd64`, `arm64`). | `ghcr.io/<your-github-username>/<repo-name>:latest`<br>`ghcr.io/<your-github-username>/<repo-name>:sha-<commit>` |

## CI/CD Automation

Images are automatically built and pushed via GitHub Actions (`.github/workflows/build-opentofu.yml`) upon pushing changes to the `main` branch or via manual workflow triggers.
# Container Images Repository

This repository contains custom Dockerfiles and automated CI/CD workflows for building and publishing container images to the GitHub Container Registry (`ghcr.io`).

## Available Images

| Image Name | Path / Directory | Base Image | Description | Registry / Tags |
| :--- | :--- | :--- | :--- | :--- |
| **OpenTofu** | [`opentofu/`](./opentofu) | `alpine:3.24` | OpenTofu image usable as an `act` runner (includes `node`, `npm`, `git`, `bash`), multi-architecture (`amd64`, `arm64`). | `ghcr.io/jershbytes/act-docker_images/tofu:latest` | <br>
| **Ansible** | [`ansible/`](./ansible) | `alpine:3.24` | Ansible image usable as an `act` runner (includes `node`, `npm`, `git`, `bash`), multi-architecture (`amd64`, `arm64`). | `ghcr.io/jershbytes/act-docker_images/ansible:latest` |

## Using the images with `act`

Both images ship the runtime `act` needs *inside* the job container:

- `bash` — the shell `act` uses for `run:` steps
- `node` / `npm` — JavaScript actions (`actions/checkout`, `actions/setup-*`, …) are executed as `node <action>/dist/index.js`
- `git`, `curl`, `unzip`, `xz` — required by `actions/checkout` and many action scripts
- `sudo`, `coreutils` — expected by many actions; GNU tools instead of busybox applets
  (`sudo` is passwordless for the `wheel` group, matching GitHub-hosted runners)

```sh
act -P ubuntu-latest=ghcr.io/jershbytes/act-docker_images/ansible:latest
```

> **Note:** `actions/setup-node` downloads upstream glibc Node builds, which cannot execute on Alpine's musl libc. Use the preinstalled `node` (v24) instead of installing another version.


## CI/CD Automation
[![OpenTofu Image](https://github.com/jershbytes/act-docker_images/actions/workflows/build-opentofu.yml/badge.svg)](https://github.com/jershbytes/act-docker_images/actions/workflows/build-opentofu.yml)
[![Ansible Image](https://github.com/jershbytes/act-docker_images/actions/workflows/build-ansible.yml/badge.svg)](https://github.com/jershbytes/act-docker_images/actions/workflows/build-ansible.yml)

# Container Images Repository

This repository contains custom Dockerfiles and automated CI/CD workflows for building and publishing container images to the GitHub Container Registry (`ghcr.io`).

## Available Images

| Image Name | Path / Directory | Base Image | Description | Registry / Tags |
| :--- | :--- | :--- | :--- | :--- |
| **OpenTofu** | [`opentofu/`](./opentofu) | `alpine:3.24` | Lightweight OpenTofu standalone installer image supporting multi-architecture builds (`amd64`, `arm64`). | `ghcr.io/jershbytes/act-docker_images/tofu:latest` | <br>
| **Ansible** | [`ansible/`](./ansible) | `alpine:3.24` | Lightweight Ansible standalone installer image supporting multi-architecture builds (`amd64`, `arm64`). | `ghcr.io/jershbytes/act-docker_images/ansible:latest` |


## CI/CD Automation
[![OpenTofu Image](https://github.com/jershbytes/act-docker_images/actions/workflows/build-opentofu.yml/badge.svg)](https://github.com/jershbytes/act-docker_images/actions/workflows/build-opentofu.yml)
[![Ansible Image](https://github.com/jershbytes/act-docker_images/actions/workflows/build-ansible.yml/badge.svg)](https://github.com/jershbytes/act-docker_images/actions/workflows/build-ansible.yml)

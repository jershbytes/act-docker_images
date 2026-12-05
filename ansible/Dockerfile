FROM alpine:3.24

LABEL MAINTAINER="Joshua Ross. <contact@rossjm.dev>"

# act runner baseline:
#   nodejs/npm: JavaScript-based GitHub Actions (actions/checkout, setup-*, ...) run as `node <action>`
#   git/curl/unzip/xz: required by actions/checkout and common action scripts
#   sudo/coreutils: expected by many actions and action scripts (GNU tools over busybox)
# Passwordless sudo for the wheel group, matching GitHub-hosted runners (act runs as root
# by default; this covers non-root container users)
RUN apk add --update --no-cache \
        ansible \
        bash \
        coreutils \
        curl \
        git \
        nodejs \
        npm \
        openssh \
        sshpass \
        rsync \
        py3-passlib \
        sudo \
        unzip \
        xz \
    && echo '%wheel ALL=(ALL) NOPASSWD:ALL' > /etc/sudoers.d/wheel \
    && chmod 0440 /etc/sudoers.d/wheel

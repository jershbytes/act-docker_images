FROM alpine:3.24

# Install runtime dependencies for OpenTofu and for act as a runner image
# act runner baseline:
#   bash: act runs workflow steps with `bash -e`
#   nodejs/npm: JavaScript-based GitHub Actions (actions/checkout, setup-*, ...) run as `node <action>`
#   git/curl/unzip/xz: required by actions/checkout and common action scripts
#   sudo/coreutils: expected by many actions and action scripts (GNU tools over busybox)
# Passwordless sudo for the wheel group, matching GitHub-hosted runners (act runs as root
# by default; this covers non-root container users)
RUN apk add --no-cache \
        bash \
        ca-certificates \
        coreutils \
        curl \
        git \
        nodejs \
        npm \
        sudo \
        unzip \
        xz \
    && echo '%wheel ALL=(ALL) NOPASSWD:ALL' > /etc/sudoers.d/wheel \
    && chmod 0440 /etc/sudoers.d/wheel

LABEL MAINTAINER="Joshua Ross. <contact@rossjm.dev>"

# Download and install OpenTofu binary directly
ARG OPENTOFU_VERSION=1.8.8
RUN ARCH=$(uname -m) && \
    if [ "$ARCH" = "x86_64" ]; then TOFU_ARCH="amd64"; \
    elif [ "$ARCH" = "aarch64" ]; then TOFU_ARCH="arm64"; \
    else echo "Unsupported architecture: $ARCH" && exit 1; fi && \
    curl -fsSL https://github.com/opentofu/opentofu/releases/download/v${OPENTOFU_VERSION}/tofu_${OPENTOFU_VERSION}_linux_${TOFU_ARCH}.tar.gz -o /tmp/tofu.tar.gz && \
    tar -xzf /tmp/tofu.tar.gz -C /tmp && \
    mv /tmp/tofu /usr/local/bin/tofu && \
    chmod +x /usr/local/bin/tofu && \
    rm -rf /tmp/tofu.tar.gz /tmp/LICENSE /tmp/README.md

WORKDIR /workspace
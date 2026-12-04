FROM alpine:3.24

# Install runtime dependencies for OpenTofu
RUN apk add --no-cache curl git ca-certificates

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
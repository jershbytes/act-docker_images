FROM alpine:3.24

# Copy the installation script
COPY install-opentofu.sh /tmp/install-opentofu.sh

# Install dependencies needed for the script
RUN apk add --no-cache bash curl gpg gpg-agent git

# Run the installation script
RUN chmod +x /tmp/install-opentofu.sh && \
    /tmp/install-opentofu.sh --install-method standalone --install-path /usr/local/bin && \
    rm /tmp/install-opentofu.sh

# Add your other dependencies
RUN apk add --no-cache git

WORKDIR /workspace
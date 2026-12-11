# Use the official Home Assistant add-on base image
FROM ghcr.io/hassio-addons/base:14.0.0

# Define the Pangolin CLI version (fosrl/cli). The CLI embeds Newt: `pangolin-cli up site`
# accepts the same flags and environment variables as the standalone newt binary.
ARG PANGOLIN_CLI_VERSION=0.24.3
ENV PANGOLIN_CLI_VERSION=${PANGOLIN_CLI_VERSION}
# SHA256 checksums for PANGOLIN_CLI_VERSION above. Must be updated together with PANGOLIN_CLI_VERSION.
# Fetch them with:
#   for a in amd64 arm64 arm32 arm32v6; do printf '%s ' "$a"; \
#     curl -sL "https://github.com/fosrl/cli/releases/download/${PANGOLIN_CLI_VERSION}/pangolin-cli_linux_$a" \
#     | sha256sum | cut -d' ' -f1; done
ARG PANGOLIN_CLI_SHA256_AMD64="7b048b3fb0d39a9b942ab5529a872820680a98c31374371c88972e0248b7f383"
ARG PANGOLIN_CLI_SHA256_ARM64="1a84d14e9d55c28f00e7338ba856affe7e79a5fb3766875ce60287b04d379c6e"
ARG PANGOLIN_CLI_SHA256_ARM32="1399c1f82aa88c4ff0be8a1883442628d121f8d65a03473ddba10e86b6dd3112"
ARG PANGOLIN_CLI_SHA256_ARM32V6="0ed1dc002a8f94964bb76823fe049c5bef2b705015c4a94a8b0f01288bbb6ccd"

# Enable the health file (written by the embedded Newt once the tunnel is up)
ENV HEALTH_FILE=/tmp/healthy

# Install runtime dependencies and temporary build tooling
RUN apk add --no-cache bash jq && apk add --no-cache --virtual .build-deps curl

# Use Home Assistant's built-in BUILD_ARCH for safe architecture detection
ARG BUILD_ARCH
RUN \
    if [ "${BUILD_ARCH}" = "amd64" ]; then \
        DOWNLOAD_URL="https://github.com/fosrl/cli/releases/download/${PANGOLIN_CLI_VERSION}/pangolin-cli_linux_amd64"; \
        EXPECTED_SHA="${PANGOLIN_CLI_SHA256_AMD64}"; \
    elif [ "${BUILD_ARCH}" = "aarch64" ]; then \
        DOWNLOAD_URL="https://github.com/fosrl/cli/releases/download/${PANGOLIN_CLI_VERSION}/pangolin-cli_linux_arm64"; \
        EXPECTED_SHA="${PANGOLIN_CLI_SHA256_ARM64}"; \
    elif [ "${BUILD_ARCH}" = "armv7" ]; then \
        DOWNLOAD_URL="https://github.com/fosrl/cli/releases/download/${PANGOLIN_CLI_VERSION}/pangolin-cli_linux_arm32"; \
        EXPECTED_SHA="${PANGOLIN_CLI_SHA256_ARM32}"; \
    elif [ "${BUILD_ARCH}" = "armhf" ]; then \
        # armhf is ARMv6 in Home Assistant and needs the v6 binary, not arm32 (v7)
        DOWNLOAD_URL="https://github.com/fosrl/cli/releases/download/${PANGOLIN_CLI_VERSION}/pangolin-cli_linux_arm32v6"; \
        EXPECTED_SHA="${PANGOLIN_CLI_SHA256_ARM32V6}"; \
    else \
        echo "❌ ERROR: Unsupported Home Assistant architecture: ${BUILD_ARCH}"; exit 1; \
    fi && \
    echo "🔹 Downloading Pangolin CLI for ${BUILD_ARCH} from ${DOWNLOAD_URL}..." && \
    curl --ipv4 --proto '=https' --tlsv1.2 --retry 3 --retry-delay 2 --fail --silent --show-error -L -o /usr/bin/pangolin-cli "$DOWNLOAD_URL" && \
    if [ -z "$EXPECTED_SHA" ]; then \
        echo "❌ ERROR: No SHA256 configured for ${BUILD_ARCH}; refusing to ship an unverified binary"; exit 1; \
    fi && \
    # Important: exactly two regular spaces between the hash and the file path
    echo "${EXPECTED_SHA}  /usr/bin/pangolin-cli" | sha256sum -c - && \
    chmod +x /usr/bin/pangolin-cli && \
    apk del .build-deps

# Copy and prepare run script
COPY run.sh /run.sh
RUN chmod +x /run.sh

# Docker healthcheck. The CLI (embedded Newt) owns the health file itself: it's written when the tunnel
# ping succeeds and removed when the connection is lost. start-period gives the tunnel
# time to come up before the container can be marked unhealthy.
HEALTHCHECK --interval=30s --timeout=5s --retries=3 --start-period=60s \
  CMD test -f "$HEALTH_FILE" || exit 1

# Start the add-on
ENTRYPOINT ["/run.sh"]

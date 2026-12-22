# keploy-ci: Go + Docker daemon + common CI deps (Debian-based)
# Base includes: dockerd, docker CLI, buildx, containerd, runc
#
# CGO is only needed for Windows cross-compilation, which is handled
# by the keploy-ci-go-build image (with MinGW). This image builds
# Linux binaries with CGO_ENABLED=0.
FROM debian:trixie-slim

# One Go patch in every CI image that ships Go: this one (and every image FROM
# it), go-build, golint and ebpf-objects. A Go build cache is keyed by the
# toolchain that wrote it, so a cache shared across lanes on different patches
# splits, each lane rebuilding what the other cached. docker-build.yml holds
# them to one. GO_SHA256_* are go.dev's SHA-256 of each release tarball
# (https://go.dev/dl/?mode=json), checked before it is unpacked.
ARG GO_VERSION=1.27.3
ARG GO_SHA256_AMD64=65efbc80fdc1fa2cd2631cad5b481777a68e8725f34e89f50fc6ac714e379b40
ARG GO_SHA256_ARM64=a06e99309dbcbdca1a8ccd2282c3ee146e55930886e26b4f1193269587165f49
# Keep Docker "major.minor" aligned with the latest stable release.
ARG DOCKER_MAJOR_MINOR=29.1
# Provided automatically by BuildKit/buildx; fallback to dpkg when unset.
ARG TARGETARCH

# Install common CI utilities (no build/CGO deps — Linux builds use CGO_ENABLED=0).
RUN set -eux; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
        apparmor \
        bash \
        ca-certificates \
        coreutils \
        curl \
        git \
        gnupg \
        iproute2 \
        iptables \
        jq \
        lsof \
        net-tools \
        netcat-openbsd \
        openssh-client \
        openssl \
        passwd \
        procps \
        psmisc \
        python3 \
        socat \
        sudo \
        tar \
        uidmap \
        util-linux \
        xz-utils \
        zstd \
        pigz \
    ; \
    apt-get clean; \
    rm -rf /var/lib/apt/lists/*

# Install Docker Engine (dockerd + docker CLI + buildx + compose).
# Uses Docker's official Debian apt repository.
RUN set -eux; \
    ARCH="${TARGETARCH:-$(dpkg --print-architecture)}"; \
    install -m 0755 -d /etc/apt/keyrings; \
    curl -fsSL --retry 5 --retry-delay 2 --retry-all-errors https://download.docker.com/linux/debian/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg; \
    chmod a+r /etc/apt/keyrings/docker.gpg; \
    echo "deb [arch=${ARCH} signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian $(. /etc/os-release && echo \"$VERSION_CODENAME\") stable" \
      > /etc/apt/sources.list.d/docker.list; \
    apt-get update; \
    DOCKER_VERSION="$(apt-cache madison docker-ce | awk -v mm="$DOCKER_MAJOR_MINOR" '$3 ~ "^5:"mm"\\." {print $3; exit}')"; \
    if [ -z "$DOCKER_VERSION" ]; then \
        echo "ERROR: Docker Engine ${DOCKER_MAJOR_MINOR}.x not found in apt repo. Available docker-ce versions:"; \
        apt-cache madison docker-ce; \
        exit 1; \
    fi; \
    apt-get install -y --no-install-recommends \
        docker-ce="$DOCKER_VERSION" \
        docker-ce-cli="$DOCKER_VERSION" \
        containerd.io \
        docker-buildx-plugin \
        docker-compose-plugin; \
    apt-get clean; \
    rm -rf /var/lib/apt/lists/*

# Install Go.
RUN set -eux; \
    ARCH="${TARGETARCH:-$(dpkg --print-architecture)}"; \
    case "$ARCH" in \
        amd64|arm64) ;; \
        *) echo "Unsupported architecture: $ARCH"; exit 1 ;; \
    esac; \
    curl -fsSL --retry 5 --retry-delay 2 --retry-all-errors "https://go.dev/dl/go${GO_VERSION}.linux-${ARCH}.tar.gz" -o /tmp/go.tgz; \
    case "$ARCH" in amd64) sum="$GO_SHA256_AMD64" ;; arm64) sum="$GO_SHA256_ARM64" ;; esac; \
    echo "$sum  /tmp/go.tgz" | sha256sum -c -; \
    rm -rf /usr/local/go; \
    tar -C /usr/local -xzf /tmp/go.tgz; \
    rm -f /tmp/go.tgz

# No MinIO client. The CI object store behind MINIO_ENDPOINT is SeaweedFS (it
# replaced MinIO on 2026-09-25), and every lane reaches it through the repo's own
# .ci/scripts/s3.sh (scripts/ci/s3.sh in k8s-proxy): plain S3 over the curl this
# image already has. MinIO withdrew its distribution (dl.min.io answers 410 Gone,
# the Docker Hub images are gone), so baking `mc` kept a binary nobody can
# rebuild from upstream; the images derived from this one (node, playwright,
# lighthouse) carry the same s3.sh for their minio-cache helper.

ENV PATH="/usr/local/go/bin:/root/go/bin:${PATH}"
ENV GOPATH="/root/go"

# Helper script to start dockerd inside the step container.
# Supports optional DOCKERD_FLAGS (for example: "--registry-mirror=http://x:5000").
COPY start-docker /usr/local/bin/start-docker
RUN chmod +x /usr/local/bin/start-docker

# Optional but common for DinD.
VOLUME ["/var/lib/docker"]

# Default shell for CI.
SHELL ["/bin/sh", "-lc"]

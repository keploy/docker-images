# keploy-ci-playwright: keploy-ci-node + Playwright system deps + browsers + MongoDB tools
# Pre-installs the OS-level libraries Chromium needs (fonts, libatk, libnss, etc.),
# THE CHROMIUM BROWSER ITSELF, MongoDB Database Tools, certutil (so Chromium
# trusts keploy's CA), and CI utilities.
# Used by: playwright.yml, playwright-e2e.yml (Woodpecker CI)
# The base tag is a BUILD ARG, not a frozen literal.
#
# Every derived image here used to hard-code `FROM ghcr.io/keploy/keploy-ci:<tag>`,
# and nothing ever moved those literals: publish.yml rebuilds all variants on each
# release, but each one kept building on whatever base tag was current the day it
# was written. keploy-ci-node sat on 1.2.23 for nine releases, so when the base
# moved to Go 1.27 (#21) node — and everything FROM node, including playwright —
# silently stayed on Go 1.26. Downstream repos then built go-1.27 modules in a
# go-1.26 image and, because these images default GOTOOLCHAIN=auto, pulled a
# ~325MB toolchain at pipeline time instead of failing.
#
# publish.yml now passes BASE_TAG=<version being published>, so a derived image
# always sits on the base from the SAME release. The default below is only for a
# bare `docker build` outside CI.
# NOTE: node-1.2.32 is itself still Go 1.26 — the node tags only gain Go 1.27
# from the first release built with this change. So a bare local `docker build`
# of this image reproduces the old behaviour until then; CI always overrides
# BASE_TAG with the version being published.
ARG BASE_TAG=node-1.2.40
FROM ghcr.io/keploy/keploy-ci:${BASE_TAG}
ARG MONGO_TOOLS_VERSION=100.10.0

# Must track the `@playwright/test` version pinned in the consuming repo's
# package-lock.json (enterprise-ui: 1.62.1). Playwright resolves a browser build
# by revision, so a mismatch means the baked browser is ignored — see the note on
# the install step below for what happens then.
#
# 1.57.0 -> 1.62.1 moves the chromium revision from 1200 to 1234. Measured in
# enterprise-ui while the two were out of step: the baked directory is non-empty
# but holds 1200, so the consumer's restore guard reports "already present",
# skips the MinIO cache, and `npx playwright install` then pulls ~300 MiB from
# Microsoft's CDN (Chrome 184.3 MiB + Headless Shell 114.7 MiB) — about five
# minutes, on every one of ~16 lanes, on the critical path.
ARG PLAYWRIGHT_VERSION=1.62.1

# Debian trixie's libnss3-tools (certutil; see its install step below), from
# the same nss build as the libnss3 the image already has (2:3.110-1+deb13u5
# as of 2026-11-25). When Debian replaces this build (a security update or a
# point release), the archive stops serving it and the build fails at that
# install step, naming the version: set this to what
# `apt-cache policy libnss3-tools` shows then.
ARG NSS_TOOLS_VERSION=2:3.110-1+deb13u5

RUN set -eux; \
    # ── Playwright system dependencies (OS packages only).
    # These are the ~200 apt packages (fonts, libatk, libcups, libnss, etc.)
    # that Chromium needs at runtime. Rarely change.
    npx --yes playwright@${PLAYWRIGHT_VERSION} install-deps chromium; \
    \
    # ── The Chromium binary itself. BAKED, not fetched at pipeline time.
    #
    # This image used to ship the OS deps but deliberately NOT the browser, and
    # left every lane to pull ~170 MB from MinIO on every run. Measured in
    # enterprise-ui: up to 16 lanes fan out at once and all of them hit the same
    # MinIO host, which also serves the build artifact and the docker image cache
    # and tops out around 200-250 MiB/s in aggregate. A transfer that runs at
    # ~100 MiB/s on a quiet host collapses to ~22 MiB/s once the fleet is in
    # flight, and 70% of the ~39.6 GiB a single pipeline pulls is static content
    # exactly like this that never changes between runs.
    #
    # Downloading it once here, at image build time, is strictly better: the
    # bytes ship in a layer the agents already cache, and pipeline-time cost goes
    # to zero.
    #
    # Installed to the default location for the image's user: root, with HOME set
    # to /root, so the browsers land in /root/.cache/ms-playwright. That path
    # matters — it is what enterprise-ui's .ci/scripts/restore-playwright-cache.sh
    # probes, so a baked image short-circuits the MinIO restore with no change
    # needed there.
    #
    # It does NOT skip `npx playwright install`, and must not: that call is
    # deliberately unguarded on the consumer side. Playwright resolves a browser
    # by revision, so after a package-lock bump this directory is non-empty but
    # holds the WRONG build — a guard keyed on "is the directory non-empty" would
    # then skip the install too and every lane would die at "Executable doesn't
    # exist at .../chromium-<rev>". Letting the install run makes it a no-op when
    # the revision matches and a self-heal when it does not.
    #
    # Do not set PLAYWRIGHT_BROWSERS_PATH — that would move the browsers away
    # from where the restore probe looks and silently reintroduce the download.
    #
    # If the consuming repo bumps @playwright/test past PLAYWRIGHT_VERSION above,
    # nothing breaks: the revision will not match, and the runtime path falls back
    # to the MinIO cache and then to `npx playwright install`. That is a slow
    # pipeline, not a broken one — but it is the signal to rebuild this image.
    npx --yes playwright@${PLAYWRIGHT_VERSION} install chromium; \
    \
    # ── MongoDB Database Tools (mongorestore, mongodump, etc.)
    # Downloaded as .deb because the MongoDB apt repo GPG key uses SHA1
    # which Debian trixie rejects since 2026-02-01.
    ARCH="$(dpkg --print-architecture)"; \
    case "$ARCH" in \
        amd64) MONGO_ARCH="x86_64" ;; \
        arm64) MONGO_ARCH="aarch64" ;; \
        *) echo "Unsupported arch: $ARCH"; exit 1 ;; \
    esac; \
    curl -fsSL --retry 5 --retry-delay 2 --retry-all-errors -o /tmp/mongodb-database-tools.deb \
        "https://fastdl.mongodb.org/tools/db/mongodb-database-tools-debian12-${MONGO_ARCH}-${MONGO_TOOLS_VERSION}.deb"; \
    dpkg -i /tmp/mongodb-database-tools.deb || apt-get install -yf --no-install-recommends; \
    rm -f /tmp/mongodb-database-tools.deb; \
    \
    # ── CI utilities
    apt-get install -y --no-install-recommends zip zstd ffmpeg; \
    \
    # ── certutil (libnss3-tools), so Chromium trusts keploy's CA.
    # On Linux, Chromium takes its trusted CAs from the user's NSS database
    # ($HOME/.pki/nssdb), not from the system store. keploy (record, test, mock
    # record, mock replay) adds its CA there with certutil while it runs, as it
    # does to the system store, and removes it at exit. Without certutil keploy
    # warns once and adds nothing, so Chromium refuses keploy's certificate:
    # every HTTPS call a Playwright test makes through keploy ends in a failed
    # handshake ("remote error: tls: unknown certificate" in keploy's log) and is
    # neither recorded nor served. libnss3 itself comes from install-deps above;
    # certutil is in this separate package.
    apt-get install -y --no-install-recommends "libnss3-tools=${NSS_TOOLS_VERSION}"; \
    \
    # ── Cleanup
    apt-get clean; \
    rm -rf /var/lib/apt/lists/* /tmp/* /root/.npm/_cacache; \
    \
    # ── Verify
    mongorestore --version; \
    command -v certutil; \
    dpkg-query -W libnss3 libnss3-tools; \
    # The browsers are the whole point of this image now, and an empty directory
    # would ship silently: every consumer's probe checks only that the path is
    # non-empty, so a half-installed tree reads as "baked" and the tests then
    # fail far downstream with a missing-executable error. Assert here instead.
    test -d /root/.cache/ms-playwright; \
    test -n "$(ls -A /root/.cache/ms-playwright)"; \
    # Both halves, named. A lane needs the full browser AND the headless shell,
    # and "non-empty" is satisfied by either one alone.
    test -n "$(find /root/.cache/ms-playwright -maxdepth 1 -name 'chromium-*' -print -quit)"; \
    test -n "$(find /root/.cache/ms-playwright -maxdepth 1 -name 'chromium_headless_shell-*' -print -quit)"; \
    ls -1 /root/.cache/ms-playwright; \
    find /root/.cache/ms-playwright -name 'headless_shell' -o -name 'chrome' | head -5; \
    du -sh /root/.cache/ms-playwright; \
    # Record WHAT was baked, so a consumer can tell "browsers are present" from
    # "the browsers this lockfile actually wants are present" — the distinction
    # that costs ~300 MiB per lane when it is guessed instead of checked. The
    # probes downstream only test that the directory is non-empty, which a stale
    # revision satisfies; this file is what lets them do better without having to
    # know how Playwright lays the directory out.
    basename "$(find /root/.cache/ms-playwright -maxdepth 1 -name 'chromium-*' -print -quit)" \
      | sed 's/^chromium-//' > /root/.cache/ms-playwright/.baked-chromium-revision; \
    echo "${PLAYWRIGHT_VERSION}" > /root/.cache/ms-playwright/.baked-playwright-version; \
    echo "Baked Playwright ${PLAYWRIGHT_VERSION}, chromium revision $(cat /root/.cache/ms-playwright/.baked-chromium-revision)"

# ── Kubernetes CLIs for the DaemonSet / cloud-replay e2e lanes.
#
# Eight enterprise lanes (daemonset-{arm-race,crossapp-contam,
# go-timefreeze-nocommand,jsse-execrace,overlay-mark,podcache-arm,
# tls-record-replay} and selfhosted-cloud-replay) each fetched these three
# binaries from the public internet on every run — ~73 MiB per lane, ~580 MiB
# per PR pipeline, on each lane's critical path and each one a WAN dependency
# that can flake the lane.
#
# Every one of those lanes already guards the fetch with `if ! command -v <tool>`,
# so baking them here is picked up with no pipeline change and degrades safely:
# an older image simply downloads them as before.
#
# STANDARD kube-tool versions — kept in step with keploy-ci-kube/Dockerfile,
# which is the canonical source of truth for these across all e2e lanes. If you
# bump one, bump both. (helm moved v3.16.4 -> v3.17.3 to match the standard.)
ARG KIND_VERSION=v0.24.0
ARG KUBECTL_VERSION=v1.32.13
ARG HELM_VERSION=v3.17.3

RUN set -eux; \
    ARCH="$(dpkg --print-architecture)"; \
    curl -fsSLo /usr/local/bin/kind "https://kind.sigs.k8s.io/dl/${KIND_VERSION}/kind-linux-${ARCH}"; \
    chmod +x /usr/local/bin/kind; \
    curl -fsSLo /usr/local/bin/kubectl "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/${ARCH}/kubectl"; \
    chmod +x /usr/local/bin/kubectl; \
    curl -fsSL "https://get.helm.sh/helm-${HELM_VERSION}-linux-${ARCH}.tar.gz" \
      | tar -xz -C /tmp --strip-components=1 "linux-${ARCH}/helm"; \
    install -m 0755 /tmp/helm /usr/local/bin/helm; \
    rm -f /tmp/helm; \
    kind version; \
    kubectl version --client; \
    helm version --short

# Cache helper for npm/Go caching in the CI object store, and the S3 client it
# speaks through (s3.sh, the shared copy; see keploy-ci-node/Dockerfile).
COPY minio-cache /usr/local/bin/minio-cache
COPY s3.sh /usr/local/lib/keploy-ci/s3.sh
RUN chmod +x /usr/local/bin/minio-cache /usr/local/lib/keploy-ci/s3.sh

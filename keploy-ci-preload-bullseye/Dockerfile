# keploy-ci-preload-bullseye: Debian 11 bullseye (glibc 2.31) with gcc,
# OpenSSL 1.1 (libssl.so.1.1) and libpq 13 (libpq.so.5) headers and runtime
# libraries baked in.
# Used by: keploy/enterprise preload-shim-matrix lane (amd64 + arm64) so matrix
# cells run with --network=none instead of fetching from archive.debian.org at
# test time.
FROM debian:bullseye-slim@sha256:e5b6442dd2e9684cf5e87d8338b5968f3b348636fc0be6d7850a381e3731a2bd

RUN set -eux; \
    printf '%s\n' \
      'Acquire::Check-Valid-Until "false";' \
      'Acquire::Retries "7";' \
      'Acquire::Retries::Delay::Maximum "40";' \
      'Acquire::http::Timeout "30";' \
      'Acquire::https::Timeout "30";' \
      'APT::Update::Error-Mode "any";' \
      > /etc/apt/apt.conf.d/80-build-fetch; \
    printf '%s\n' \
      'deb http://archive.debian.org/debian bullseye main' \
      'deb http://archive.debian.org/debian-security bullseye-security main' \
      > /etc/apt/sources.list; \
    apt-get update; \
    DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
      gcc \
      libc6-dev \
      libssl-dev \
      libpq-dev; \
    rm -rf /var/lib/apt/lists/* /etc/apt/apt.conf.d/80-build-fetch

# Fail at image build time if the toolchain or expected distro SONAMEs drift.
RUN set -eux; \
    gcc --version; \
    ldd --version | grep -qF '2.31'; \
    printf '#include <openssl/ssl.h>\nint main(void) { return TLS_client_method() == 0; }\n' > /tmp/smoke_ssl.c; \
    gcc -O2 /tmp/smoke_ssl.c -lssl -lcrypto -lpthread -o /tmp/smoke_ssl; \
    ldd /tmp/smoke_ssl | grep -q 'libssl\.so\.1\.1'; \
    printf '#include <libpq-fe.h>\nint main(void) { char *e = 0; PQconninfoFree(PQconninfoParse("", &e)); return 0; }\n' > /tmp/smoke_pq.c; \
    gcc -O2 -I/usr/include/postgresql /tmp/smoke_pq.c -lpq -o /tmp/smoke_pq; \
    ldd /tmp/smoke_pq | grep -q 'libpq\.so\.5'; \
    rm -f /tmp/smoke_ssl.c /tmp/smoke_ssl /tmp/smoke_pq.c /tmp/smoke_pq

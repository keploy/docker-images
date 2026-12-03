# keploy-ci-preload-bookworm: Debian 12 bookworm (glibc 2.36) with gcc,
# OpenSSL 3 (libssl.so.3) and libpq 15 (libpq.so.5) headers and runtime
# libraries baked in.
# Used by: keploy/enterprise preload-shim-matrix lane (amd64 + arm64) so matrix
# cells run with --network=none instead of fetching from Debian mirrors at test
# time.
FROM debian:bookworm-slim@sha256:e67eeead736ff7bbe258ef088bff683635c561b1fcfefad0806c1df4ab49ce0e

RUN set -eux; \
    printf '%s\n' \
      'Acquire::Retries "7";' \
      'Acquire::Retries::Delay::Maximum "40";' \
      'Acquire::http::Timeout "30";' \
      'Acquire::https::Timeout "30";' \
      'APT::Update::Error-Mode "any";' \
      > /etc/apt/apt.conf.d/80-build-fetch; \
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
    ldd --version | grep -qF '2.36'; \
    printf '#include <openssl/ssl.h>\nint main(void) { return TLS_client_method() == 0; }\n' > /tmp/smoke_ssl.c; \
    gcc -O2 /tmp/smoke_ssl.c -lssl -lcrypto -lpthread -o /tmp/smoke_ssl; \
    ldd /tmp/smoke_ssl | grep -q 'libssl\.so\.3'; \
    printf '#include <libpq-fe.h>\nint main(void) { char *e = 0; PQconninfoFree(PQconninfoParse("", &e)); return 0; }\n' > /tmp/smoke_pq.c; \
    gcc -O2 -I/usr/include/postgresql /tmp/smoke_pq.c -lpq -o /tmp/smoke_pq; \
    ldd /tmp/smoke_pq | grep -q 'libpq\.so\.5'; \
    rm -f /tmp/smoke_ssl.c /tmp/smoke_ssl /tmp/smoke_pq.c /tmp/smoke_pq

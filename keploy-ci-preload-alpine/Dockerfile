# keploy-ci-preload-alpine: Alpine 3.20 (musl) with openssl CLI, gcc, musl-dev,
# OpenSSL 3 (libssl.so.3) and libpq 16 (libpq.so.5) headers and runtime
# libraries baked in.
# Used by: keploy/enterprise preload-shim-matrix lane (amd64 + arm64) so
# certificate generation, musl probe builds, and real libssl/libpq cells run
# with --network=none instead of calling apk at test time.
FROM alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc

RUN set -eux; \
    ok=0; \
    for attempt in 1 2 3 4 5; do \
      if apk add --no-cache openssl gcc musl-dev openssl-dev libpq-dev; then \
        ok=1; break; \
      fi; \
      sleep $((attempt * 5)); \
    done; \
    [ "$ok" -eq 1 ]

# Fail at image build time if the toolchain or expected distro SONAMEs drift.
RUN set -eux; \
    openssl version; \
    gcc --version; \
    printf '#include <openssl/ssl.h>\nint main(void) { return TLS_client_method() == 0; }\n' > /tmp/smoke_ssl.c; \
    gcc -O2 /tmp/smoke_ssl.c -lssl -lcrypto -lpthread -o /tmp/smoke_ssl; \
    ldd /tmp/smoke_ssl | grep -q 'libssl\.so\.3'; \
    printf '#include <libpq-fe.h>\nint main(void) { char *e = 0; PQconninfoFree(PQconninfoParse("", &e)); return 0; }\n' > /tmp/smoke_pq.c; \
    gcc -O2 -I/usr/include/postgresql /tmp/smoke_pq.c -lpq -o /tmp/smoke_pq; \
    ldd /tmp/smoke_pq | grep -q 'libpq\.so\.5'; \
    rm -f /tmp/smoke_ssl.c /tmp/smoke_ssl /tmp/smoke_pq.c /tmp/smoke_pq

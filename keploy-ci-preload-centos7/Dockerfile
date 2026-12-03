# keploy-ci-preload-centos7: CentOS 7 (glibc 2.17) with gcc, OpenSSL 1.0.2
# (libssl.so.10) and libpq (libpq.so.5) headers and runtime libraries baked in.
# Used by: keploy/enterprise preload-shim-matrix lane (amd64 + arm64) so matrix
# cells compile probes and exercise real distro libssl/libpq with --network=none
# instead of fetching from CentOS Vault mirrors at test time.
FROM centos:7@sha256:be65f488b7764ad3638f236b7b515b3678369a5124c47b8d32916d6487418ea4

RUN set -eux; \
    sed -i \
      -e 's|^mirrorlist=|#mirrorlist=|g' \
      -e 's|^#baseurl=http://mirror.centos.org/centos/\$releasever|baseurl=http://linuxsoft.cern.ch/centos-vault/7.9.2009|g' \
      -e 's|^#baseurl=http://mirror.centos.org/altarch/\$releasever|baseurl=http://linuxsoft.cern.ch/centos-vault/altarch/7.9.2009|g' \
      /etc/yum.repos.d/CentOS-*.repo; \
    ok=0; \
    for mirror in "http://linuxsoft.cern.ch/centos-vault" "https://vault.centos.org"; do \
      if [ "$mirror" = "https://vault.centos.org" ]; then \
        sed -i 's|http://linuxsoft.cern.ch/centos-vault|https://vault.centos.org|g' /etc/yum.repos.d/CentOS-*.repo; \
      fi; \
      for attempt in 1 2 3; do \
        if yum install -y --setopt=retries=7 --setopt=timeout=30 \
          gcc openssl-devel postgresql-devel postgresql-libs; then \
          ok=1; break 2; \
        fi; \
        yum clean metadata || true; \
        sleep $((attempt * 10)); \
      done; \
    done; \
    [ "$ok" -eq 1 ]; \
    yum clean all; \
    rm -rf /var/cache/yum

# Fail at image build time if the toolchain or expected distro SONAMEs drift.
RUN set -eux; \
    gcc --version; \
    ldd --version | grep -qF '2.17'; \
    printf '#include <openssl/ssl.h>\nint main(void) { SSL_library_init(); return 0; }\n' > /tmp/smoke_ssl.c; \
    gcc -O2 /tmp/smoke_ssl.c -lssl -lcrypto -o /tmp/smoke_ssl; \
    ldd /tmp/smoke_ssl | grep -q 'libssl\.so\.10'; \
    printf '#include <libpq-fe.h>\nint main(void) { void *volatile p = (void *)PQconnectdb; return p == 0; }\n' > /tmp/smoke_pq.c; \
    gcc -O2 /tmp/smoke_pq.c -lpq -o /tmp/smoke_pq; \
    ldd /tmp/smoke_pq | grep -q 'libpq\.so\.5'; \
    rm -f /tmp/smoke_ssl.c /tmp/smoke_ssl /tmp/smoke_pq.c /tmp/smoke_pq

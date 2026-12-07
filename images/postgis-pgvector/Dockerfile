# Pinned to the digest the infra-postgres clusters run, not the moving 15-3.5 tag: a rebuilt base can bring
# another glibc (silently breaking text indexes of glibc-collated databases) or another PostGIS version.
FROM ghcr.io/cloudnative-pg/postgis@sha256:1ba423156a7ddbbe354dead4e78e17797c3ce48fd3709851a64d751080b5b517

USER root
SHELL ["/bin/bash", "-o", "pipefail", "-c"]
# The base is Debian bullseye (EOL): its PGDG repository moved to the archive host
RUN grep -rl 'apt.postgresql.org' /etc/apt/sources.list /etc/apt/sources.list.d 2>/dev/null \
      | xargs sed -i 's#http://apt.postgresql.org/pub/repos/apt#http://apt-archive.postgresql.org/pub/repos/apt#' \
    && apt-get update \
    && apt-get install -y --no-install-recommends postgresql-15-pgvector=0.8.6-1.pgdg11+1 \
    && rm -rf /var/lib/apt/lists/*
USER 26

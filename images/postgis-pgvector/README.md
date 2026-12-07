# PostGIS with pgvector for CloudNativePG

A CloudNativePG operand image: PostGIS plus the [pgvector](https://github.com/pgvector/pgvector) extension, so a cluster can run both `CREATE EXTENSION postgis` and `CREATE EXTENSION vector`.

## What this image does

The upstream `ghcr.io/cloudnative-pg/postgis:15-3.5` image ships PostGIS but not pgvector, and the upstream images that include pgvector (`15-3.6-standard-*`) also move to PostGIS 3.6 and a newer glibc. This image keeps everything the clusters already run and adds only pgvector:

- Built `FROM` the exact digest of `ghcr.io/cloudnative-pg/postgis:15-3.5` that runs today: PostgreSQL 15.13, PostGIS 3.5.2, Debian bullseye with glibc 2.31. Switching a cluster to this image changes nothing but the added extension, so no PostGIS upgrade or reindex is needed.
- Installs `postgresql-15-pgvector` 0.8.6 from the PGDG archive (the bullseye repository is frozen, so the pinned package can't change).
- Runs as the base image's `postgres` user (UID 26).

## Usage

Set it as the CloudNativePG cluster image, for example in the `cloudnative-postgres` chart values:

```yaml
postgres:
  cluster:
    imageName: <registry>/infra/postgis-pgvector:<version>
```

Switching the image restarts the cluster's instances. Then, in each database that needs it: `CREATE EXTENSION vector;`

## Base Image

- `ghcr.io/cloudnative-pg/postgis:15-3.5` (pinned by digest)

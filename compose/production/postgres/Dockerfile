# Local/CI Postgres image to mirror production's major version; Cloud SQL provides
# the actual production database, so this image is only used by docker-compose.
# Pinned by digest (OSSF Scorecard Pinned-Dependencies); Dependabot's docker
# ecosystem bumps the digest+tag together so patches still flow.
FROM docker.io/postgres:17-alpine3.24@sha256:f9cf3e1f0066f0eb0c48707d864f0ac5941e9ff454a072077d97a4d278d07d73

# =============================================================================
# WaterPulse Caddy — Dockerfile
# =============================================================================
#
# The stock caddy image plus current Alpine security updates. Nothing else is
# changed: the Caddyfile is still bind-mounted by docker-compose.yml, and the
# Caddy binary is the unmodified upstream build.
#
# Why this exists (SEC-AUDIT-2026.2, finding I-1):
#   An image tag is a snapshot of the Alpine packages on the day it was built.
#   When the audit ran (23 Nov 2026), caddy:2.11.9-alpine still carried
#   zlib 1.3.2-r1 and OpenSSL 3.5.9-r0, both of which Alpine had already
#   patched. "apk upgrade" pulls the patched packages into our image without
#   waiting for the tag to be rebuilt upstream.
#
# Layer caching: Docker caches the RUN line below, so a plain rebuild does NOT
# re-check for newer packages. To pick up Alpine fixes published later:
#   docker compose build --pull --no-cache caddy
#
# The base tag stays pinned to an exact version; Dependabot (docker ecosystem,
# directory /docker/caddy) proposes Caddy version bumps.
# =============================================================================

FROM caddy:2.11.9-alpine

RUN apk upgrade --no-cache

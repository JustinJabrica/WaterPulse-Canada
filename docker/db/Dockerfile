# =============================================================================
# WaterPulse Database — Dockerfile
# =============================================================================
#
# The stock PostgreSQL image plus current Alpine security updates. PostgreSQL
# itself, its entrypoint and its data layout are unchanged.
#
# Why this exists (SEC-AUDIT-2026.2, finding I-2):
#   An image tag is a snapshot of the Alpine packages on the day it was built.
#   When the fix was applied (26 Nov 2026), the newest postgres:19.0-alpine
#   build had the patched OpenSSL and zlib but still carried libxml2
#   2.13.9-r2; Alpine's fix for CVE-2026-86144 is 2.13.9-r3. "apk upgrade"
#   pulls that in without waiting for the tag to be rebuilt upstream.
#
# Why the digest: Docker Hub rebuilds the 19.0-alpine tag in place, so the tag
# alone can mean different images on different machines. The @sha256 digest
# names one exact build. Dependabot (docker ecosystem, directory /docker/db)
# proposes a new digest when the tag is rebuilt; k8s/db-deployment.yaml pins
# the same one.
#
# Layer caching: Docker caches the RUN line below, so a plain rebuild does NOT
# re-check for newer packages. To pick up Alpine fixes published later:
#   docker compose build --pull --no-cache db
#
# Major-version upgrades are a dump/restore, never an image bump — see
# waterpulse-backend/README.md, "Upgrading PostgreSQL".
# =============================================================================

FROM postgres:19.0-alpine@sha256:cac45fb483caee3668946088a1c0532db89d5285c28dbfeac889b4068296e06f

RUN apk upgrade --no-cache

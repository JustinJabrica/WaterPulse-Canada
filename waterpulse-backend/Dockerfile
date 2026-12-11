# =============================================================================
# WaterPulse Backend — Dockerfile
# =============================================================================
#
# Builds the FastAPI backend image with Python 3.15.
#
# Uses python:3.15-slim (Debian-based) rather than Alpine because the
# asyncpg and psycopg2-binary packages include C extensions that compile
# more reliably on Debian. The slim variant keeps the image small (~150 MB).
#
# Layer caching strategy:
#   1. Copy requirements.txt first and install dependencies
#   2. Then copy application code
#   This means changing a Python file does NOT re-trigger pip install —
#   only changes to requirements.txt invalidate the dependency layer.
#
# The entrypoint.sh script handles:
#   1. Waiting for PostgreSQL to accept queries (psycopg2 with individual
#      connection params from environment variables, not DATABASE_URL_SYNC)
#   2. Running Alembic migrations (alembic upgrade head)
#   3. Starting uvicorn (with any extra args passed via docker-compose command)
#
# Build:   docker build -t waterpulse-backend ./waterpulse-backend
# Run:     docker run -p 8000:8000 --env-file .env waterpulse-backend
# =============================================================================

FROM python:3.16.0a2-slim

# No .pyc files in the image or the dev bind mounts; unbuffered logs.
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

# ── OS security updates ──────────────────────────────────────────────────────
# An image tag is a snapshot of the Debian packages on the day it was built,
# and python:3.15.2-slim has gone more than two weeks between rebuilds while
# fixed glibc and zlib packages were already published (SEC-AUDIT-2026.2,
# finding I-3). Upgrading here closes that gap. Python links against these
# system libraries (OpenSSL for outbound HTTPS, zlib for gzip responses), so
# unlike in the Alpine images they are on the app's actual code path.
#
# Docker caches this layer, so a plain rebuild does NOT re-check for newer
# packages. To pick up fixes published later:
#   docker compose build --pull --no-cache backend
RUN apt-get update \
 && DEBIAN_FRONTEND=noninteractive apt-get upgrade -y --no-install-recommends \
 && rm -rf /var/lib/apt/lists/*

# ── Install Python dependencies ──────────────────────────────────────────────
# Copied separately from source code so this layer is cached as long as
# requirements.txt hasn't changed. --no-cache-dir saves ~50 MB of pip cache.
COPY requirements.txt .
RUN pip install --no-cache-dir --upgrade pip \
 && pip install --no-cache-dir -r requirements.txt

# ── Copy Alembic configuration and migration scripts ─────────────────────────
# alembic.ini must be in WORKDIR because it uses relative paths.
# alembic/env.py imports app.config, so the app/ directory must also be present.
COPY alembic.ini .
COPY alembic/ alembic/

# ── Copy application source code ─────────────────────────────────────────────
COPY app/ app/

# ── Copy and prepare the entrypoint script ───────────────────────────────────
# chmod +x ensures the script is executable inside the Linux container,
# regardless of the file permissions on the Windows host.
COPY entrypoint.sh .
RUN chmod +x entrypoint.sh

# ── Run as an unprivileged user ──────────────────────────────────────────────
# The app needs no root privileges (port 8000 is unprivileged). A fixed UID
# keeps file ownership predictable across rebuilds and k8s securityContext.
RUN groupadd --system --gid 10001 app \
 && useradd --system --uid 10001 --gid app --no-create-home app \
 && chown -R app:app /app
USER app

# ── Container configuration ──────────────────────────────────────────────────
# Port 8000 is the default uvicorn port used in entrypoint.sh.
# ENTRYPOINT runs the migration + startup script; extra args from
# docker-compose "command" (e.g., --reload) are appended via "$@".
EXPOSE 8000
ENTRYPOINT ["./entrypoint.sh"]

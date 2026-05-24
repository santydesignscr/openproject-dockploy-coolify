# OpenProject 17 Deployment on Dokploy / Coolify (with Caddy Proxy)

This document describes a working Docker Compose setup for deploying OpenProject 17 with PostgreSQL, Memcached, Hocuspocus collaboration, and a Caddy reverse proxy layer designed for Dokploy/Coolify environments.

# Architecture Overview

* Caddy → reverse proxy entry point
* OpenProject Web (Puma)
* OpenProject Worker
* OpenProject Cron
* OpenProject Seeder
* PostgreSQL database
* Memcached cache
* Hocuspocus collaboration server

# Docker Compose

```yaml
# ============================================================================
# OpenProject 17 on Dokploy/Coolify — with Caddy sidecar
# ----------------------------------------------------------------------------
# Single domain in Dokploy/Coolify UI (openproject.example.com) -> "proxy" service (Caddy)
#   - Caddy forces X-Forwarded-Proto=https towards OpenProject (fixes 422 CSRF)
#   - Hocuspocus WebSocket runs under /ws path on same domain (no subdomain)
#
# DOKPLOY STEPS (UI):
#   1) Point domain openproject.example.com to the "proxy" service, Container Port = 80.
#   2) Environment variables:
#        OPENPROJECT_HOST__NAME=openproject.example.com
#        OPENPROJECT_HTTPS=true
#        COLLABORATIVE_SERVER_URL=wss://openproject.example.com/ws
#        COLLABORATIVE_SERVER_SECRET=<your secret>
#        SECRET_KEY_BASE=<openssl rand -hex 64>
#        POSTGRES_PASSWORD=<your password>
#   3) Deploy service.
# ============================================================================

volumes:
  pgdata:
  opdata:

configs:
  caddyfile:
    content: |
      :80 {
          # Hocuspocus WebSocket under /ws (Caddy handles upgrade automatically)
          @hocuspocus path /ws /ws/*
          handle @hocuspocus {
              reverse_proxy hocuspocus:1234 {
                  header_up X-Forwarded-Proto https
                  header_up X-Forwarded-Ssl on
              }
          }
          # Everything else -> web application (Puma)
          handle {
              reverse_proxy web:8080 {
                  header_up X-Forwarded-Proto https
                  header_up X-Forwarded-Ssl on
              }
          }
      }

services:
  # --------------------------------------------------------------------------
  # Caddy: single entry point. Receives from Traefik (HTTP) and rewrites proto.
  # Dokploy/Coolify domain must point HERE (Container Port 80).
  # --------------------------------------------------------------------------
  proxy:
    image: caddy:2-alpine
    restart: unless-stopped
    configs:
      - source: caddyfile
        target: /etc/caddy/Caddyfile
    depends_on:
      web:
        condition: service_healthy
      hocuspocus:
        condition: service_started
    networks:
      - dokploy-network
      - default

  # --------------------------------------------------------------------------
  # PostgreSQL
  # --------------------------------------------------------------------------
  db:
    image: postgres:${POSTGRES_VERSION:-17}
    restart: unless-stopped
    stop_grace_period: "3s"
    volumes:
      - pgdata:/var/lib/postgresql/data
    environment:
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-CHANGE_ME_IMMEDIATELY}
      POSTGRES_DB: openproject
    command:
      - "postgres"
      - "-c"
      - "shared_buffers=256MB"
      - "-c"
      - "work_mem=4MB"
      - "-c"
      - "maintenance_work_mem=64MB"
      - "-c"
      - "effective_cache_size=512MB"
      - "-c"
      - "max_connections=50"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d openproject"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s

  # --------------------------------------------------------------------------
  # Memcached
  # --------------------------------------------------------------------------
  cache:
    image: memcached
    restart: unless-stopped
    command: ["-l", "0.0.0.0", "-m", "64"]

  # --------------------------------------------------------------------------
  # Seeder (runs once and exits)
  # --------------------------------------------------------------------------
  seeder:
    image: openproject/openproject:${TAG:-17-slim}
    restart: "no"
    command: "./docker/prod/seeder"
    environment:
      OPENPROJECT_HTTPS: "${OPENPROJECT_HTTPS:-true}"
      OPENPROJECT_HOST__NAME: "${OPENPROJECT_HOST__NAME:-localhost}"
      OPENPROJECT_HSTS: "${OPENPROJECT_HSTS:-false}"
      OPENPROJECT_RAILS__CACHE__STORE: "memcache"
      OPENPROJECT_CACHE__MEMCACHE__SERVER: "cache:11211"
      OPENPROJECT_RAILS__RELATIVE__URL__ROOT: "${OPENPROJECT_RAILS__RELATIVE__URL__ROOT:-}"
      DATABASE_URL: "postgres://postgres:${POSTGRES_PASSWORD:-CHANGE_ME_IMMEDIATELY}@db/openproject?pool=20&encoding=unicode&reconnect=true"
      SECRET_KEY_BASE: "${SECRET_KEY_BASE:-GENERATE_ME_WITH_openssl_rand_hex_64}"
    volumes:
      - opdata:/var/openproject/assets
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_started

  # --------------------------------------------------------------------------
  # Web (Puma) — internal, only accessible by Caddy
  # --------------------------------------------------------------------------
  web:
    image: openproject/openproject:${TAG:-17-slim}
    restart: unless-stopped
    command: "./docker/prod/web"
    environment:
      OPENPROJECT_HTTPS: "${OPENPROJECT_HTTPS:-true}"
      OPENPROJECT_HOST__NAME: "${OPENPROJECT_HOST__NAME:-localhost}"
      OPENPROJECT_ADDITIONAL__HOST__NAMES: "${OPENPROJECT_ADDITIONAL__HOST__NAMES:-web}"
      OPENPROJECT_HSTS: "${OPENPROJECT_HSTS:-false}"
      OPENPROJECT_RAILS__CACHE__STORE: "memcache"
      OPENPROJECT_CACHE__MEMCACHE__SERVER: "cache:11211"
      OPENPROJECT_RAILS__RELATIVE__URL__ROOT: "${OPENPROJECT_RAILS__RELATIVE__URL__ROOT:-}"
      OPENPROJECT_COLLABORATIVE__EDITING__HOCUSPOCUS__URL: "${COLLABORATIVE_SERVER_URL}"
      OPENPROJECT_COLLABORATIVE__EDITING__HOCUSPOCUS__SECRET: "${COLLABORATIVE_SERVER_SECRET:-OVERRIDE_ME_PLEASE}"
      DATABASE_URL: "postgres://postgres:${POSTGRES_PASSWORD:-CHANGE_ME_IMMEDIATELY}@db/openproject?pool=20&encoding=unicode&reconnect=true"
      RAILS_MIN_THREADS: ${RAILS_MIN_THREADS:-2}
      RAILS_MAX_THREADS: ${RAILS_MAX_THREADS:-4}
      IMAP_ENABLED: "${IMAP_ENABLED:-false}"
      SECRET_KEY_BASE: "${SECRET_KEY_BASE:-GENERATE_ME_WITH_openssl_rand_hex_64}"
      MALLOC_ARENA_MAX: "2"
      RUBY_GC_HEAP_GROWTH_FACTOR: "1.1"
    volumes:
      - opdata:/var/openproject/assets
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_started
      seeder:
        condition: service_completed_successfully
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080${OPENPROJECT_RAILS__RELATIVE__URL__ROOT:-}/health_checks/default"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 120s

  # --------------------------------------------------------------------------
  # Worker
  # --------------------------------------------------------------------------
  worker:
    image: openproject/openproject:${TAG:-17-slim}
    restart: unless-stopped
    command: "./docker/prod/worker"
    environment:
      OPENPROJECT_HTTPS: "${OPENPROJECT_HTTPS:-true}"
      OPENPROJECT_HOST__NAME: "${OPENPROJECT_HOST__NAME:-localhost}"
      OPENPROJECT_HSTS: "${OPENPROJECT_HSTS:-false}"
      OPENPROJECT_RAILS__CACHE__STORE: "memcache"
      OPENPROJECT_CACHE__MEMCACHE__SERVER: "cache:11211"
      OPENPROJECT_RAILS__RELATIVE__URL__ROOT: "${OPENPROJECT_RAILS__RELATIVE__URL__ROOT:-}"
      OPENPROJECT_COLLABORATIVE__EDITING__HOCUSPOCUS__URL: "${COLLABORATIVE_SERVER_URL}"
      OPENPROJECT_COLLABORATIVE__EDITING__HOCUSPOCUS__SECRET: "${COLLABORATIVE_SERVER_SECRET:-OVERRIDE_ME_PLEASE}"
      DATABASE_URL: "postgres://postgres:${POSTGRES_PASSWORD:-CHANGE_ME_IMMEDIATELY}@db/openproject?pool=20&encoding=unicode&reconnect=true"
      RAILS_MIN_THREADS: ${RAILS_MIN_THREADS:-2}
      RAILS_MAX_THREADS: ${RAILS_MAX_THREADS:-4}
      IMAP_ENABLED: "${IMAP_ENABLED:-false}"
      SECRET_KEY_BASE: "${SECRET_KEY_BASE:-GENERATE_ME_WITH_openssl_rand_hex_64}"
      MALLOC_ARENA_MAX: "2"
      RUBY_GC_HEAP_GROWTH_FACTOR: "1.1"
    volumes:
      - opdata:/var/openproject/assets
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_started
      seeder:
        condition: service_completed_successfully

  # --------------------------------------------------------------------------
  # Cron
  # --------------------------------------------------------------------------
  cron:
    image: openproject/openproject:${TAG:-17-slim}
    restart: unless-stopped
    command: "./docker/prod/cron"
    environment:
      OPENPROJECT_HTTPS: "${OPENPROJECT_HTTPS:-true}"
      OPENPROJECT_HOST__NAME: "${OPENPROJECT_HOST__NAME:-localhost}"
      OPENPROJECT_HSTS: "${OPENPROJECT_HSTS:-false}"
      OPENPROJECT_RAILS__CACHE__STORE: "memcache"
      OPENPROJECT_CACHE__MEMCACHE__SERVER: "cache:11211"
      OPENPROJECT_RAILS__RELATIVE__URL__ROOT: "${OPENPROJECT_RAILS__RELATIVE__URL__ROOT:-}"
      DATABASE_URL: "postgres://postgres:${POSTGRES_PASSWORD:-CHANGE_ME_IMMEDIATELY}@db/openproject?pool=20&encoding=unicode&reconnect=true"
      RAILS_MIN_THREADS: ${RAILS_MIN_THREADS:-2}
      RAILS_MAX_THREADS: ${RAILS_MAX_THREADS:-4}
      IMAP_ENABLED: "${IMAP_ENABLED:-false}"
      SECRET_KEY_BASE: "${SECRET_KEY_BASE:-GENERATE_ME_WITH_openssl_rand_hex_64}"
      MALLOC_ARENA_MAX: "2"
    volumes:
      - opdata:/var/openproject/assets
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_started
      seeder:
        condition: service_completed_successfully

  # --------------------------------------------------------------------------
  # Hocuspocus — internal, only reachable via Caddy /ws
  # --------------------------------------------------------------------------
  hocuspocus:
    image: openproject/hocuspocus:${HOCUSPOCUS_TAG:-latest}
    restart: unless-stopped
    environment:
      SECRET: ${COLLABORATIVE_SERVER_SECRET:-OVERRIDE_ME_PLEASE}
      OPENPROJECT_URL: "http://web:8080"
      OPENPROJECT_HTTPS: "${OPENPROJECT_HTTPS:-true}"
    depends_on:
      web:
        condition: service_healthy

networks:
  dokploy-network:
    external: true
```

# Deployment Instructions (Dokploy / Coolify)

## 1. Create project

* Create a new Docker Compose application
* Paste this compose file

## 2. Domain configuration

Assign domain:

```
openproject.example.com → proxy service (port 80)
```

## 3. Required environment variables

Set in Dokploy/Coolify UI:

```
OPENPROJECT_HOST__NAME=openproject.example.com
OPENPROJECT_HTTPS=true
COLLABORATIVE_SERVER_URL=wss://openproject.example.com/ws
COLLABORATIVE_SERVER_SECRET=<secure-secret>
SECRET_KEY_BASE=<openssl rand -hex 64>
POSTGRES_PASSWORD=<strong-password>
```

## 4. Start order (automatic via depends_on)

* db
* cache
* seeder
* web
* worker
* cron
* hocuspocus
* proxy

## 5. Verification checklist

* OpenProject loads without redirects loops
* Login persists correctly
* `/ws` WebSocket connects successfully
* Collaboration editor works in real time

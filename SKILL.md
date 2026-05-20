---
name: coolify-deploy
description: Use when deploying static Astro sites to Coolify via GitHub Actions and GHCR, creating new client sites from a template repo using branch-per-client strategy, or setting up CI/CD pipelines that build Docker images and trigger Coolify redeploys. Triggers on mentions of "deploy to coolify", "create client site", "coolify deployment", "GHCR deploy", "deploy static site", or "configurar deploy no coolify".
---

# Coolify Deploy

## Overview

Pipeline: **Git push → GitHub Actions (build Astro → Docker build & push to GHCR) → Coolify API (redeploy) → Nginx container**.

One GitHub repo, one branch per client. Each branch hardcodes its own Coolify app UUID and domain in `.github/workflows/ci-cd.yml`. Shared secret (`COOLIFY_TOKEN`) lives in the repo's PROD environment.

## Required Inputs

Before creating a client site, collect or confirm:

| Input | Example | Source |
|-------|---------|--------|
| Client slug | `cliente-x` | User provides |
| Company data | nome, telefone, whatsapp, email, endereço | User provides |
| Domain | `cliente-x.medeiroz.com` | Derived from slug |
| Coolify project UUID | `askn98i99xkx7n4cxid7ur1r` | User configures once |
| Coolify server UUID | (depends on infra) | User configures once |
| GitHub repo | `owner/repo-name` | From current repo |

## Creating a Client Site

### 1. Create branch

```bash
git checkout -b clients/{cliente}
```

### 2. Configure the site

Update `astro.config.mjs` site URL to `https://{cliente}.medeiroz.com`.

### 3. Create Coolify application via API

Coolify resource type: **Docker Image** (prebuilt image from registry, pulled by Coolify — no build pack). The image is built by GitHub Actions and pushed to GHCR.

```bash
curl -s -X POST "$COOLIFY_API_URL/applications/dockerimage" \
  -H "Authorization: Bearer $COOLIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "project_uuid": "<PROJECT_UUID>",
    "server_uuid": "<SERVER_UUID>",
    "environment_name": "production",
    "name": "<cliente>",
    "docker_registry_image_name": "ghcr.io/<owner>/<repo>",
    "docker_registry_image_tag": "clients-<cliente>",
    "ports_exposes": "80",
    "domains": "<cliente>.medeiroz.com",
    "health_check_enabled": true,
    "health_check_path": "/",
    "instant_deploy": false
  }'
```

Capture the returned `uuid` — this is the `COOLIFY_APP_UUID` for the branch.

### 4. Update CI/CD workflow

In `.github/workflows/ci-cd.yml`, update these env vars:

```yaml
env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}
  HEALTHCHECK_URL: https://{cliente}.medeiroz.com/
  COOLIFY_API_URL: https://coolify.medeiroz.com/api/v1
  COOLIFY_APP_UUID: <uuid-from-step-3>
```

Also add the branch to workflow triggers:

```yaml
on:
  push:
    branches: [ clients/{cliente} ]
```

### 5. Push and deploy

```bash
git add -A && git commit -m "feat: cliente {cliente}" && git push -u origin clients/{cliente}
```

CI runs: code_quality → build → build_image → deploy → healthcheck. Monitor at `https://github.com/<owner>/<repo>/actions`.

## Deploy Templates (references/)

Copy these files as-is into the site repo root. They require zero changes per client — all customization happens in `.github/workflows/ci-cd.yml`.

### `references/Dockerfile`
Nginx Alpine image. Copies `dist/` and `nginx.conf` into the container, exposes port 80.

### `references/nginx.conf`
Nginx config with: gzip_static (serves pre-compressed `.gz` files), gzip fallback, security headers (`X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`), 1-year cache for hashed assets, custom 404 via `404.html`.

### `references/.dockerignore`
Excludes `node_modules`, `.git`, `.env`, `.astro`, IDE/config files from Docker build context.

### `references/.github/astro/action.yml`
Composite GitHub Action that installs deps (`npm ci`), restores Astro cache, runs `npm run build`, and saves cache. Used by the `build` job in CI.

### `references/.github/workflows/ci-cd.yml`
Full CI/CD pipeline: `code_quality` → `build` → `build_image` → `deploy`. Contains placeholders `{cliente}` and `<uuid-from-coolify>` — replace with client values per step 4 above.

## Coolify API Reference

Base URL: `https://coolify.medeiroz.com/api/v1`

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/applications/dockerimage` | POST | Create Docker Image resource |
| `/applications/{uuid}` | PATCH | Update resource settings |
| `/applications/{uuid}/deploy` | POST | Trigger redeploy |
| `/projects/{uuid}` | GET | Get project details |

**Docker Image fields**: `docker_registry_image_name` + `docker_registry_image_tag` identify the GHCR image. No `build_pack` — Coolify pulls the prebuilt image directly. All fields use `snake_case`.

If using the Coolify CLI: `coolify app create dockerimage --project-uuid <uuid> --server-uuid <uuid> --docker-registry-image-name ghcr.io/<owner>/<repo> --docker-registry-image-tag clients-<cliente> --ports-exposes 80`

Authentication: `Authorization: Bearer $COOLIFY_TOKEN` header.

## GitHub Actions Secrets (PROD environment)

Shared across all client branches, configured once in repo Settings → Environments → PROD:

| Secret | Purpose |
|--------|---------|
| `COOLIFY_TOKEN` | Coolify API token |

## Common Mistakes

- **Wrong resource type**: Resource must be Docker Image (prebuilt), not git-based application. Endpoint is `/applications/dockerimage` with `docker_registry_image_name` + `docker_registry_image_tag`, not `build_pack`. The image is built by GitHub Actions, Coolify only pulls it.
- **Image tag mismatch**: Coolify app must reference the exact GHCR tag produced by CI. Default tag pattern for client branches: `clients-{slug}`.
- **Missing branch trigger**: Each branch's workflow must list its own branch in `on.push.branches`.
- **GitHub vars vs secrets**: `COOLIFY_APP_UUID` and `HEALTHCHECK_URL` are vars (not secrets) — visible in logs, safe to hardcode.

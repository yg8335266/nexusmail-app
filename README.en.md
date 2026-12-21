# NexusMail (Slim Web / Docker Edition)

> Forked from [Aho1ic/nexusmail-app](https://github.com/Aho1ic/nexusmail-app) (base commit `ef2c372`). Stripped down to a **self-hosted Web / Docker server only**, removing native Apple app source code and unrelated documentation.

<p>
  <a href="https://github.com/yg8335266/nexusmail-app/pkgs/container/nexusmail-app"><img src="https://img.shields.io/badge/Docker-amd64%20%7C%20arm64-2496ED?logo=docker&logoColor=white" alt="Docker amd64 | arm64"></a>
  <a href="LICENSE.md"><img src="https://img.shields.io/badge/License-FSL--1.1--ALv2-6A5CF5" alt="FSL-1.1-ALv2"></a>
</p>

[简体中文](README.md) · **English**

## Changes from Upstream

### Improvements
- **Edit connected accounts**: Added `PATCH /api/v1/accounts/:id` and an inline edit form under *Settings → Accounts* to update `display_name` and optionally rotate the authorization code / password (leaving it blank keeps the existing secret; rotating restarts the account's sync loop automatically).
- **PWA & iOS 16+ fixes**:
  - Added `web/public/manifest.webmanifest` and served `.webmanifest` with `application/manifest+json; charset=utf-8`.
  - Added an opaque white-background `web/public/apple-touch-icon.png` (192×192, no alpha channel) to eliminate black borders on iOS home screen icons.
  - Added `viewport-fit=cover`, `100dvh` viewport sizing, safe-area insets, smoother modal scrolling, and `16px` mobile inputs to prevent iOS focus auto-zoom.
  - Replaced the 3D `preserve-3d` workspace flip with a lightweight crossfade below `1024px` to avoid iOS 16.1 layout viewport expansion when entering the gateway view (desktop keeps the 3D flip).

### Removed (Unrelated to Web / Docker)
- `apple/`, `audit/`, `mobilebridge/`, `scripts/` (native Apple packages, audit excerpts, and `gomobile` build scripts)
- `api/` (upstream multi-client OpenAPI specs)
- `docs/specs/` (design drafts)
- The `swift` job in `.github/workflows/ci.yml`

## Features

Single Go binary with an embedded React frontend and SQLite FTS5 database:

- **Unified inbox**: QQ, 163 / 126, Gmail, Outlook / Hotmail, iCloud, Yahoo, AOL with labels, colors, sender stacking, search, drafts, and SMTP send queue.
- **Encrypted credentials**: Account secrets, OAuth tokens, and OAuth client secrets are encrypted with `NEXUSMAIL_MASTER_KEY`.
- **Privacy by default**: Remote images and tracking pixels are blocked until explicitly allowed.
- **TempMail Gateway (optional)**: Built-in temporary mailbox and domain pool with Cloudflare Email Worker (HMAC-signed) or LMTP ingress.
- **One-click translate (optional)**: Connects to any HTTP endpoint implementing `POST {"text","target_lang"} → {"text"}` via `NEXUSMAIL_TRANSLATE_URL`.

## Quick Start (Docker)

### Pre-built Image (Recommended)

Images for `linux/amd64` and `linux/arm64` are built by [GitHub Actions](.github/workflows/release-image.yml):

```sh
git clone https://github.com/yg8335266/nexusmail-app.git && cd nexusmail-app
cp .env.example .env
```

Set in `.env` (`chmod 600 .env` recommended):
- `NEXUSMAIL_IMAGE=ghcr.io/yg8335266/nexusmail-app:latest`
- `NEXUSMAIL_API_KEY`: at least 32 random chars (e.g. `openssl rand -hex 24`)
- `NEXUSMAIL_MASTER_KEY`: `openssl rand -base64 32` (**do not change after adding accounts**)
- `NEXUSMAIL_PUBLIC_URL`: public HTTPS URL (e.g. `https://mail.example.com`)
- `NEXUSMAIL_TRUSTED_PROXIES`: reverse proxy address(es), e.g. `127.0.0.1,::1` when behind local Caddy/Nginx

Start:

```sh
docker compose pull && docker compose up -d --no-build
```

The container binds to `127.0.0.1:13737` by default; put an HTTPS reverse proxy in front for public access.

### Build from Source

```sh
docker compose up -d --build
```

## Configuration Notes

- **Mailbox auth / OAuth**: QQ, 163, 126, iCloud, Yahoo, and AOL use app passwords / client authorization codes. Gmail and Outlook require your own OAuth client (configurable in *Settings → OAuth*). See [docs/provider-authorization.md](docs/provider-authorization.md).
- **TempMail ingress (Cloudflare Email Worker)**: Set `NEXUSMAIL_INBOUND_SECRET` (≥ 32 chars) in `.env`, deploy [deploy/cloudflare/email-worker.js](deploy/cloudflare/email-worker.js) with `NEXUSMAIL_URL` and `NEXUSMAIL_INBOUND_SECRET`, and route your domain's Email Routing catch-all to that Worker. See [deploy/cloudflare/README.md](deploy/cloudflare/README.md).
- **Backups**: All state lives in the `/data` Docker volume (`mail.db` and `blobs/`). Back it up together with `.env`.

## Development & Tests

```sh
go test -tags sqlite_fts5 ./...     # Go backend tests (Go 1.26, CGO required)
cd web && npm ci && npm test        # Frontend tests (Node 22–24)
cd web && npm run build             # Frontend build
```

## Attribution & License

- Upstream: [Aho1ic/nexusmail-app](https://github.com/Aho1ic/nexusmail-app)
- License: [FSL-1.1-ALv2](LICENSE.md) (Functional Source License). Retains upstream copyright and license terms: permitted for reading, modification, and self-hosting; competing commercial products/services are prohibited. Each version converts to Apache-2.0 two years after release. The "NexusMail" name and logo are excluded from the license grant.

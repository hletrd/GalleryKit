<p align="center">
  <img src=".github/assets/logo.svg" alt="GalleryKit" width="120" height="120">
</p>

<h1 align="center">GalleryKit</h1>

<p align="center">
  A self-hosted gallery for publishing finished photography with color-managed delivery, private originals, and operator-controlled search
</p>

<p align="center">
  <a href="https://github.com/hletrd/gallerykit"><img src="https://img.shields.io/badge/Next.js-16-black?logo=next.js" alt="Next.js 16"></a>
  <a href="https://github.com/hletrd/gallerykit"><img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white" alt="React 19"></a>
  <a href="https://github.com/hletrd/gallerykit"><img src="https://img.shields.io/badge/TypeScript-6-3178C6?logo=typescript&logoColor=white" alt="TypeScript 6"></a>
  <a href="https://github.com/hletrd/gallerykit"><img src="https://img.shields.io/badge/Sharp-Image_Processing-99CC00?logo=sharp&logoColor=white" alt="Sharp"></a>
  <a href="https://github.com/hletrd/gallerykit"><img src="https://img.shields.io/badge/MySQL-8.0+-4479A1?logo=mysql&logoColor=white" alt="MySQL 8.0+"></a>
  <a href="https://github.com/hletrd/gallerykit"><img src="https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white" alt="Docker"></a>
  <a href="https://github.com/hletrd/gallerykit/blob/master/LICENSE"><img src="https://img.shields.io/badge/License-Apache_2.0-blue" alt="Apache 2.0"></a>
</p>

<p align="center">
  <a href="https://gallery.atik.kr">Example deployment</a> &middot;
  <a href="#slowstart-for-humans">Getting started</a> &middot;
  <a href="#docker-deployment">Docker</a>
</p>

---

GalleryKit is built for photographers and trusted owner/operator teams who want to publish edited work without handing originals or AI features to a hosted SaaS. The app keeps original uploads private, serves processed public derivatives, preserves photographer-facing color decisions within browser and codec limits, and leaves heavy operator features such as production semantic search behind explicit setup steps. Local view analytics are first-party and self-hosted by default; Google Analytics is optional and disabled unless you configure `google_analytics_id`.

The linked example deployment is a live GalleryKit site and may include deployment-specific content, branding, settings, and model/search state. Fresh-install defaults are documented below.

**For:** finished-photo publishing, private original storage, self-hosted sharing, browser-managed color-faithful delivery, and operator-controlled search.  
**Not for:** editing, culling, scoring, proofing, payment, or hosted SaaS workflows.

## Quickstart with agents

```sh
claude "Set up https://github.com/hletrd/gallerykit by following its docs/agent-quickstart.md"
```

Codex and other coding agents take the same text.

## Slowstart for humans

You need git, Node.js 24 or newer, npm, OpenSSL and a running MySQL 8.0 or newer. Create the database and its user (on Ubuntu and Debian with `sudo mysql` instead of `mysql -uroot -p`):

```bash
mysql -uroot -p <<'SQL'
CREATE DATABASE gallerykit CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'gallerykit'@'localhost' IDENTIFIED BY 'change-this-password';
GRANT ALL PRIVILEGES ON gallerykit.* TO 'gallerykit'@'localhost';
SQL
mysql -ugallerykit -p gallerykit -e "SELECT 1"
```

Don't skip the last line: without this login the app stops with a `caching_sha2_password` error. Repeat it after each restart of MySQL.

Then get the app and its two config files:

```bash
git clone https://github.com/hletrd/gallerykit.git
cd gallerykit
npm install
cp apps/web/.env.local.example apps/web/.env.local
chmod 600 apps/web/.env.local
cp apps/web/src/site-config.example.json apps/web/src/site-config.json
```

In `apps/web/.env.local` set three values: `DB_PASSWORD` (the one from above), `ADMIN_PASSWORD` (at least 16 characters) and `SESSION_SECRET` (the output of `openssl rand -hex 32`). Then create the tables and start the app:

```bash
npm run init --workspace=apps/web
npm run dev
```

Open [localhost:3000/en/admin](http://localhost:3000/en/admin) and log in. Look through Settings before the first upload, above all GPS stripping and output sizes. Then create a category and upload a photo; it appears on the public homepage.

## Product shape

- Visitors see public galleries, photo pages in English and Korean, a map and a timeline, shared albums and, if the operator has set it up, semantic search.
- Admins upload finished photos, edit their metadata, manage categories, tags and share links, check color and GPS handling, and run backups and restores.
- Operators deploy with Docker, look after storage and MySQL, load the CLIP weights if they want semantic search, run the embedding and color backfills, and keep the secrets in env files outside git.

## Features

- **Masonry Grid Layout** -- responsive, column-balanced photo grid with infinite scroll
- **Multi-Format Optimization** -- wide-gamut-aware AVIF/WebP/JPEG conversion via Sharp, with 10-bit AVIF when the deployed libheif stack supports it and explicit 8-bit fallback when it does not
- **Photographer-oriented color pipeline** -- ICC profile honored within browser/codec delivery limits, NCLX `colr` ISOBMFF detection, ICC chromaticity-based gamut detection (Eizo / BenQ / X-Rite custom monitor profiles), Display P3 / DCI-P3 / Adobe RGB / ProPhoto / Rec.2020 sources mapped to Display P3 with 4:4:4 chroma JPEG, DCI-P3 white-point Bradford-adapted to D65. Apple HDR gain map detection (admin audit only). PQ / HLG ingest gated behind admin opt-in; public HDR delivery is not shipped yet. See `CLAUDE.md` "Color & HDR Pipeline" for the full decision matrix
- **Categories & Sharing** -- organize photos into categories with slug aliases and publish per-photo or group share links with Base56 short keys
- **EXIF Extraction** -- camera model, lens, ISO, aperture, shutter speed, focal length, GPS, ICC name, source bit depth, color pipeline decision (admin). Review GPS stripping before the first upload; once any photo exists, the setting is locked because changing it later would not rewrite already stored originals.
- **Tagging & Search** -- keyword metadata search across titles, descriptions, cameras, and tags
- **Semantic Search (AI, self-hosted, operator-runbook)** -- natural-language photo search in **English & Korean** plus **"similar photos"** (image→image), powered by an in-process multilingual CLIP encoder (jina-clip-v2, int8 ONNX on CPU, no API cost per query). **Disabled by default; production mode is not enabled from the Settings UI** and requires operator setup (one-time public model-weight download into the host bind mount + backfill + env opt-in). Runtime photo/query inference stays local and offline after weights are seeded. Results are served from a bounded newest-first embedding scan, not a vector index. Repeated backfill runs can finish a missing-embedding backlog but do not rotate the request-time scan to older rows; broader old-photo recall requires raising the bounded scan limit within its hard cap or adding a vector index. A production deployment may enable it after the runbook checks; fresh installs do not.
- **Progressive Web App** -- installable PWA with same-origin visited image caching and an offline HTML fallback; it is not a full offline gallery sync
- **Admin Dashboard** -- drag-and-drop uploads, batch metadata editing, PAT-authenticated upload API for external clients (no Lightroom Classic plugin is bundled), multiple root-admin accounts for trusted co-admins (Argon2; no role separation yet); color tunables for chroma subsampling, AVIF effort, force-sRGB derivatives, HDR ingest opt-in
- **Internationalization** -- English and Korean (next-intl), incl. localized color metadata
- **Docker Support** -- standalone output with documented Linux host-network + reverse-proxy deployment

GalleryKit is not a photo editor, culler, or scoring tool. Photos are expected to arrive after editing; admin batch operations change metadata only.

## Configuration

File-backed site configuration lives in `apps/web/src/site-config.json` for static links, fallback metadata, and analytics. JSON imports are build-time inlined by Next.js, so changing `home_link`, `footer_text`, `url`, or `google_analytics_id` requires a rebuild/deploy. Do not reuse a copied worktree's `site-config.json` without checking it first: its URL, title, analytics ID, and footer values become production metadata at build time. SEO/branding fields that admins can edit in the dashboard (`title`, `description`, `nav_title`, `author`, OpenGraph locale fallback, and OG image URL) are stored in the database and override file defaults at runtime.

```json
{
    "title": "Site Title",
    "description": "Site Description",
    "url": "https://your-site.com",
    "locale": "en_US",
    "author": "Author Name",
    "copyright": "© 2026 Author Name",
    "nav_title": "Navigation Title",
    "home_link": "/",
    "footer_text": "Footer Text",
    "google_analytics_id": ""
}
```

Leave `google_analytics_id` empty to keep analytics fully first-party/self-hosted. Set it to a valid GA measurement id only when you intentionally enable Google Analytics.

## Directory Structure

```
gallerykit/
├── apps/web/                 # Next.js application
│   ├── src/
│   │   ├── app/              # App Router (pages, API routes, server actions)
│   │   ├── components/       # React components
│   │   ├── db/               # Drizzle ORM schema & connection
│   │   ├── lib/              # Utilities (image processing, data layer)
│   │   └── i18n/             # Internationalization config
│   ├── messages/             # Translation files (en.json, ko.json)
│   ├── data/                 # Private originals, DB backups, CLIP model weights (persistent)
│   ├── public/uploads/       # Processed public image derivatives (persistent)
│   ├── public/resources/     # Runtime topic cover resources (persistent)
│   ├── scripts/              # DB init, migration, seed scripts
│   ├── Dockerfile            # Multi-stage production build
│   └── docker-compose.yml    # Docker deployment config
└── package.json              # Monorepo root (npm workspaces)
```

## Environment

Do this before `npm run init --workspace=apps/web`; the init script needs DB credentials plus `ADMIN_PASSWORD`. `SESSION_SECRET` is required for production runtime session signing, but it is not an init-time requirement. Keep `apps/web/.env.local` private (`chmod 600`) because the deploy script refuses group/world-readable runtime secret files. Edit it with your MySQL credentials, strong admin bootstrap secret, runtime session secret, and public URLs:

```env
DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=gallerykit
DB_PASSWORD=<change-me>
DB_NAME=gallerykit
ADMIN_PASSWORD=<strong-16+-char-secret-or-argon2-hash>
SESSION_SECRET=<openssl rand -hex 32>
BASE_URL=http://localhost:3000
# Optional: serve uploaded assets from a CDN or reverse proxy prefix
# IMAGE_BASE_URL=https://cdn.example.com
# DB_SSL_CA=/etc/mysql/ca.pem  # Required for verified runtime, Drizzle Kit, and backup/restore CLI TLS to non-local DB hosts.
# DB_SSL=false  # Disable TLS only behind a trusted private link.
# QUEUE_CONCURRENCY=1
# UPLOAD_MAX_TOTAL_BYTES=2147483648
# UPLOAD_MAX_FILES_PER_WINDOW=100
# NEXT_UPLOAD_BODY_MAX_BYTES=278921216
# TRUST_PROXY=true
# TRUSTED_PROXY_HOPS=1
```

Generate new values for `SESSION_SECRET` and `ADMIN_PASSWORD` for every
deployment. Any value you find in this repository or its git history is public
and must be replaced.

Production builds require a real absolute public URL: set `BASE_URL` or replace `site-config.json.url` with a non-placeholder origin before `next build` / Docker build. The example values (`https://example.com`, localhost) are development placeholders and are rejected by the production build guard.
If you set `BASE_URL`, `IMAGE_BASE_URL`, `UPLOAD_MAX_TOTAL_BYTES`, or `NEXT_UPLOAD_BODY_MAX_BYTES`, do it **before** running `next build` / `docker compose ... --build` so Next.js can validate public origins, allow remote image hosts, bake the same upload cap into the build, and bake the Server Action request body cap through Next config. The shipped compose file forwards those values as Docker build args when they are present in the shell/Compose environment; export them before `docker compose ... --build` if you rely on non-default build-time values. Use `https://` for production asset origins; plaintext `http://` is only acceptable for local development. `IMAGE_BASE_URL` must be an absolute URL without credentials, query strings, or hashes. When `IMAGE_BASE_URL` points at a different origin, derivative images are network-served by that origin; the service worker's visited-image cache applies only to same-origin `/uploads/...` responses unless you proxy CDN assets back through the app origin.
`DB_SSL` defaults to TLS for non-localhost database hosts and plaintext for loopback/private local development. Runtime DB connections and backup/restore CLI calls fail closed for non-local DB hosts unless `DB_SSL_CA` points at the CA used to verify the server certificate; set `DB_SSL=false` only when the database connection is protected by a trusted private network. `QUEUE_CONCURRENCY` controls the in-process `PQueue` image conversion workers (default `1`); raise it only after confirming CPU and memory headroom alongside `SHARP_CONCURRENCY`.
If you raise `UPLOAD_MAX_TOTAL_BYTES`, make sure your reverse proxy, temp storage, and container memory can safely handle that batch size. The shipped nginx config caps general requests at **2 MiB**, login at **64 KiB**, admin DB restore at **250 MiB**, admin dashboard uploads at **216 MiB**, and `/api/admin/lr/upload` at **216 MiB** so external PAT upload clients are not caught by the generic `/api/admin/` 2 MiB cap. The app separately enforces **200 MiB per file**, **2 GiB per upload window** by default, and **100 files per window**; keep those layers aligned if you customize either side.
The shipped `apps/web/docker-compose.yml` already forces `TRUST_PROXY=true` and binds the standalone server to `127.0.0.1` when you use the documented host-network + nginx deployment. The nginx config in the repository is an internal HTTP hop behind a TLS-terminating edge; do not expose its port 80 listener directly as the public cleartext edge. It is intended as a single web-instance/single-writer deployment; restore maintenance, upload quotas, and image queue state are process-local. Keep those protections if you adapt the compose file, and do not scale the web service horizontally without moving those coordination states into shared storage.

**`TRUST_PROXY=true` is required for rate limiting to work correctly behind a reverse proxy** (nginx, Caddy, Cloudflare, load balancers, etc.). The server reads `X-Forwarded-For` / `X-Real-IP` only when this flag is set; without it, `getClientIp()` returns `"unknown"` and every request collapses into a single shared rate-limit bucket, which both (a) lets abusive clients exhaust the login / search / share budgets shared with legitimate users, and (b) lets spoofed `X-Forwarded-For` headers be ignored (since they are never trusted at all). The nginx template in the repository overwrites incoming `X-Forwarded-For` with `$remote_addr`, so keep `TRUSTED_PROXY_HOPS=1` for the shipped nginx-app topology. If another trusted edge sits in front of nginx and you need the outer client IP, configure nginx `real_ip` for that trusted edge before forwarding headers to the app. The same trusted-proxy setting also affects same-origin validation for mutating admin actions, login cookie security, and DB backup downloads, so the proxy must overwrite `Host`, `X-Forwarded-Host`, and `X-Forwarded-Proto` with values from the trusted edge hop. Admin same-origin checks intentionally fail closed when both `Origin` and `Referer` are absent. Only enable proxy trust when the incoming headers are actually set by a trusted proxy hop.
For bootstrap auth, prefer a generated secret or a precomputed Argon2 hash; do not deploy with placeholder passwords such as `password`.

Database backups are SQL dumps stored under `data/backups/`. They are authenticated and non-public, but they are plaintext at rest; put the host directory on encrypted storage or move downloaded dumps into your own encrypted backup system. These dumps cover database rows only; back up private originals, public derivatives, and resource files from the host filesystem for a complete rollback.

## Production build

```bash
npm run build
```

## Remote deploy helper

To let local automation deploy without re-entering SSH details each run, keep the target SSH config in a gitignored root `.env.deploy` file:

```bash
cp .env.deploy.example .env.deploy
chmod 600 .env.deploy
$EDITOR .env.deploy
npm run deploy
```

`npm run deploy` reads `.env.deploy` when present, otherwise it falls back to `$HOME/.gallerykit-secrets/gallery-deploy.env`; set `DEPLOY_ENV_FILE` to point somewhere else. It derives the SSH deploy command from `DEPLOY_HOST`, `DEPLOY_USER`, `DEPLOY_KEY`, and `DEPLOY_PATH`. Use `DEPLOY_REMOTE_SCRIPT` if you only need to change the remote entrypoint while keeping the derived SSH wrapper. Keep `DEPLOY_CMD` only as an escape hatch when you need a fully custom command.

The helper accepts a private env file owned by the executing user or by the
checkout owner. That checkout-owner trust is inherent: anyone who can replace
the checkout-owned helper script can already control what the caller executes.
Do not copy this exception into a root-owned immutable installed helper; such a
helper must use an explicitly configured trusted principal instead.

## Docker Deployment

1. Configure `apps/web/.env.local`
2. Ensure you are on a Linux host that supports `network_mode: host`, or adapt `apps/web/docker-compose.yml` for your container network.
3. Provide a real `apps/web/src/site-config.json` before building the image; production and deploy builds stop when that file is missing. The compose bind mount is not a live runtime configuration channel for statically imported JSON fields; rebuild/redeploy after changing it.
4. Run:

```bash
docker compose --env-file apps/web/.env.local -f apps/web/docker-compose.yml up -d --build
```

The application listens on port 3000 on localhost; publish it through your reverse proxy rather than exposing the host-network process directly. New original uploads are kept in the private data volume, processed JPEG/WebP/AVIF derivatives remain under `public/uploads/`, and runtime topic cover resources remain under `public/resources/`.

`npm run deploy` (which runs `apps/web/deploy.sh` on the host) **auto-prunes stale Docker images, build cache, and dangling volumes after every deploy**, so a disk-constrained host stays clean without manual cleanup. The prune runs after the stack is back up, and bind-mounted data (`./data`, `./public/uploads`, `./public/resources`) plus the live container/image are never touched.

Originals must not be in `public/uploads/original/`. In production the app does not start while that directory contains files.
The container liveness probe uses `/api/live`. `/api/health` is liveness-only by default; set `HEALTH_CHECK_DB=true` only on private monitoring paths that intentionally need a DB readiness probe.

The shipped `apps/web/nginx/default.conf` proxies `/uploads/{jpeg,webp,avif}` back to Next by default, which matches the host-side nginx + app-container deployment. If you intentionally serve `/uploads/*` statically from a custom host nginx, point it at the host bind mount (`apps/web/public/uploads`) and preserve the private-originals 404 rule; do not copy container-internal paths into host nginx configs unchanged.

## Upload API

GalleryKit exposes a PAT-authenticated upload route for external publish clients. It is an API contract, not a bundled Lightroom Classic plugin.

- Endpoint: `POST /api/admin/lr/upload`
- Auth header: `X-GalleryKit-Token: gk_...`
- Required token scope: `lr:upload`
- Body: `multipart/form-data`
- File field: `file`
- Metadata fields: `topic` plus optional `title` and `description`. Camera/lens/date/exposure values are extracted from the uploaded file metadata; submitted metadata override fields such as `tags`, `camera_model`, `lens_model`, `capture_date`, and exposure values are not currently consumed by this route.
- Limits: 200 MiB per file, 2 GiB per upload window, 100 files per window by default; the shipped nginx route cap is 216 MiB.
- Response: `{ "success": true, "id": 123 }` on success, or an error JSON response with the matching HTTP status. Generated filenames are not returned by this route.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 16 (App Router) |
| UI | React 19, Tailwind CSS, Radix UI, shadcn/ui |
| Database | MySQL 8.0+, Drizzle ORM |
| Auth | Argon2, HMAC-SHA256 sessions |
| Images | Sharp (parallel AVIF/WebP/JPEG pipeline) |
| Semantic search | jina-clip-v2 (int8 ONNX) via Transformers.js, in-process on the CPU |
| i18n | next-intl (en, ko) |
| Deploy | Docker (standalone output, self-pruning deploy) |

## License

Licensed under the [Apache License 2.0](LICENSE).

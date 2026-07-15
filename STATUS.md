# Deployment Status — One App from Two Repos

Last updated: 2026-07-15

## ✅ DONE (live on Komodo)

### Stacks (server "Local", all healthy)
| Stack | Container | Network | Host Port | Image |
|---|---|---|---|---|
| mws-gateway | mws-gateway | mws-unified | **4188** | nginx:1.27-alpine + inline config |
| mws-daily-checkin | daily-checkin-fe | internal + mws-unified | — | ghcr.io/mws-mad-labs/mws-daily-checkin-fe:staging |
| | daily-checkin-be | internal | — | ghcr.io/mws-mad-labs/mws-daily-checkin-be:staging |
| mws-mtss-system | mtss-system-fe | internal + mws-unified | — | ghcr.io/mws-mad-labs/mws-mtss-system-fe:staging |
| | mtss-system-be | internal | — | ghcr.io/mws-mad-labs/mws-mtss-system-be:staging |

Komodo stack IDs:
- gateway:        6a277c545c331e9e0a01168b
- daily-checkin:  6a277ceb5c331e9e0a011699
- mtss-system:    6a277cec5c331e9e0a01169b

### Acceptance criteria — all met
- [x] Manual compose (linked_repo is empty) — not pulled from a repo
- [x] Every service uses `image:` from GHCR (no `build:`)
- [x] `run_build = false` — Komodo never builds, only pulls and runs
- [x] Consistent tags: `:staging` (versioned `:staging-<run>` also available)
- [x] Per-stack webhook enabled and tested (deploy job returns success)
- [x] Multi-repo safe: each repo deploys its own stack — no race condition

### Routing (path-based, single origin, SSO via shared localStorage)
- `/`      → daily-checkin-fe
- `/api/*` → daily-checkin-fe → daily-checkin-be
- `/mtss/` → mtss-system-fe (FE built with base path /mtss/)
- `/mtss/api/*` → mtss-system-fe → mtss-system-be

Important: do not add a root-level `/api/` gateway location for MTSS. That
would intercept Daily Check-in API calls and break emotional check-in routes.
The gateway is manually deployed in Komodo, so keep the compose pasted there
aligned with `docker-compose.yml` and `docker-compose.production.yml`.

How single sign-on works: both products live on the same origin
(app-stg.mws.web.id), so the JWT stored in localStorage is shared between `/`
and `/mtss`. Log in once, you are recognised in both. Both backends also use
the same MongoDB and the same JWT_SECRET, so users and sessions are truly shared.

### Bugs found and fixed during the real deploy
- daily-checkin-be: added `@google/generative-ai` (was missing from
  package.json, so the backend crash-looped on startup).
- mtss-system: added the EmotionalCheckin models (they were required at module
  top level, which would crash the backend on boot).

## ⏳ WAITING ON OTHERS

### [DONE] GitHub Secrets — so a push auto-redeploys
Both repos now have these under Settings → Secrets → Actions:

mws-daily-checkin:
- KOMODO_WEBHOOK_URL    = https://komo.mws.web.id/listener/github/stack/6a277ceb5c331e9e0a011699/deploy
- KOMODO_WEBHOOK_SECRET = (set; rotate any time via Komodo stack webhook)

mws-mtss-system:
- KOMODO_WEBHOOK_URL    = https://komo.mws.web.id/listener/github/stack/6a277cec5c331e9e0a01169b/deploy
- KOMODO_WEBHOOK_SECRET = (set)

The full loop was tested: push → CI builds image → pushes to GHCR → calls the
Komodo webhook → Komodo redeploys the stack. Both deploy jobs return success.

### [HEAD UNIT] Phase 3 — Cutover
1. Point the host reverse proxy for `app-stg.mws.web.id` to gateway port `4188`
   (it currently points to the monolith on `4177`; the monolith keeps running,
   so this is zero-downtime).
2. In Google Cloud Console, add two OAuth redirect URIs:
   - https://app-stg.mws.web.id/auth/google/callback
   - https://app-stg.mws.web.id/mtss/auth/google/callback
3. Verify end-to-end (single login, check-in flow, MTSS flow).
4. Retire the `mws-app-staging` stack (the old monolith).

Note: an end-to-end HTTP test from outside is not possible yet — the server sits
behind Cloudflare (only Cloudflare IPs are allowed) and the domain still points
to the monolith. The full test happens after step 1 (the repoint). Everything at
the infrastructure level (container health, network topology, configs) is
already verified.

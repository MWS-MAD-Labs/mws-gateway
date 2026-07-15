# MWS Unified Gateway

The gateway is a small manual Komodo stack that runs only `nginx`. It is the
public entry point for the modular MWS app and routes one domain to two product
frontends:

| Environment | Public URL | Check-in route | MTSS route | Gateway network |
|---|---|---|---|---|
| Staging | `https://app-stg.mws.web.id` | `/` | `/mtss/` | `mws-unified` |
| Production | `https://app.millenniaws.sch.id` | `/` | `/mtss/` | `mws-unified-prod` |

## Why the stack only has nginx

The gateway does not build or run application code. Each product has its own
Komodo stack:

| Product stack | Branch | Image tag | Frontend container |
|---|---|---|---|
| `mws-daily-checkin` | `staging` | `staging` | `daily-checkin-fe` |
| `mws-mtss-system` | `staging` | `staging` | `mtss-system-fe` |
| `mws-daily-checkin-production` | `main` | `production` | `daily-checkin-fe-prod` |
| `mws-mtss-system-production` | `main` | `production` | `mtss-system-fe-prod` |

The gateway only decides which frontend receives the request. Each product
frontend is also nginx and proxies its own API/auth/socket traffic to its own
backend.

## Request flow

```text
Browser
  -> Cloudflare / host reverse proxy
  -> mws-gateway nginx
       /mtss/* -> MTSS frontend nginx
       /*      -> Daily Check-in frontend nginx
  -> product backend when the frontend nginx sees /api, /auth, or /socket.io
```

Concrete examples:

| Browser URL | Gateway sends to | Product frontend then |
|---|---|---|
| `/` | Daily Check-in FE | Serves the SPA |
| `/api/v1/auth/login` | Daily Check-in FE | Proxies `/api/` to Daily Check-in BE |
| `/auth/google` | Daily Check-in FE | Proxies `/auth/` to Daily Check-in BE |
| `/socket.io/` | Daily Check-in FE | Proxies websocket to Daily Check-in BE |
| `/mtss/` | MTSS FE | Serves the MTSS SPA |
| `/mtss/api/v1/mtss/students` | MTSS FE | Strips `/mtss` and proxies to MTSS BE |
| `/mtss/auth/google` | MTSS FE | Strips `/mtss` and proxies to MTSS BE |
| `/mtss/socket.io/` | MTSS FE | Strips `/mtss` and proxies websocket to MTSS BE |

### API routing rule

Root-level `/api/...` belongs to Daily Check-in. The Daily Check-in frontend
nginx forwards it to `daily-checkin-be` on port `3001`. MTSS API requests must
keep the `/mtss` prefix and use `/mtss/api/...`; the MTSS frontend nginx then
strips the prefix before forwarding to `mtss-system-be` on port `3004`.

Do not add a gateway `location /api/` block for MTSS. A more-specific root API
location would intercept Daily Check-in requests such as
`/api/v1/checkin/emotion/analyze` and `/api/v1/support/contacts`, causing them
to return MTSS `404` responses. The gateway should keep only the `/mtss/`
location and the default `location /` route.

## Single sign-on behavior

Both products share one browser origin per environment:

- Staging: `https://app-stg.mws.web.id`
- Production: `https://app.millenniaws.sch.id`

Because `/` and `/mtss/` are same-origin paths, browser storage is shared. The
two backends must also share the same `MONGODB_URI` and `JWT_SECRET`, so a token
created by one product is valid in the other product.

## Manual compose model

Komodo stores the gateway compose manually. The compose is intentionally
self-contained:

- image: `nginx:1.27-alpine`
- no build step
- no mounted config file required
- nginx config is embedded with Docker Compose `configs.content`
- healthcheck: `GET /__gateway_health`

The staging compose is `docker-compose.yml`. A production template is
`docker-compose.production.yml`.

Komodo uses manual compose for both gateway stacks. This repository is a
reference and documentation source; it is not linked as the Komodo stack
source. When routing changes, paste the matching compose template into the
appropriate manual stack and recreate only that gateway container.

Deploy order:

1. Deploy gateway first so the shared external Docker network exists.
2. Deploy product stacks so their frontend containers join that network.
3. Point the host reverse proxy or public port to the gateway.

## Configuration structure

The gateway config has three layers:

| Layer | File / place | Purpose |
|---|---|---|
| Gateway compose | `docker-compose.yml` / `docker-compose.production.yml` | Defines the nginx container, public port, healthcheck, shared network, and embedded nginx config. |
| Product compose | `deploy/*.compose.yml` in product repos or gateway references | Defines each app's frontend/backend containers and attaches the frontend to the shared gateway network. |
| Product frontend nginx | `frontend/nginx.conf` in each product repo | Serves the SPA and proxies API/auth/socket routes to that product's backend. |

The gateway compose owns the shared network. Product stacks reference that
network as external. This keeps app deploys independent: updating MTSS does not
restart Daily Check-in, and updating Daily Check-in does not restart MTSS.

## Adding a new service

The gateway currently routes two services:

| Service | Route | Staging frontend | Production frontend | Notes |
|---|---|---|---|---|
| Daily Check-in | `/` | `daily-checkin-fe` | `daily-checkin-fe-prod` | Default route. Keep this as the last `location /` block. |
| MTSS | `/mtss/` | `mtss-system-fe` | `mtss-system-fe-prod` | Path-based route. This must stay before the default `/` route. |

When Daily Check-in or MTSS code changes, do not update the gateway. Push to the
service repo, let GitHub Actions build the image, and let Komodo redeploy only
that product stack.

Update the gateway only when:

- a route changes,
- a frontend container name changes, or
- a new service must be exposed under the same public domain.

Use this rule for stack updates:

| Change | Stack to update |
|---|---|
| Daily Check-in app code | `mws-daily-checkin` or `mws-daily-checkin-production` |
| MTSS app code | `mws-mtss-system` or `mws-mtss-system-production` |
| Gateway routing for staging | `mws-gateway` |
| Gateway routing for production | `mws-gateway-production` |

To add a new service, for example `Library` under `/library/`:

1. Create the new app as its own Komodo stack.
   Use separate frontend and backend containers, like Daily Check-in and MTSS.
2. Attach the new frontend container to the shared gateway network:
   `mws-unified` for staging and `mws-unified-prod` for production.
3. Give the frontend a stable container name:
   `library-fe` for staging and `library-fe-prod` for production.
4. Build the frontend with the correct base path, for example `/library/`.
5. If the new service has API, auth, or websocket routes, make its own frontend
   nginx handle those routes and strip `/library` before proxying to its backend
   if the backend expects paths without the prefix.
6. Add a new gateway `location` block before the default `location /` block.

Example for staging:

```nginx
location /library/ {
    set $$library_fe library-fe;
    proxy_pass http://$$library_fe:80;
    proxy_http_version 1.1;
    proxy_set_header Host $$host;
    proxy_set_header X-Real-IP $$remote_addr;
    proxy_set_header X-Forwarded-For $$proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $$scheme;
    proxy_set_header Upgrade $$http_upgrade;
    proxy_set_header Connection $$connection_upgrade;
}

location = /library {
    return 308 /library/;
}
```

For production, use the production frontend container:

```nginx
location /library/ {
    set $$library_fe library-fe-prod;
    proxy_pass http://$$library_fe:80;
    proxy_http_version 1.1;
    proxy_set_header Host $$host;
    proxy_set_header X-Real-IP $$remote_addr;
    proxy_set_header X-Forwarded-For $$proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $$scheme;
    proxy_set_header Upgrade $$http_upgrade;
    proxy_set_header Connection $$connection_upgrade;
}

location = /library {
    return 308 /library/;
}
```

The examples use `$$` because the nginx config is inside Docker Compose
`configs.content`. Docker Compose turns `$$host` into `$host` inside the final
nginx file.

After editing the gateway route:

1. Open the gateway stack in Komodo.
2. Paste the updated compose into the stack config.
3. Save the stack update.
4. Redeploy only the gateway stack.
5. Verify `GET /__gateway_health`.
6. Verify the new path, for example `/library/` and `/library/api/...`.

For the standard two-app configuration, also verify both API owners after a
gateway change:

```text
GET /api/health       -> Daily Check-in backend
GET /mtss/api/health  -> MTSS backend
```

Keep the default `location /` route last. It is the Daily Check-in fallback and
will catch any path that does not match a more specific service route.

## Docker DNS detail

The nginx config uses Docker's embedded DNS resolver:

```nginx
resolver 127.0.0.11 valid=10s ipv6=off;
set $checkin_fe daily-checkin-fe;
proxy_pass http://$checkin_fe:80;
```

Using variables delays hostname resolution until request time. That lets the
gateway stay up while a product stack is being redeployed or temporarily absent.
A static `proxy_pass http://daily-checkin-fe:80` would be resolved at nginx
startup and could crash the gateway if the product container is missing.

## Cutover notes

Staging has been cut over to the modular gateway. The legacy
`mws-app-staging` stack is stopped, and `mws-gateway` now publishes the legacy
staging app port `4177:80`. The staging domain `https://app-stg.mws.web.id`
should therefore reach the gateway directly. Verify the cutover with
`GET /__gateway_health`; the expected response is `gateway ok`.

Production has been cut over to the modular gateway. The legacy `mws-app` stack
is stopped, and `mws-gateway-production` now publishes the legacy public app
port `3003:80`. The production domain
`https://app.millenniaws.sch.id` should therefore reach the gateway directly.
Verify the cutover with `GET /__gateway_health`; the expected response is
`gateway ok`.

Do not start the old monolith stacks again while they still publish the legacy
ports. They will conflict with the gateway:

| Environment | Old stack | Gateway stack | Gateway port |
|---|---|---|---|
| Staging | `mws-app-staging` | `mws-gateway` | `4177:80` |
| Production | `mws-app` | `mws-gateway-production` | `3003:80` |

OAuth redirect URIs that must exist in Google Cloud:

| Environment | Redirect URI |
|---|---|
| Staging | `https://app-stg.mws.web.id/auth/google/callback` |
| Staging | `https://app-stg.mws.web.id/mtss/auth/google/callback` |
| Production | `https://app.millenniaws.sch.id/auth/google/callback` |
| Production | `https://app.millenniaws.sch.id/mtss/auth/google/callback` |

## Deployment and update process

Normal app update:

1. Push app code to `staging`.
2. GitHub Actions runs quality gates, builds BE/FE images, and pushes the
   `:staging` tag to GHCR.
3. GitHub Actions calls the staging Komodo webhook.
4. Komodo pulls the new image and recreates only that product stack.
5. The gateway keeps running and routes traffic to the refreshed frontend.

Production update:

1. Merge or push to `main`.
2. GitHub Actions builds BE/FE images tagged `:production`.
3. GitHub Actions calls the production Komodo webhook after the production
   stack and production webhook secrets exist.
4. Komodo redeploys only the affected production product stack.

Gateway update:

1. Update the manual compose in Komodo, or copy from
   `docker-compose.yml` / `docker-compose.production.yml`.
2. If the gateway must take over a port used by a legacy stack, stop the legacy
   stack first so Docker can bind the port.
3. Redeploy only the gateway stack.
4. Verify `GET /__gateway_health`.
5. Verify representative routes: `/`, `/api/v1/...`, `/mtss/`,
   `/mtss/api/v1/...`.

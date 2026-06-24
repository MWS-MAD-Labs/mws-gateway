# Deployment Evidence

Generated: 2026-06-24

## GitHub Actions

| Repo | Branch | Run | Status | Screenshot |
|---|---|---|---|---|
| `mws-daily-checkin` | `staging` | https://github.com/MWS-MAD-Labs/mws-daily-checkin/actions/runs/28075884530 | Success, including `Deploy to Komodo (Staging)` | `daily-checkin-staging-actions.png` |
| `mws-mtss-system` | `staging` | https://github.com/MWS-MAD-Labs/mws-mtss-system/actions/runs/28075884510 | Success, including `Deploy to Komodo (Staging)` | `mtss-staging-actions.png` |
| `mws-daily-checkin` | `main` | https://github.com/MWS-MAD-Labs/mws-daily-checkin/actions/runs/28075879101 | Success, including production workflow | `daily-checkin-production-actions.png` |
| `mws-mtss-system` | `main` | https://github.com/MWS-MAD-Labs/mws-mtss-system/actions/runs/28075879147 | Success, including production workflow | `mtss-production-actions.png` |
| `mws-daily-checkin` | `main` | https://github.com/MWS-MAD-Labs/mws-daily-checkin/actions/runs/28082479183 | Success, test push commit `e2ab3ca`, including `Deploy to Komodo (Production)` | `daily-production-test-push-actions.png` |
| `mws-mtss-system` | `main` | https://github.com/MWS-MAD-Labs/mws-mtss-system/actions/runs/28082479068 | Success, test push commit `9d1f8c1`, including `Deploy to Komodo (Production)` | `mtss-production-test-push-actions.png` |

## Job Breakdown

### Daily Check-in staging

- `BE Quality Gate`: success
- `FE Quality Gate`: success
- `Build & Push BE Image`: success
- `Build & Push FE Image`: success
- `Deploy to Komodo (Staging)`: success

### MTSS staging

- `BE Quality Gate`: success
- `FE Quality Gate`: success
- `Build & Push BE Image`: success
- `Build & Push FE Image`: success
- `Deploy to Komodo (Staging)`: success

### Daily Check-in production workflow

- `BE Quality Gate`: success
- `FE Quality Gate`: success
- `Build & Push BE Image`: success
- `Build & Push FE Image`: success
- `Deploy to Komodo (Production)`: success

### MTSS production workflow

- `BE Quality Gate`: success
- `FE Quality Gate`: success
- `Build & Push BE Image`: success
- `Build & Push FE Image`: success
- `Deploy to Komodo (Production)`: success

## Komodo UI Access Check

Komodo URL: https://komo.mws.web.id/stacks

Headless browser/API result: authenticated via browser context and verified
Komodo 1.19.5 stack state.

## Komodo Production Stacks

| Stack | ID | Source | Branch | Status |
|---|---|---|---|---|
| `mws-gateway-production` | `6a3b86581309552867cc41fc` | UI-defined Nginx compose | `main` metadata | `running(1)` |
| `mws-daily-checkin-production` | `6a3b865d1309552867cc4200` | `MWS-MAD-Labs/mws-daily-checkin` | `main` | `running(2)` |
| `mws-mtss-system-production` | `6a3b86751309552867cc4205` | `MWS-MAD-Labs/mws-mtss-system` | `main` | `running(2)` |

Production stack deploys completed successfully in Komodo.

Latest webhook-triggered production deploys after the test push:

| Stack | Update id | Operation | Started at | Status |
|---|---|---|---|---|
| `mws-daily-checkin-production` | `6a3b87541309552867cc4219` | `DeployStack` | `2026-06-24T07:29:24.492Z` | Success |
| `mws-mtss-system-production` | `6a3b875b1309552867cc421b` | `DeployStack` | `2026-06-24T07:29:31.063Z` | Success |

Production stack webhook URLs:

- Daily Check-in: `https://komo.mws.web.id/listener/github/stack/mws-daily-checkin-production/deploy`
- MTSS System: `https://komo.mws.web.id/listener/github/stack/mws-mtss-system-production/deploy`

Komodo screenshot: `komodo-production-stacks.png`

Komodo auto-deploy log summary: `komodo-auto-deploy-log.md`

## Production Gateway Cutover

Cutover time: `2026-06-24T08:03:53Z`

The production public port previously exposed by the legacy `mws-app` frontend
has been moved to the modular gateway.

| Item | Result |
|---|---|
| Legacy stack `mws-app` | `stopped` |
| Gateway stack `mws-gateway-production` | `running` |
| Gateway production port | `3003:80` |
| Public health check | `https://app.millenniaws.sch.id/__gateway_health` returns `gateway ok` |
| Root route | `https://app.millenniaws.sch.id/` returns the Daily Check-in frontend |
| MTSS route | `https://app.millenniaws.sch.id/mtss/` returns MTSS assets under `/mtss/assets/...` |

## Staging Gateway Cutover

Cutover time: `2026-06-24T08:12:55Z`

The staging public port previously exposed by the legacy `mws-app-staging`
frontend has been moved to the modular gateway.

| Item | Result |
|---|---|
| Legacy stack `mws-app-staging` | `stopped` |
| Gateway stack `mws-gateway` | `running` |
| Gateway staging port | `4177:80` |
| Public health check | `https://app-stg.mws.web.id/__gateway_health` returns `gateway ok` |
| Root route | `https://app-stg.mws.web.id/` returns the Daily Check-in frontend |
| MTSS route | `https://app-stg.mws.web.id/mtss/` returns MTSS assets under `/mtss/assets/...` |

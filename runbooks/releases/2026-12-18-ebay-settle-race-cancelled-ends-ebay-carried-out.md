# One-off release: eBay: settle race-cancelled ends eBay carried out

8 listings live in shop, ended on eBay

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source c8954b07992bd91eaea97910744cb8414bca9d67 (archive SHA-256 3aa365390266df03b9e488b1c5466ca0bbd08cf900d96d5e043d8e2c5325b5ad); commits since the live backend:

- c8954b07 eBay: cancel a withdrawal the guard stopped before it was sent
- 24745dc4 To-do: stopped eBay creations and ends are the owner's
- a4bba233 Type the settle test's mock call
- 397aaaf1 eBay: settle ends the offer guard cancelled but eBay carried out

## Exact-source validation

Home VM validation passed from 2026-12-18T13:03:57Z to 2026-12-18T13:18:23Z (14 min) with check plan proof=true, browser=functional. Phases: install 50s, source 271s, proof-standard-a 460s, backend-scripts 473s, proof-standard-b 485s, proof-recovery 526s, local-stack 543s, proof-inventory 0s. Backend units: 5704 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261218T130313Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:c06bd4c108e8b251faba3a840106286140d1fb63cced332d42605f8ac7365dd0
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:18f6e3e768cf3edf56c5cb045d49df958ee5e89b298c470c09ea2bb0e1be6d56 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:7a00ca46a0ea18d7993253503fc205b0fb3578a1c290531e7b0f5aa70b853182 (06132dbc495a3c5013545404ccd71d252394d57a), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:18f6e3e768cf3edf56c5cb045d49df958ee5e89b298c470c09ea2bb0e1be6d56 (4bd323fa9b34398b2e4735343d8bfeb8a68e4560). This release includes migrations (apps/backend/src/modules/channel-sync/migrations/Migration20261218130000EbaySettledWithdrawalStatus.ts): automatic rollback is disabled.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify with migrations, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-18T13:20:18Z; live verification pending.

## Verified completion

At 2026-12-18T13:22:57Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:c06bd4c108e8b251faba3a840106286140d1fb63cced332d42605f8ac7365dd0, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:18f6e3e768cf3edf56c5cb045d49df958ee5e89b298c470c09ea2bb0e1be6d56, migrations run; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-18T13:23:36Z three consecutive uncached checks confirmed the exact backend and storefront identities.

# One-off release: eBay: audit a cancelled unsent withdrawal (hourly sync stopped)

Hourly eBay sync failing since 14:00 on a missing reconciliation audit

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 95e3db934254c99396339333e15be7c95ff8e05d (archive SHA-256 fbd80f3f620a84a4b4070895365ba86a9a02bbf794c3b3a650a241e903d5b0a8); commits since the live backend:

- 95e3db93 eBay: audit a cancelled unsent withdrawal (hourly sync stopped)

## Exact-source validation

Home VM validation passed from 2026-12-18T15:09:23Z to 2026-12-18T15:23:56Z (15 min) with check plan proof=true, browser=functional. Phases: install 51s, source 273s, proof-standard-a 452s, backend-scripts 469s, proof-standard-b 489s, proof-recovery 525s, local-stack 549s, proof-inventory 0s. Backend units: 5705 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261218T150842Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:f79247f93f55b54c8da826a834e6c294e850d3c63270615a268f39d765c73dd2
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:18f6e3e768cf3edf56c5cb045d49df958ee5e89b298c470c09ea2bb0e1be6d56 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:3977bd07ac7c314677402e3f28993fcec900645d58706fc8ef28209e24ffafa5 (5d3f8c775f90c2ae5c492cdaa4740d9c23903603), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:18f6e3e768cf3edf56c5cb045d49df958ee5e89b298c470c09ea2bb0e1be6d56 (4bd323fa9b34398b2e4735343d8bfeb8a68e4560). This release includes migrations (apps/backend/src/modules/channel-sync/migrations/Migration20261218151500EbayUnsentCancelAudit.ts): automatic rollback is disabled.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify with migrations, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-18T15:25:49Z; live verification pending.

## Verified completion

At 2026-12-18T15:35:21Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:f79247f93f55b54c8da826a834e6c294e850d3c63270615a268f39d765c73dd2, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:18f6e3e768cf3edf56c5cb045d49df958ee5e89b298c470c09ea2bb0e1be6d56, migrations run; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-18T15:35:46Z three consecutive uncached checks confirmed the exact backend and storefront identities.

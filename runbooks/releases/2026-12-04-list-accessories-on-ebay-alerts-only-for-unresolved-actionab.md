# One-off release: List accessories on eBay; alerts only for unresolved actionable problems; settle stuck eBay withdrawals

Accessories list in eBay CCG Supplies & Accessories categories; slot alerts link to fixes and are sent once per unresolved problem; Channels -> eBay -> Status can settle uncertain withdrawals from eBay's live state (10 waiting). Migrations: alert log table, reconciliation kinds.

Owner approval: "yes". Exact main source 8dc2de4e32487468bef3de96bc5082c896a5899c (archive SHA-256 afdc7fb974ea8be495b0aa869efe0ba1715b2200274876d44bdf54a18c8e5212); commits since the live backend:

- 8dc2de4e feat: settle stuck eBay withdrawals from the Channels page
- 9658bc9a feat: eBay slot alerts only for unresolved problems the owner can act on, once each
- 1a2a7cf6 feat: list card game accessories on eBay
- ea9b4af8 feat: eBay slot alert emails link to where each problem is resolved

## Exact-source validation

Home VM validation passed from 2026-12-04T11:46:12Z to 2026-12-04T12:10:02Z (24 min) with check plan proof=true, browser=functional. Phases: install 49s, source 309s, local-stack 402s, backend-scripts 275s, proof-standard-a 262s, proof-standard-b 245s, proof-recovery 285s, proof-inventory 0s. Backend units: 5160 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261204T114529Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:d0f16f11b2f90e1ce023328ac8b66ced11458aa5b6e6d11bc22e116c7853285c
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:c7f20b6751c6ee139b7ea64538288c7dad194f2a0356ef94bbd55252cc50bf54 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:53c672fb1bb3491c61ee6b9fd8455de130da23968edcd287d74690a10c834daf (8892da6031f4b2312d66affb388c1217006c11f0), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:c7f20b6751c6ee139b7ea64538288c7dad194f2a0356ef94bbd55252cc50bf54 (e584628a58a2f5c82428eeb0feae27507c5fe0b2). This release includes migrations (apps/backend/src/modules/channel-sync/migrations/Migration20261204130000EbaySlotAlertLog.ts, apps/backend/src/modules/channel-sync/migrations/Migration20261204140000EbayWithdrawalSettlement.ts): automatic rollback is disabled.

## Managed rollout

Deployed on the Hostinger box through Coolify (tcg-store infra/coolify/deploy-release.sh): Medusa worker stopped, migrations run once from the new image, then rolling updates of web and storefront (the old container serves until the new one is healthy) and a worker redeploy. Worker drain acknowledged zero active jobs before submission. Completion requires three consecutive exact-identity readiness checks and a production checkout smoke check (cart, delivery options, Stripe offered, checkout page renders; no payment is created) before the worker resumes.

Submitted 2026-12-04T12:12:35Z; live verification pending.

## Verified completion

At 2026-12-04T12:14:02Z, three consecutive uncached checks confirmed the exact backend and storefront identities, API health and /gb. At 2026-12-04T12:14:04Z the checkout smoke check passed: basket add, GB delivery options, Stripe offered and /gb/checkout rendering the item (test basket emptied; no payment created). The worker drain was resumed with zero active jobs.

GitOps promotion commit: fda25f5cebe9e06b1b93c6e7d84aa435df82230c.

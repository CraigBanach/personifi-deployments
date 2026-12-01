# One-off release: eBay listing slots phase 2, Cardmarket sealed staging fix, eBay attached shipments, worker-mode fix

Phase 2 of eBay slot allocation: plan-driven listing ends and creations, plus a calendar-month allowance kept in step; all off until the owner switches ends on. Also ships the Cardmarket sealed split staging fix (d1bb80e5), shipment recording for attached and postage-refunded eBay orders with a one-off re-staging migration (c8894495), and the MEDUSA_WORKER_MODE change with its fix so medusa exec works without Redis (2ff6e1de, 9d1595e8).

Owner approval: "Let's do phase 2. Take all main changes". Exact main source 9d1595e844a8fbf586afaa922dff28d2f9727d9c (archive SHA-256 6b23a36d28e4fc53ba49653b8b4e44fb0275efb7305863904adefdb38b7d5e2f); commits since the live backend:

- 9d1595e8 fix: allow MEDUSA_WORKER_MODE=server without Redis
- c8894495 fix: record eBay shipments for attached orders and after postage refunds
- d1bb80e5 fix: read sale observation time in sealed Cardmarket split check
- bc9bc509 feat: end eBay listings and pick new ones from the daily slot plan
- 2ff6e1de feat(backend): choose Medusa worker mode with MEDUSA_WORKER_MODE

## Exact-source validation

Home VM validation passed from 2026-12-01T16:14:12Z to 2026-12-01T16:38:16Z (24 min) with check plan proof=true, browser=full. Phases: install 49s, source 325s, local-stack 499s, backend-scripts 273s, proof-standard-a 259s, proof-standard-b 246s, proof-recovery 289s, proof-inventory 0s. Backend units: 5057 passed, 0 failed. Browser results: stateful 38, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261201T161331Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:a691a88ada3be91df95e9343bfcc9fb9b578554c8b5b39733c8c0c4c066438bc
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:2d5c412e5242bc2b9facc47b2d220133a3435639dd9460493beff7b167a6007a (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:95f8e2fed878c879e1fab28bb262246353e92a7cf61401ed0da0d4631d823407 (7b37d85661aefe596bd665da56ae98cd506b51bf), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:2d5c412e5242bc2b9facc47b2d220133a3435639dd9460493beff7b167a6007a (847b1c01ebf23314df45eb868bb58509b1ba0752). This release includes migrations (apps/backend/src/migration-scripts/retry-ebay-refunded-shipment-lifecycle.ts): automatic rollback is disabled.

## Managed rollout

Worker drain acknowledged zero active jobs before submission. Every non-release manifest field is preserved; config/catalog execution stay false. Completion requires three consecutive exact-identity readiness checks and a production checkout smoke check (cart, delivery options, Stripe offered, checkout page renders; no payment is created) before the worker resumes.

Submitted 2026-12-01T16:39:02Z; live verification pending.

## Verified completion

At 2026-12-01T16:41:30Z, three consecutive uncached checks confirmed the exact backend and storefront identities, API health and /gb. At 2026-12-01T16:41:39Z the checkout smoke check passed: basket add, GB delivery options, Stripe offered and /gb/checkout rendering the item (test basket emptied; no payment created). The worker drain was resumed with zero active jobs.

GitOps promotion commit: 0bcacee28f14e5796f1387b407676cbc692bb082.

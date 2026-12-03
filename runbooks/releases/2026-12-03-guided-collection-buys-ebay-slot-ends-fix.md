# One-off release: Guided collection buys + eBay slot ends fix

Owner received a collection buy and wants simple per-card COGS: collection buys on Purchases, chosen at SortSwift import, price split by listing price, automatic dispatch COGS. Also ships bada386f (eBay slot ends run under creation-only config; creations wait for the day's plan).

Owner approval: "go (owner, 3 Dec 2026; earlier: 'Yes' to validate and promote, 'Ship both' incl. bada386f)". Exact main source b737e71bfb233fbd72b4668834793fc96e92aedd (archive SHA-256 1ff39840494deb07ab7c7e72601112b1da31951a7e210ad2529b56aa70a14207); commits since the live backend:

- b737e71b feat(purchasing): guided collection buys costed automatically from one SortSwift import
- bada386f fix: eBay slot ends run under the creation-only config; creations wait for the day's plan

## Exact-source validation

Home VM validation passed from 2026-12-03T16:16:33Z to 2026-12-03T16:40:25Z (24 min) with check plan proof=true, browser=full. Phases: install 49s, source 320s, local-stack 494s, backend-scripts 281s, proof-standard-a 256s, proof-standard-b 239s, proof-recovery 282s, proof-inventory 1s. Backend units: 5127 passed, 0 failed. Browser results: stateful 38, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261203T161553Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:d6ff9eab6aa2e297e1e0f1087f57acb7123662c54989a842e867aa1014dfc282
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:c7f20b6751c6ee139b7ea64538288c7dad194f2a0356ef94bbd55252cc50bf54 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:b15d6318908fecf72ece3b65493f6db1a4adcf0804f6ff29a0b324afe0269e97 (91e294168fb4e7dc71330145b66633c27e95f0a1), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:c7f20b6751c6ee139b7ea64538288c7dad194f2a0356ef94bbd55252cc50bf54 (e584628a58a2f5c82428eeb0feae27507c5fe0b2). This release includes migrations (apps/backend/src/modules/purchasing/migrations/Migration20261203120000.ts): automatic rollback is disabled.

## Managed rollout

Deployed on the Hostinger box through Coolify (tcg-store infra/coolify/deploy-release.sh): Medusa worker stopped, migrations run once from the new image, then rolling updates of web and storefront (the old container serves until the new one is healthy) and a worker redeploy. Worker drain acknowledged zero active jobs before submission. Completion requires three consecutive exact-identity readiness checks and a production checkout smoke check (cart, delivery options, Stripe offered, checkout page renders; no payment is created) before the worker resumes.

Submitted 2026-12-03T16:46:20Z; live verification pending.

## Verified completion

At 2026-12-03T16:52:45Z, three consecutive uncached checks confirmed the exact backend and storefront identities, API health and /gb. At 2026-12-03T16:52:47Z the checkout smoke check passed: basket add, GB delivery options, Stripe offered and /gb/checkout rendering the item (test basket emptied; no payment created). The worker drain was resumed with zero active jobs.

GitOps promotion commit: eae79e7b3d9fe309301255daddcfb90b5ee74e01.

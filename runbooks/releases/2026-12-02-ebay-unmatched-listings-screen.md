# One-off release: eBay unmatched listings screen

Owner wants to manually end the 214 unmatched old eBay listings and recreate them in Medusa

Owner approval: "Yes, release it". Exact main source d97ed90d3468c0504ae6ff3167bec93098b57bc6 (archive SHA-256 75b57ca8c41d1a9485b8ddc848b2085eb9d2038a78c1b8199d718d376ca6223c); commits since the live backend:

- d97ed90d feat: unmatched eBay listings screen to recreate in Medusa and end

## Exact-source validation

Home VM validation passed from 2026-12-02T16:06:29Z to 2026-12-02T16:30:12Z (24 min) with check plan proof=true, browser=functional. Phases: install 50s, source 310s, local-stack 404s, backend-scripts 259s, proof-standard-a 260s, proof-standard-b 249s, proof-recovery 291s, proof-inventory 1s. Backend units: 5067 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261202T160545Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:a6ca0ac53f6cdcb4dffc15e59284369bb888236be5fd6fbdc7a2c1b9127631b1
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:2d5c412e5242bc2b9facc47b2d220133a3435639dd9460493beff7b167a6007a (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:a691a88ada3be91df95e9343bfcc9fb9b578554c8b5b39733c8c0c4c066438bc (9d1595e844a8fbf586afaa922dff28d2f9727d9c), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:2d5c412e5242bc2b9facc47b2d220133a3435639dd9460493beff7b167a6007a (847b1c01ebf23314df45eb868bb58509b1ba0752). This release includes migrations (apps/backend/src/modules/channel-sync/migrations/Migration20261202120000EbayUnmatchedListings.ts): automatic rollback is disabled.

## Managed rollout

Worker drain acknowledged zero active jobs before submission. Every non-release manifest field is preserved; config/catalog execution stay false. Completion requires three consecutive exact-identity readiness checks and a production checkout smoke check (cart, delivery options, Stripe offered, checkout page renders; no payment is created) before the worker resumes.

Submitted 2026-12-02T16:30:49Z; live verification pending.

## Verified completion

At 2026-12-02T16:33:58Z, three consecutive uncached checks confirmed the exact backend and storefront identities, API health and /gb. At 2026-12-02T16:34:08Z the checkout smoke check passed: basket add, GB delivery options, Stripe offered and /gb/checkout rendering the item (test basket emptied; no payment created). The worker drain was resumed with zero active jobs.

GitOps promotion commit: 8bb5a400f20d7f71a9f9e49741c1010d8fde9b26.

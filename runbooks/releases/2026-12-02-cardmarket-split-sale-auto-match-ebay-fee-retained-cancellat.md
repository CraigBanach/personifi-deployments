# One-off release: Cardmarket split-sale auto-match + eBay fee-retained cancellations

Cardmarket partial sales arrive unmatched (5 of 7 needed manual match); eBay out-of-stock cancellations with retained fees (#252) never reach Medusa and cannot be cancelled in admin

Owner approval: "Yes (release bb5fb965 + 1c3f195e to prod together)". Exact main source 1c3f195e60b587cd939c7efa6fec678769b439ec (archive SHA-256 fc1ad22dd25838a9abfac9e92f1de173d5021979c7d3f0a378e54d360eb816dd); commits since the live backend:

- 1c3f195e fix: accept eBay cancellations where eBay keeps part of its fee
- bb5fb965 fix: match Cardmarket split sales to our sole listing of the product

## Exact-source validation

Home VM validation passed from 2026-12-02T16:50:11Z to 2026-12-02T17:14:04Z (24 min) with check plan proof=true, browser=full. Phases: install 48s, source 325s, local-stack 499s, backend-scripts 270s, proof-standard-a 258s, proof-standard-b 244s, proof-recovery 284s, proof-inventory 0s. Backend units: 5091 passed, 0 failed. Browser results: stateful 38, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261202T164931Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:29cc27661af8d60782b8bb4f1c936fba4589d80509493e1ee6936f10d0a11fbc
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:2d5c412e5242bc2b9facc47b2d220133a3435639dd9460493beff7b167a6007a (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:a6ca0ac53f6cdcb4dffc15e59284369bb888236be5fd6fbdc7a2c1b9127631b1 (d97ed90d3468c0504ae6ff3167bec93098b57bc6), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:2d5c412e5242bc2b9facc47b2d220133a3435639dd9460493beff7b167a6007a (847b1c01ebf23314df45eb868bb58509b1ba0752). This release includes migrations (apps/backend/src/migration-scripts/retry-ebay-fee-retained-cancellation-lifecycle.ts): automatic rollback is disabled.

## Managed rollout

Worker drain acknowledged zero active jobs before submission. Every non-release manifest field is preserved; config/catalog execution stay false. Completion requires three consecutive exact-identity readiness checks and a production checkout smoke check (cart, delivery options, Stripe offered, checkout page renders; no payment is created) before the worker resumes.

Submitted 2026-12-02T17:16:09Z; live verification pending.

## Verified completion

At 2026-12-02T17:20:59Z, three consecutive uncached checks confirmed the exact backend and storefront identities, API health and /gb. At 2026-12-02T17:21:08Z the checkout smoke check passed: basket add, GB delivery options, Stripe offered and /gb/checkout rendering the item (test basket emptied; no payment created). The worker drain was resumed with zero active jobs.

GitOps promotion commit: 57f15ef4a732c6bd6dfd67922691b2ade1e15bd4.

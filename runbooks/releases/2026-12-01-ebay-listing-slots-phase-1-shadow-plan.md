# One-off release: eBay listing slots phase 1 (shadow plan)

Daily read of live eBay listings and a shadow renew/end/create plan on Channels -> eBay -> Listing slots; nothing is ended

Owner approval: "Yes (owner, 1 Dec 2026, asked: promote phase 1 of eBay listing slots now?)". Exact main source 7b37d85661aefe596bd665da56ae98cd506b51bf (archive SHA-256 079a7f46f390f05eb2cfed7f6f93208ccb56b02032abeb61de1864adc71b3bc5); commits since the live backend:

- 7b37d856 feat: plan eBay listing slots daily (renew, end or create) in shadow mode

## Exact-source validation

Home VM validation passed from 2026-12-01T13:51:37Z to 2026-12-01T14:14:50Z (23 min) with check plan proof=true, browser=functional. Phases: install 48s, source 298s, local-stack 402s, backend-scripts 255s, proof-standard-a 259s, proof-standard-b 241s, proof-recovery 287s, proof-inventory 0s. Backend units: 5038 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261201T135057Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:95f8e2fed878c879e1fab28bb262246353e92a7cf61401ed0da0d4631d823407
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:2d5c412e5242bc2b9facc47b2d220133a3435639dd9460493beff7b167a6007a (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:d75b5306de8c0478e1c48b37690054902fdfe3d2ae713fb752ec2d6f1a3b2b48 (847b1c01ebf23314df45eb868bb58509b1ba0752), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:2d5c412e5242bc2b9facc47b2d220133a3435639dd9460493beff7b167a6007a (847b1c01ebf23314df45eb868bb58509b1ba0752). This release includes migrations (apps/backend/src/modules/channel-sync/migrations/Migration20261201120000EbaySlotAllocation.ts): automatic rollback is disabled.

## Managed rollout

Worker drain acknowledged zero active jobs before submission. Every non-release manifest field is preserved; config/catalog execution stay false. Completion requires three consecutive exact-identity readiness checks and a production checkout smoke check (cart, delivery options, Stripe offered, checkout page renders; no payment is created) before the worker resumes.

Submitted 2026-12-01T14:15:50Z; live verification pending.

## Completion without checkout smoke check

At 2026-12-01T14:19:20Z three consecutive uncached checks confirmed the exact backend and storefront identities. The checkout smoke check could not run: no earlier release folder held the storefront public build inputs (publishable key). The release has migrations, so it was not rolled back. API /health, /gb, /gb/store and /app returned 200. The release adds backend tables, jobs and admin routes only; checkout code is unchanged. On the owner's instruction the Cardmarket worker was resumed with this release's drain nonce (draining false, active jobs 0).

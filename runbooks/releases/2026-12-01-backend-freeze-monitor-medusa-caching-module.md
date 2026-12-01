# One-off release: Backend freeze monitor + Medusa caching module

Logs event-loop blocks with GC/memory figures (9c3c1352) and enables Medusa's Redis-backed Caching Module for cart workflows (847b1c01), cutting basket address updates ~35-40% in shadow measurements.

Owner approval: "Get the releases out.". Exact main source 847b1c01ebf23314df45eb868bb58509b1ba0752 (archive SHA-256 b2a044fafdb7ca0864046172e1fdaa987b205ca6b5b8557e8e43f8f5402664c2); commits since the live backend:

- 847b1c01 perf: enable Medusa's Caching Module for cart workflows
- 9c3c1352 feat: log backend event-loop blocks with GC and memory figures
- 64a09775 perf: save the checkout address faster
- e59a9886 test: stub useHydrated in the checkout address unit harness
- 3939a62c fix: keep Add to basket and the checkout address form disabled until ready
- 91026d3f fix: let Stripe mount the Apple Pay / Google Pay buttons
- 03d35a41 test: wait for the add-to-basket button to hydrate before clicking

## Exact-source validation

Home VM validation passed from 2026-12-01T10:04:41Z to 2026-12-01T10:28:48Z (24 min) with check plan proof=true, browser=full. Phases: install 51s, source 325s, local-stack 499s, backend-scripts 270s, proof-standard-a 260s, proof-standard-b 247s, proof-recovery 289s, proof-inventory 0s. Backend units: 5010 passed, 0 failed. Browser results: stateful 38, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261201T100401Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:d75b5306de8c0478e1c48b37690054902fdfe3d2ae713fb752ec2d6f1a3b2b48
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:2d5c412e5242bc2b9facc47b2d220133a3435639dd9460493beff7b167a6007a

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:c23392e9bddb9c6c180948de42d1bd8132c7f2c42532d3d807fa08012f2060d5 (f0ab950c8554c9d452c15375becbe822c744607e), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:1bd94bdb2c4427f6d47a65f65b79b12a816344770e566b0ee03d95bf9c59cc92 (64a09775dfd0e4edd44d08a532ee9e497a32e704). No migrations.

## Managed rollout

Worker drain acknowledged zero active jobs before submission. Every non-release manifest field is preserved; config/catalog execution stay false. Completion requires three consecutive exact-identity readiness checks and a production checkout smoke check (cart, delivery options, Stripe offered, checkout page renders; no payment is created) before the worker resumes.

Submitted 2026-12-01T10:29:20Z; live verification pending.

## Verified completion

At 2026-12-01T10:33:04Z, three consecutive uncached checks confirmed the exact backend and storefront identities, API health and /gb. At 2026-12-01T10:33:14Z the checkout smoke check passed: basket add, GB delivery options, Stripe offered and /gb/checkout rendering the item (test basket emptied; no payment created). The worker drain was resumed with zero active jobs.

GitOps promotion commit: 82b1fd3f0e44ab4b4afb904a7d47ec3a6080a7f6.

# One-off release: Faster checkout address save; exact product handle

Owner's address save took ~18 s. Cart update and delivery calls now return only the id, optional choices run alongside the delivery read; /products/null no longer shows an arbitrary product.

Owner approval: "Yes, release it (owner, 30 Nov 2026, checkout address speed-up)". Exact main source 64a09775dfd0e4edd44d08a532ee9e497a32e704 (archive SHA-256 008348b96edc8c7b002c9786cb31e963b30ed16138c3f8cd9e282ec7b6e8af26); commits since the live backend:

- 64a09775 perf: save the checkout address faster
- e59a9886 test: stub useHydrated in the checkout address unit harness
- 3939a62c fix: keep Add to basket and the checkout address form disabled until ready
- 91026d3f fix: let Stripe mount the Apple Pay / Google Pay buttons
- 03d35a41 test: wait for the add-to-basket button to hydrate before clicking

## Exact-source validation

Home VM validation passed from 2026-11-30T20:44:42Z to 2026-11-30T20:55:14Z (11 min) with check plan proof=false, browser=full. Phases: install 47s, source 318s, local-stack 498s, backend-scripts 266s. Backend units: 5008 passed, 0 failed. Browser results: stateful 38, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Not required by the change plan

Not run, by the change plan: multichannel stock proof (no backend runtime change). Evidence: /srv/freesplash-ci/admin/benchmark-20261130T204403Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:c23392e9bddb9c6c180948de42d1bd8132c7f2c42532d3d807fa08012f2060d5 (unchanged)
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:1bd94bdb2c4427f6d47a65f65b79b12a816344770e566b0ee03d95bf9c59cc92

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:c23392e9bddb9c6c180948de42d1bd8132c7f2c42532d3d807fa08012f2060d5 (f0ab950c8554c9d452c15375becbe822c744607e), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:7793ad8ae0eff4b876e94dc093bd34c8ce6a52b6986ec0cab76a4c12688ce306 (e59a9886f7900abd728f40db3fb4822ed669ff9d). No migrations.

## Managed rollout

Worker drain acknowledged zero active jobs before submission. Every non-release manifest field is preserved; config/catalog execution stay false. Completion requires three consecutive exact-identity readiness checks and a production checkout smoke check (cart, delivery options, Stripe offered, checkout page renders; no payment is created) before the worker resumes.

Submitted 2026-11-30T20:57:15Z; live verification pending.

## Verified completion

At 2026-11-30T20:58:41Z, three consecutive uncached checks confirmed the exact backend and storefront identities, API health and /gb. At 2026-11-30T20:58:50Z the checkout smoke check passed: basket add, GB delivery options, Stripe offered and /gb/checkout rendering the item (test basket emptied; no payment created). The worker drain was resumed with zero active jobs.

GitOps promotion commit: cc9333eb5364cb714753e4b421a79b3719ae2651.

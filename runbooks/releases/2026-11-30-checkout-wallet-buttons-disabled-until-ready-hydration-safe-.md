# One-off release: Checkout: wallet buttons, disabled until ready, hydration-safe tests

No website orders since 15 Nov. Apple Pay / Google Pay never mounted since 13 Nov (Stripe rejected layout overflow never with maxRows 1). Taps on Add to basket and checkout typing before hydration were silently lost. Add button and checkout address form now stay disabled until hydrated; tests wait for the hydration marker (fixes the recurring Basket, empty flake).

Owner approval: "Yes, continue with everything (owner, 30 Nov 2026: wallet fix, disabled-until-ready, flaky-test fix)". Exact main source e59a9886f7900abd728f40db3fb4822ed669ff9d (archive SHA-256 d670592c2557b33e570459a366ddf428edf4a6f9ad5505eb568d5066f5b25f64); commits since the live backend:

- e59a9886 test: stub useHydrated in the checkout address unit harness
- 3939a62c fix: keep Add to basket and the checkout address form disabled until ready
- 91026d3f fix: let Stripe mount the Apple Pay / Google Pay buttons
- 03d35a41 test: wait for the add-to-basket button to hydrate before clicking

## Exact-source validation

Home VM validation passed from 2026-11-30T19:11:01Z to 2026-11-30T19:21:37Z (11 min) with check plan proof=false, browser=full. Phases: install 47s, source 317s, local-stack 490s, backend-scripts 270s. Backend units: 5008 passed, 0 failed. Browser results: stateful 38, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Not required by the change plan

Not run, by the change plan: multichannel stock proof (no backend runtime change). Evidence: /srv/freesplash-ci/admin/benchmark-20261130T191018Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:c23392e9bddb9c6c180948de42d1bd8132c7f2c42532d3d807fa08012f2060d5 (unchanged)
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:7793ad8ae0eff4b876e94dc093bd34c8ce6a52b6986ec0cab76a4c12688ce306

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:c23392e9bddb9c6c180948de42d1bd8132c7f2c42532d3d807fa08012f2060d5 (f0ab950c8554c9d452c15375becbe822c744607e), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:587b722ae8f7207fec08076a046e84864539efd2118d672b18ce66f45cf7a81b (bc8a04513f59c719adc1bc199a42c1a95ffba6ad). No migrations.

## Managed rollout

Worker drain acknowledged zero active jobs before submission. Every non-release manifest field is preserved; config/catalog execution stay false. Completion requires three consecutive exact-identity readiness checks and a production checkout smoke check (cart, delivery options, Stripe offered, checkout page renders; no payment is created) before the worker resumes.

Submitted 2026-11-30T19:22:20Z; live verification pending.

## Verified completion

At 2026-11-30T19:23:39Z, three consecutive uncached checks confirmed the exact backend and storefront identities, API health and /gb. At 2026-11-30T19:23:49Z the checkout smoke check passed: basket add, GB delivery options, Stripe offered and /gb/checkout rendering the item (test basket emptied; no payment created). The worker drain was resumed with zero active jobs.

GitOps promotion commit: 846cbc78fb1e9070518ece9d12d46615c6e80260.

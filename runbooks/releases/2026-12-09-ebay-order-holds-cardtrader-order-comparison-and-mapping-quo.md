# One-off release: eBay order holds, CardTrader order comparison and mapping quota wait, eBay plan ranking fix and dear-end warning

Hold refunded or cancelling eBay orders off the pick run; CT mapping run failed on a full quota window; new eBay plan would have ended a £215 booster box; CT orders switch needs a comparison

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 73d5e951f573e887747962640e80e09e051d35fb (archive SHA-256 db480f3ba7039f8f359122274781aa7b79e6bc2e9095efa2f446f50bdd608740); commits since the live backend:

- 73d5e951 feat: eBay daily plans warn when the new core would end a £20+ listing the old planner keeps
- 9ab576ca fix: new-core eBay listing plan ranks unsold items by price before rotation
- b2cb8b51 feat: compare CardTrader orders with the old code before the switch
- 5a6a545d fix: CardTrader mapping suggestions wait for a quota slot instead of failing
- f83bb919 feat: new-core eBay orders hold for a cancellation in progress or a refunded line

## Exact-source validation

Home VM validation passed from 2026-12-09T14:00:32Z to 2026-12-09T14:26:15Z (26 min) with check plan proof=true, browser=functional. Phases: install 53s, source 363s, local-stack 459s, backend-scripts 285s, proof-standard-a 275s, proof-standard-b 259s, proof-recovery 302s, proof-inventory 0s. Backend units: 5345 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261209T135953Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:e71863cc8bf314e52fad5ce53275078e03c02cc8c737661e7971f23678db8836
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:5bdb3cc2424f24c635e546b1d15f20297655b1c4539c1fb009b3b709cc8b72f9 (58a8e24ab1585f73f19634203351621d029eb216), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-09T14:28:14Z; live verification pending.

## Verified completion

At 2026-12-09T14:31:13Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:e71863cc8bf314e52fad5ce53275078e03c02cc8c737661e7971f23678db8836, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-09T14:31:33Z three consecutive uncached checks confirmed the exact backend and storefront identities.

# One-off release: Pack shows CardTrader Zero sales held for the weekly batch; Cardmarket bot check is review, not urgent, while orders still go through

One card (PKM-TWM-130) relisted after a slot rotation failed every hourly native eBay run since 9 Dec 01:02; no creations, daily batch missing

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 4e0e75fb52bb064cbc95200c010d2d4b85861878 (archive SHA-256 77c61150f7f4470c1c10591e9dbdf74c922586721601d9708d18994ac8ba2a5f); commits since the live backend:

- 4e0e75fb fix: Cardmarket bot check is review, not urgent, while orders still go through
- b0f3f4d0 docs: eBay legacy order writer already gone; source poll waits on the listings switch
- 7a942563 feat: Pack shows CardTrader Zero sales held for the weekly batch

## Exact-source validation

Home VM validation passed from 2026-12-13T09:52:56Z to 2026-12-13T10:20:18Z (27 min) with check plan proof=true, browser=functional. Phases: install 48s, source 357s, local-stack 435s, backend-scripts 274s, proof-standard-a 336s, proof-standard-b 319s, proof-recovery 304s, proof-inventory 0s. Backend units: 5406 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 630 passed exactly once (262 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261213T095215Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:53ba45ef2b4fbb28ce4b16fb85659cda0a242c03cf0917173ffecf74e8bd7604
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:5270b99317e29a5b147341cc4564e9cdbac8282c8810e2fad05f41213ff92759 (065226fb2694d12640ef37a3ea69f47f6789d952), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-13T10:25:05Z; live verification pending.

## Verified completion

At 2026-12-13T10:27:29Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:53ba45ef2b4fbb28ce4b16fb85659cda0a242c03cf0917173ffecf74e8bd7604, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-13T10:27:53Z three consecutive uncached checks confirmed the exact backend and storefront identities.

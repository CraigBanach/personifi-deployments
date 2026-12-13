# One-off release: To-do: List again on dropped eBay List now requests; eBay sync-failure item clears on recovery; listings switch not shown ready while listing is broken; ops-health: old-code orders and eBay plan progress

One card (PKM-TWM-130) relisted after a slot rotation failed every hourly native eBay run since 9 Dec 01:02; no creations, daily batch missing

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source f19e5498cee57dc23b826c5599ce02f616bf0fed (archive SHA-256 8da9a335c39d4cf62c6d10525c075f83797b6ca2bb667a73000e06981e4bdd30); commits since the live backend:

- f19e5498 test: ops-health mock tells the last-create read from the plan's listed count
- cf648168 feat: ops-health shows today's eBay plan progress and which planner is in use
- c2714a6a fix: eBay sync-failure item clears once listing work completes after it
- e22c9802 fix: To-do holds the eBay listings switch back while listing is broken
- 934cbeb6 feat: ops-health lists orders the old marketplace code has still to close
- 3c487300 feat: List again button on a dropped eBay List now request

## Exact-source validation

Home VM validation passed from 2026-12-13T08:20:19Z to 2026-12-13T08:45:20Z (25 min) with check plan proof=true, browser=functional. Phases: install 52s, source 349s, local-stack 429s, backend-scripts 281s, proof-standard-a 256s, proof-standard-b 266s, proof-recovery 294s, proof-inventory 0s. Backend units: 5398 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 630 passed exactly once (262 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261213T081939Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:662eac7a42bdd8896d2fff7ea51e050a378a05bcbad5c53182e30d0ce33187cd
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:49de79d7b6c0f390c397f5bba18709fe8f70cf8420b5f19a37185e1881e42d9f (0589a403dfce193a29405b7a74f03f539527c09a), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-13T08:50:06Z; live verification pending.

## Verified completion

At 2026-12-13T08:52:34Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:662eac7a42bdd8896d2fff7ea51e050a378a05bcbad5c53182e30d0ce33187cd, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-13T08:52:54Z three consecutive uncached checks confirmed the exact backend and storefront identities.

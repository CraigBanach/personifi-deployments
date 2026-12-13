# One-off release: ops-health reports over-showing; To-do points unlinked eBay sales at Unmatched listings; List stock names the eBay planner

One card (PKM-TWM-130) relisted after a slot rotation failed every hourly native eBay run since 9 Dec 01:02; no creations, daily batch missing

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 018330a412c1c59672c578959c33a7495a940d84 (archive SHA-256 7cab09644fe4a50c38358ddcd34a5838eeffc808cd5c15d042e4e87c3d48ad75); commits since the live backend:

- 018330a4 feat: List stock says which planner made today's eBay plan
- bff55625 fix: To-do points unlinked eBay sales at Unmatched listings, not at Claude
- 3729d5d3 feat: ops-health reports over-showing per marketplace

## Exact-source validation

Home VM validation passed from 2026-12-13T10:55:14Z to 2026-12-13T11:19:58Z (25 min) with check plan proof=true, browser=functional. Phases: install 48s, source 348s, local-stack 429s, backend-scripts 285s, proof-standard-a 264s, proof-standard-b 248s, proof-recovery 289s, proof-inventory 0s. Backend units: 5406 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 630 passed exactly once (262 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261213T105434Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:868176f2aa136c0554798195ecd7a806b8c468691ced1601fda8a84aa7e7ec43
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:53ba45ef2b4fbb28ce4b16fb85659cda0a242c03cf0917173ffecf74e8bd7604 (4e0e75fb52bb064cbc95200c010d2d4b85861878), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-13T11:24:45Z; live verification pending.

## Verified completion

At 2026-12-13T11:27:29Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:868176f2aa136c0554798195ecd7a806b8c468691ced1601fda8a84aa7e7ec43, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-13T11:28:03Z three consecutive uncached checks confirmed the exact backend and storefront identities.

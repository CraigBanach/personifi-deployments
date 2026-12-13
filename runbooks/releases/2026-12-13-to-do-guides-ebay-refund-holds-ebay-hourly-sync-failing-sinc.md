# One-off release: To-do guides eBay refund holds; eBay hourly sync failing since 12 Dec 16:00 fixed (withdrawal settled as never applied); ended old item number no longer blocks a new listing (Jumpstart); pick-run condition/finish lines; plans listed vs planned; List stock eBay stall; Click & Drop no-label To-do; foil overlay first image only

One card (PKM-TWM-130) relisted after a slot rotation failed every hourly native eBay run since 9 Dec 01:02; no creations, daily batch missing

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 75c1470c2c46f641725cf6654c90cf395de4d151 (archive SHA-256 47cda9c902c1aaf2aa511c6c0269ecf634c985c1d08c611e16a7ab86f19cd308); commits since the live backend:

- 75c1470c fix: an eBay refund hold leaves To-do once the Medusa order is cancelled
- b287c680 feat: To-do says what to do about an eBay refund or cancellation hold
- b87aab03 fix: an ended old eBay item number on a product no longer blocks its new listing
- fb838291 fix: hide unknown condition and finish on sealed pick-run lines
- 360ec790 fix: show condition and finish on every pick-run line
- 66c10e4a fix: eBay coverage and listing evidence accept a withdrawal settled as never applied
- 85f7f8ed fix: To-do shows one urgent item while the hourly eBay sync fails, not one per symptom
- 36465240 feat: To-do names orders sitting in Click & Drop three days with no label
- 40bffdc7 feat: List stock says when eBay has stopped creating listings
- 0551dd64 docs: phase 6 inventory for the old eBay listing planner
- 33623e97 feat: eBay daily plans show how many new listings actually went out
- 9d00d0f1 fix: foil overlay on the first eBay image only

## Exact-source validation

Home VM validation passed from 2026-12-13T06:48:19Z to 2026-12-13T07:13:55Z (26 min) with check plan proof=true, browser=full. Phases: install 52s, source 383s, local-stack 558s, backend-scripts 295s, proof-standard-a 259s, proof-standard-b 256s, proof-recovery 287s, proof-inventory 0s. Backend units: 5389 passed, 0 failed. Browser results: stateful 37, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 630 passed exactly once (262 standard-a, 195 standard-b, 173 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261213T064739Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:94df41067867f1e86343f2f75026fdc7ea92dcc1f10c9040c6427160dc5b3d5b
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:9f253b62401c08b65654b5eebcf7630cc64b0a0a99bb9a118fd14129fc43f607 (2e73c8f15faa480e214a2e903e399d574438f203), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-13T07:21:49Z; live verification pending.

## Verified completion

At 2026-12-13T07:24:14Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:94df41067867f1e86343f2f75026fdc7ea92dcc1f10c9040c6427160dc5b3d5b, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-13T07:24:37Z three consecutive uncached checks confirmed the exact backend and storefront identities.

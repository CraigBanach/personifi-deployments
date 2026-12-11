# One-off release: eBay coverage accepts slot-rotation ends (SQL fixed): hourly eBay sync failing since 9 Dec; sync failures + creation watchdog on To-do; Unmatched List now status

One card (PKM-TWM-130) relisted after a slot rotation failed every hourly native eBay run since 9 Dec 01:02; no creations, daily batch missing

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 2e73c8f15faa480e214a2e903e399d574438f203 (archive SHA-256 2ad35d80bccd6cfe30fd0a4b78f7cdc1eb76ff8ea0d181656532b517d0b67fca); commits since the live backend:

- 2e73c8f1 fix: coverage end-reason check binds each reason (= ANY(?::text[]) was invalid SQL)
- f3a99fe1 test: drop the brand-new-card case (not releasable yet, so no item)
- ef0f5ef9 fix: unconfirmed Cardmarket cards that only repeat a failure are optional on To-do
- d14c324a feat: repeated hourly eBay sync failures reach To-do (and the owner alert)
- bf355556 fix: To-do drops an incomplete eBay batch once it has finished
- cd16208c feat: To-do raises the eBay creation watchdog's findings
- 95ae6013 fix: eBay coverage accepts a slot-rotation end, so one card no longer stops every eBay run
- a76c37b2 feat: Unmatched eBay listings show what became of each List now request

## Exact-source validation

Home VM validation passed from 2026-12-11T16:03:24Z to 2026-12-11T16:28:51Z (25 min) with check plan proof=true, browser=functional. Phases: install 52s, source 372s, local-stack 456s, backend-scripts 294s, proof-standard-a 257s, proof-standard-b 246s, proof-recovery 301s, proof-inventory 0s. Backend units: 5375 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 630 passed exactly once (262 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261211T160245Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:9f253b62401c08b65654b5eebcf7630cc64b0a0a99bb9a118fd14129fc43f607
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:e35b88f0a8a35ede0506bc50dc000e9dbfedabdb4f955cecc0d3c53dd717ca8e (2b001221cc3c89af9c53ff4dd4fda4848eb41bcd), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-11T16:33:50Z; live verification pending.

## Verified completion

At 2026-12-11T16:37:50Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:9f253b62401c08b65654b5eebcf7630cc64b0a0a99bb9a118fd14129fc43f607, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-11T16:38:09Z three consecutive uncached checks confirmed the exact backend and storefront identities.

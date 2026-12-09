# One-off release: Late marketplace address added to new-core orders, no-address to-do, Pack notes for eBay-only and Cardmarket sent-not-despatched

Cardmarket #340 has no address so Click & Drop refused it; #256 and #338 had misleading Pack notes

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 8735695486619bfdc7e655a273443cb69a14df5c (archive SHA-256 ca31794ebe581569548e24899f5aed2e62163fceb8ea4847de58e8bebb2bbbff); commits since the live backend:

- 87356954 feat: Pack flags Cardmarket orders sent there but not despatched in Click & Drop
- 4fac57eb feat: Pack says how to post an eBay order with only eBay-only lines
- 503fcd9d feat: to-do for a new core order still without an address after an hour
- 8b80a24f fix: new core adds a marketplace address that arrives after the order

## Exact-source validation

Home VM validation passed from 2026-12-09T21:50:45Z to 2026-12-09T22:17:08Z (26 min) with check plan proof=true, browser=functional. Phases: install 53s, source 401s, local-stack 505s, backend-scripts 285s, proof-standard-a 278s, proof-standard-b 259s, proof-recovery 303s, proof-inventory 0s. Backend units: 5397 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261209T215006Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:5d25ce0e08d4fa515fadec53c44328009cbffb86b2467efe26321e2c9b15422f
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:093f7b79de069e34abcc0ceef60d20e60abf94b884b90582702dc29f6f1b66ab (0846c3234f96d56a4120e5f0587cf4a3f9889bef), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-09T22:21:59Z; live verification pending.

## Verified completion

At 2026-12-09T22:23:56Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:5d25ce0e08d4fa515fadec53c44328009cbffb86b2467efe26321e2c9b15422f, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-09T22:24:16Z three consecutive uncached checks confirmed the exact backend and storefront identities.

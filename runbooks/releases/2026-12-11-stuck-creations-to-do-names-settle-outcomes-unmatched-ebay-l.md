# One-off release: Stuck creations To-do names Settle outcomes; Unmatched eBay listings suggest shop product + Sealed only filter + list-now joins eBay channel; C&D copy check failure shown; old eBay held-order recovery and attached shipping removed; List now drops on To-do

Owner works through sealed eBay listings one by one; #256 copy panel did not show; eBay orders on new core, old order gate met 11 Dec; List now drops were silent; chain41 failed on a stale fence test

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 2b001221cc3c89af9c53ff4dd4fda4848eb41bcd (archive SHA-256 4b8a4e0855e46d878116afb2ccb25d630eea4247d2571a44468d542d8b11e769); commits since the live backend:

- 2b001221 test: order-switch fence no longer pins the removed eBay held-order recovery
- 4575b259 feat: To-do names an eBay List now request that wasn't listed
- 1c1eadb6 chore: scripts/home-check.sh typechecks and tests any commit on the home server
- 12acc3c0 fix: Unmatched End + list now puts the product in the eBay sales channel
- 5723dead docs: phase 6 eBay orders gate met; what was removed and what stays
- 9a24c237 test: To-do source count after removing the two old eBay order checks
- ea906a10 chore(phase 6): remove old eBay held-order recovery, attached shipping and their To-do checks
- 676cb490 feat: Sealed only filter on Unmatched eBay listings
- 4bf48b52 fix: order page says when the despatched Click & Drop copy check failed
- 4e030c6c feat: Unmatched eBay listings suggest the likely shop product
- 4bc39606 feat: stuck eBay creations To-do says what Settle will do with each

## Exact-source validation

Home VM validation passed from 2026-12-11T13:55:47Z to 2026-12-11T14:24:24Z (29 min) with check plan proof=true, browser=functional. Phases: install 57s, source 352s, local-stack 437s, backend-scripts 293s, proof-standard-a 299s, proof-standard-b 330s, proof-recovery 384s, proof-inventory 0s. Backend units: 5368 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 630 passed exactly once (262 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261211T135507Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:e35b88f0a8a35ede0506bc50dc000e9dbfedabdb4f955cecc0d3c53dd717ca8e
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:6508dae35b5262fb0630805ae128f6ce4f17c45aee0fad0f2e9d54aaca1d6b0a (0139e30bad48be400d16e97eb340af6496b25609), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-11T14:29:13Z; live verification pending.

## Verified completion

At 2026-12-11T14:32:18Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:e35b88f0a8a35ede0506bc50dc000e9dbfedabdb4f955cecc0d3c53dd717ca8e, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-11T14:32:31Z three consecutive uncached checks confirmed the exact backend and storefront identities.

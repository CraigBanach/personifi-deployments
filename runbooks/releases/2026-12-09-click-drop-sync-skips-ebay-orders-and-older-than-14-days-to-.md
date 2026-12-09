# One-off release: Click & Drop sync skips eBay orders and older than 14 days; To-do for packed orders never sent

The sync had only reached #80 and 49 eBay orders for weeks; Cardmarket #340 never sent

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 0643a7d115213727601ff088d58d11b0e98da037 (archive SHA-256 59734a868d3396f7ecfbd23715186b937593cc187c636df3bf95a631b5a6ee8b); commits since the live backend:

- 0643a7d1 feat: To-do lists packed orders Click & Drop no longer picks up
- edd8dd57 fix: Click & Drop sync sends only orders from the last two weeks
- 52a5d564 fix: Click & Drop sync leaves eBay orders out so other orders are reached
- 7ece776c docs: phase 6 inventory records the 9 Dec order handover checks

## Exact-source validation

Home VM validation passed from 2026-12-09T23:01:20Z to 2026-12-09T23:27:50Z (27 min) with check plan proof=true, browser=functional. Phases: install 56s, source 400s, local-stack 505s, backend-scripts 286s, proof-standard-a 277s, proof-standard-b 264s, proof-recovery 304s, proof-inventory 0s. Backend units: 5398 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261209T230039Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:c64e95a7468f250fa12eef524b3e3d5b84b26d1eba0452eed280a19e0df3c995
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:9c50d92cc87db90349a752a38a6eacebc22a4336d51a8a7568db6faba7b082b2 (539cfa1dd129708dc330c46c3f6cbcf2b85fb5b6), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-09T23:33:08Z; live verification pending.

## Verified completion

At 2026-12-09T23:37:18Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:c64e95a7468f250fa12eef524b3e3d5b84b26d1eba0452eed280a19e0df3c995, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-09T23:37:58Z three consecutive uncached checks confirmed the exact backend and storefront identities.

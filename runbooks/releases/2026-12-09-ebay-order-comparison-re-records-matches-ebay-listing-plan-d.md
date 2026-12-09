# One-off release: eBay order comparison re-records matches, eBay listing plan differences named, CardTrader and eBay listings switch verdicts

Switch panels must show readiness correctly before the eBay orders, eBay listings and CardTrader orders switches

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source bcbe6482149a71b88c631775a830f381fe151b20 (archive SHA-256 07644ca14d80ed7c0485551cf4ebc85983858296a4c6c21c92ae96aa549463a5); commits since the live backend:

- bcbe6482 feat: eBay listings switch verdict after three clean daily plans
- f04fd085 fix: CardTrader order switch is ready after one compared Zero batch
- 8241700a feat: eBay listing plan panel names what the new plan does differently
- f209a36f fix: eBay order comparison records a match again after a later difference

## Exact-source validation

Home VM validation passed from 2026-12-09T18:09:10Z to 2026-12-09T18:35:28Z (26 min) with check plan proof=true, browser=functional. Phases: install 50s, source 399s, local-stack 506s, backend-scripts 286s, proof-standard-a 273s, proof-standard-b 260s, proof-recovery 305s, proof-inventory 0s. Backend units: 5389 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261209T180829Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:1dffb0d9d561a27f7da1df5a505bcf3373f9080dd1ec0b36be0031bcb93e5e3a
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:d72e139003764eccb7e53437eac4fe8b40cb7a8a6ec9bc5c7c76ab20661d428c (75efd3f99879d6dbcb1b0252eba92cd83a2ef2e8), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-09T18:40:24Z; live verification pending.

## Verified completion

At 2026-12-09T18:43:09Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:1dffb0d9d561a27f7da1df5a505bcf3373f9080dd1ec0b36be0031bcb93e5e3a, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-09T18:43:42Z three consecutive uncached checks confirmed the exact backend and storefront identities.

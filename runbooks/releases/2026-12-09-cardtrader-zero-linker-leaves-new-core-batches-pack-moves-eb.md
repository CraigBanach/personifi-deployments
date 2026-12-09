# One-off release: CardTrader Zero linker leaves new-core batches, Pack moves eBay-only lines past picking

Switch readiness for CardTrader orders; #338 stuck at to pick

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 0846c3234f96d56a4120e5f0587cf4a3f9889bef (archive SHA-256 be049df00dce5d92dd5dafd49bcc8b6a68f2c30972745d5407526000036c3a3c); commits since the live backend:

- 0846c323 fix: Pack moves eBay-only lines past picking
- 8dbd2035 fix: old CardTrader Zero linker leaves new-core weekly batches alone
- 377621e7 test: eBay orders switch takes orders created at or after the switch

## Exact-source validation

Home VM validation passed from 2026-12-09T21:14:55Z to 2026-12-09T21:41:25Z (27 min) with check plan proof=true, browser=functional. Phases: install 55s, source 403s, local-stack 505s, backend-scripts 287s, proof-standard-a 276s, proof-standard-b 264s, proof-recovery 303s, proof-inventory 0s. Backend units: 5396 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261209T211415Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:093f7b79de069e34abcc0ceef60d20e60abf94b884b90582702dc29f6f1b66ab
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:2dffb798f73168c0d3c2c7c7cf5eb3adf083e30beed442bd952780f686e6c923 (d0aa87d7a6bf74927cce587730a0f1c0d3b8a3fe), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-09T21:46:42Z; live verification pending.

## Verified completion

At 2026-12-09T21:48:51Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:093f7b79de069e34abcc0ceef60d20e60abf94b884b90582702dc29f6f1b66ab, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-09T21:49:30Z three consecutive uncached checks confirmed the exact backend and storefront identities.

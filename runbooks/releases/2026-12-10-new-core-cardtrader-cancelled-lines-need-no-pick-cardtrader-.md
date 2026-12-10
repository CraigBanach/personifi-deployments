# One-off release: New core: CardTrader cancelled lines need no pick; CardTrader comparison 30 days; Cardmarket sent-open To-do

A Zero batch with a card marked missing could never ship on the new core; CardTrader switch readiness

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 3826c699fdf97794b04def8f3c22ceed8d664d87 (archive SHA-256 acd3db4bd2dd8e916748d8aebb6d2249621f61099406512cd0d4aeff426bb481); commits since the live backend:

- 3826c699 fix: new core treats CardTrader lines cancelled after the sale as nothing to pick
- bca6cd83 feat: CardTrader order comparison covers the last 30 days
- 820cc913 feat: To-do flags new-core Cardmarket orders sent there but not shipped here

## Exact-source validation

Home VM validation passed from 2026-12-10T00:50:41Z to 2026-12-10T01:16:56Z (26 min) with check plan proof=true, browser=functional. Phases: install 50s, source 402s, local-stack 501s, backend-scripts 281s, proof-standard-a 275s, proof-standard-b 260s, proof-recovery 303s, proof-inventory 0s. Backend units: 5407 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261210T004959Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:445f6cb7d7c9a4ff2c7b651233f41674e63f48fa6ff00a8d8b4672561f2f2439
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:7652f85ec7fc46ce20ee4728df2c6fc322921a587ac990d8124268dbd500eb62 (0deb4a67fe17daeed3407316921510c235d93216), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-10T01:21:21Z; live verification pending.

## Verified completion

At 2026-12-10T01:23:32Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:445f6cb7d7c9a4ff2c7b651233f41674e63f48fa6ff00a8d8b4672561f2f2439, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-10T01:24:09Z three consecutive uncached checks confirmed the exact backend and storefront identities.

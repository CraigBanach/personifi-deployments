# One-off release: CardTrader order comparison newest first; Click & Drop closes rows shipped another way

Same stall pattern as the Click & Drop sync; FS200 polled for ever

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 0deb4a67fe17daeed3407316921510c235d93216 (archive SHA-256 1f264913aa99d438039b96bffb923d56170a3d9f51e185aab0e8d1a8695863eb); commits since the live backend:

- 0deb4a67 fix: Click & Drop closes sent rows for orders Medusa shipped another way
- d3783d26 fix: CardTrader order comparison reads the newest unmatched orders first

## Exact-source validation

Home VM validation passed from 2026-12-10T00:15:09Z to 2026-12-10T00:41:26Z (26 min) with check plan proof=true, browser=functional. Phases: install 49s, source 393s, local-stack 499s, backend-scripts 288s, proof-standard-a 277s, proof-standard-b 263s, proof-recovery 302s, proof-inventory 0s. Backend units: 5402 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261210T001431Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:7652f85ec7fc46ce20ee4728df2c6fc322921a587ac990d8124268dbd500eb62
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:129cb8d6e6d35fa3392f035a06547fac3733d672e4d83a1e011cab61d8bbb7fb (fd4ed54a6efcbf402fd14c991995945576a16232), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-10T00:45:48Z; live verification pending.

## Verified completion

At 2026-12-10T00:47:47Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:7652f85ec7fc46ce20ee4728df2c6fc322921a587ac990d8124268dbd500eb62, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-10T00:48:05Z three consecutive uncached checks confirmed the exact backend and storefront identities.

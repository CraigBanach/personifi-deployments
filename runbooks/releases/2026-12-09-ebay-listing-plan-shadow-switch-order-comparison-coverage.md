# One-off release: eBay listing plan (shadow + switch), order comparison coverage

GitHub Actions is billing-blocked. c3e602d8: new-core eBay listing plan logged daily against the old planner, a Listings switch on Channels -> eBay (off), order comparison coverage for the eBay orders switch; migration adds marketplace_engine.listings.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source c3e602d8381266318170f6691d32d1a429a97c94 (archive SHA-256 c273dae854e37c4f9ddc82668398bf5302e7b70562739b23b0d88ddac7afef2a); commits since the live backend:

- c3e602d8 feat: show eBay order comparison coverage before the orders switch
- 1db5a0b3 feat: switch eBay listing planning to the new core (Channels → eBay, off by default)
- 904a1861 feat: eBay listing plan shadow finds its own candidates, ranks by sales value
- beda0256 feat: new-core eBay listing plan in shadow

## Exact-source validation

Home VM validation passed from 2026-12-09T12:04:04Z to 2026-12-09T12:28:31Z (24 min) with check plan proof=true, browser=functional. Phases: install 50s, source 343s, local-stack 427s, backend-scripts 276s, proof-standard-a 260s, proof-standard-b 245s, proof-recovery 291s, proof-inventory 0s. Backend units: 5316 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261209T120324Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:b4496bced581a690c5b3659e72af0b0f91a843238c2966e3549a847fb1608acd
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:19028a7f7bd6d8f85460b77d77e7eb7672392fa213642225c7e1a7f31a9249ff (632acab5fb036101d1a5a7c028a5ee986f0368de), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). This release includes migrations (apps/backend/src/modules/channel-sync/migrations/Migration20261209130000MarketplaceListingsSwitch.ts): automatic rollback is disabled.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify with migrations, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-09T12:39:19Z; live verification pending.

## Verified completion

At 2026-12-09T12:42:48Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:b4496bced581a690c5b3659e72af0b0f91a843238c2966e3549a847fb1608acd, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520, migrations run; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-09T12:43:10Z three consecutive uncached checks confirmed the exact backend and storefront identities.

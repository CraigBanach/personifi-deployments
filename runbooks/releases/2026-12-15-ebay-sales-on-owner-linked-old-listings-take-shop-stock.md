# One-off release: eBay sales on owner-linked old listings take shop stock

New-core eBay order import maps item numbers through owner links on Unmatched listings when Medusa has no own listing, so sales on linked old listings reduce shop stock; order lines keep the eBay item number.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 3fe60ca058e5c39d02fbd8cb10448aefd47e7696 (archive SHA-256 dc468ef17e592266f94739eb61d92c0e59b6f6595e22ab604b6864585b11fca1); commits since the live backend:

- 3fe60ca0 fix: eBay sales on owner-linked old listings take shop stock

## Exact-source validation

Home VM validation passed from 2026-12-15T14:15:18Z to 2026-12-15T14:27:34Z (12 min) with check plan proof=true, browser=functional. Phases: install 48s, source 224s, proof-standard-a 395s, proof-standard-b 409s, backend-scripts 417s, proof-recovery 446s, local-stack 463s, proof-inventory 0s. Backend units: 5406 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261215T141438Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:00d3271747c805c9df42c9e73a46f7c5ebc72c3f99a82701dc8548dda2e84c2b
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:fb1bb020e14d385c3430b7e0fd76d4b2c1c6b0cfddcd94d184edecbeacf70328 (0955e121c0acc282cebe6f9ec3f26ee99eff4dc0), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-15T14:29:36Z; live verification pending.

## Verified completion

At 2026-12-15T14:32:08Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:00d3271747c805c9df42c9e73a46f7c5ebc72c3f99a82701dc8548dda2e84c2b, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-15T14:32:25Z three consecutive uncached checks confirmed the exact backend and storefront identities.

# One-off release: eBay plan records linked listing decisions

Daily eBay plan record and panel show how owner-linked old listings due to renew were decided (keep, end, duplicate).

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 29b9d6d56eddcfe4eeee74cda6a6e83f186c4437 (archive SHA-256 68b747f2147253496b0cbfd3cf7d139fabdfdad060eff243b2c84c7863350665); commits since the live backend:

- 29b9d6d5 feat: eBay daily plan records how it decided linked old listings
- 2628c347 test: linked-listing proof uses the real marketplace_activity columns

## Exact-source validation

Home VM validation passed from 2026-12-14T22:02:13Z to 2026-12-14T22:14:26Z (12 min) with check plan proof=true, browser=functional. Phases: install 49s, source 225s, proof-standard-a 392s, proof-standard-b 410s, backend-scripts 414s, proof-recovery 446s, local-stack 456s, proof-inventory 1s. Backend units: 5376 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261214T220134Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:2c8ebfc440ad23acaa94aed7c23f2fbc1a2b27f08a988262422820b11cc3dd63
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:ef8737deb94266350c7e2dcb0ddc9ef7943f676f08bb7087dab42fbc5ef33231 (fae6a27d8703a187cae5fdc1b57efc97e14ebd86), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-14T22:16:33Z; live verification pending.

## Verified completion

At 2026-12-14T22:18:33Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:2c8ebfc440ad23acaa94aed7c23f2fbc1a2b27f08a988262422820b11cc3dd63, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-15T10:25:59Z three consecutive uncached checks confirmed the exact backend and storefront identities.
